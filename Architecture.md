# Domain
The domain for Rulette, as for any rule system, comprises of inputs, rules, and outputs.
* A rule maps a tuple of inputs onto an output. Many tuples can map to a single output.
* Inputs can have data types.
* Inputs have priorities.
* We should be able to define a rule for "Any" (aka "Others", "Default") value of an input.
* Outputs can be anything, so long as the rule system can define and identify them.

e.g.   
[Input 1 = 5, Input 2 = "X", Input 3 = "2016-01-01"] => Rule output "Alpha"    
[Input 1 = 5, Input 2 = "", Input 3 = "2017-01-01"] => Rule output 7

![](http://solomonsays.in/web/imgs/rulette-domain.png)    

A rule system is responsible for defining inputs and outputs, storing rules, and evaluating a given set on input values against rules to find the best matching rule.

## Rulette's modelling of the domain
### Rule System
Rule system is the highest abstraction in Rulette, and the one with which clients interact. It provides the business functionality of the rule-system.

### Rule
A mapping of rule-input tuple onto an output is a Rule. A client must provide Rulette with rules in a specified way so that it can process them.

### Rule Input
Each parameter needed to determine the output in the rule system is a Rule Input. Rulette defines two types of rule inputs.

* VALUE : This type captures individual value of the parameter domain . e.g. If an input to your rule system is "Presidents", then you can define rules for each specific president [Input president = "Obama" => Output "Wall Street Bailout"] 
* RANGE : If the values of a parameter can be defined in ranges (e.g. prices, time), you can use RANGE inputs to map ranges of input values onto an output. Rulette has a prescribed (customizable) way of determining if an input falls in the defined range and hence fits a certain rule. [Input price = "0-500" => Output "No tax"]

Additionally, every rule input has a data type so that Rulette can abide by the semantics of the type of data it is handling. Data type can be string, number, date, or custom.

#### Modelling "Any"/"Others"/"DEFAULT"
Most rule system application require that we be able to define rules based on default values of rule input or for "Any" input. Rulette handles this by considering NULL as "Any", i.e. if a rule input in a rule is null, Rulette will consider it the default and a match for anything passed as input during evaluation.

#### Matching rule inputs during evaluation
Rulette always returns the best fitting of all defined rules for the given input. 

1. A specific rule (non-"Any" rule) will never be returned if an "Any" value (NULL) is passed in the input.
2. An "Any" rule may be returned if a specific value is passed in the input but only if a rule with that specific value is not defined.
3. If passed value for range input fits multiple ranges, the narrower range is considered a better fit.

For a walkthough for some sample cases of rule evaluation, refer [this page](https://github.com/kislayverma/Rulette/wiki/Understanding-Rule-Evaluation)

#### Handling conflicts in rule inputs

Rulette does not allow defining conflicting rules in a rule system. Two rules are considered conflicting when all of their rule inputs are conflicting. Rule inputs can conflict as follows:

1. Value input : Conflict if their value is the same.
2. Range input : Conflict if their ranges are exactly the same or partially overlapping. A rage fully contained inside another range is not considered conflicting.

# Components
![](http://solomonsays.in/web/imgs/rulette-components.png)

## rulette-core
This module is the core of rulette providing all of its domain constructs and default behaviours. It defines rules and the different types of rule inputs, the different data types. 

## rulette-engine
While rulette-core defines the expected behaviour of the elements of the domain, rulette-engine provides the actual implementation conforming to this specification. Separating this from rulette-core allows us to modify the evaluation strategy without touching the core aspects of the system. The current engine implementation uses a Trie to manage rules.

## Data Providers
rulette-core defines an IDataProvider interfaces which rulette-engine uses to perform the CRUD operations on the actual rule store. Data Provider modules are the implementation of this interface and allow clients to plug in their own data sources to Rulette. This keeps the core and the engine agnostic of the storage mechanism and allows us to provide support for various data stores easily (MySql, PostgreSQL, SQLite...). A client can even use a custom data provider (e.g. based on REST APIs) and Rulette would work seamlessly off it.

While the IDataProvider is a very liberal interface, the default provider implementations included with Rulette have a somewhat opinionated way of defining rule systems and rules. This keeps the implementation kind of consistent across data stores. More on this in the low level design of providers.

 * rulette-mysql-provider : This is the default MySql based implementation of IDataProvider.
 * rulette-postres-provider : This is the default PostgreSQL based implementation of IDataProvider.

## rulette-examples
This module contains some sample implementations of Rulette usage in different scenarios to serve as reference.

# Low Level Design
## Core
rulette-core can be roughly divided into 4 parts. Each of which defines a fundamental contract and functionality of Rulette.

### Metadata
Metadata classes make up the definition of rule system and rule input. They are roughly equivalent to the rule_system and rule_input tables described under the data provider part later in this document.

### Rule
This is the unit of data exchange between client and rule-system. A client performs lookup/crud operations on rules via the rule-system. `Rule` class hides the details of rule inputs from the clients. 

### Rule input type
These classes model the behaviour of the VALUE and RANGE rule inputs. 

### Rule input value
Rulette supports defining specific data-types when defining range inputs of either type. Three data types are supported out-of-the-box. This means that you can defines your rule inputs in either of these types and Rulette will interpret them (in terms of range and equality operations) implicitly.

1. String
2. Number 
3. Date - The default supported date format being YYYYMMDD.

#### Extending rule input value
In case your rule inputs are more evolved than the primitives supported out of the box (e.g. if you want to use business objects as your inputs and define custom equality and range operations defined on them), Rulette allows you to define your own data types by implementing the `IInputValueBuilder<T>` interface and passing it to the rule system at the time of initialization via the RuleSystemConfigurator.

## Engine
Rulette is instantiated by creating a RuleSystem object.   
 
     RuleSystem rs = new RuleSystem(String ruleSystemName, IDataProvider impl);    

If you are using custom inputs, you can also provide a RuleInputConfigurator.    

     RuleSystem rs = new RuleSystem(String ruleSystemName, IDataProvider impl, RuleInputConfigurator config);    

On instantiation, RuleSystem loads all the rules from the data provider and creates an instance of `TrieBasedEvaluationEngine`. This implementation of the `IEvaluationEngine` interface is the default engine used by Rulette. It takes all the rules and build an in-memory Trie based on rule input priorities. Rule inputs decrease in priority as you down the Trie.

Assuming 3 rule inputs (the 2 highest priority inputs of type VALUE, the third of type RANGE), the trie would look like this.

![](http://solomonsays.in/web/imgs/rulette-trie-structure.png)

There are 2 types of trie nodes:

1. Value Node : These encapsulate rule inputs of VALUE type. Locating an input value in them is a O(1) operation.
2. Range Node : These encapsulate rule inputs of RANGE type. Locating an input value in them is an O(n) operation ('n' being the total distinct ranges defined in the rules).

When a rule evaluation is requested, a two-pass process occurs.

1. The engine traverses the trie to find all the applicable rules (including the "Any" rules). The output of this pass comprises the behaviour of getAllApplicableRules API. If the output of this pass is non-empty, a rule is guaranteed to be returned for the given input.
2. The rules are sorted based on best-fit, and the first rule after sorting is returned. This is the exact rule that applies to the give input.

### Performance
Since all rule evaluations are in-memory, Rulette has lightning fast responses and great data store level scalability. I have tested the performance with up to 75K rules of 8 inputs each being held in memory and the setup worked just fine without GC hiccups etc.

That said, if you have millions of rules, you would want to keep a close eye on your memory metrics as you use Rulette.

### Extending rulette-engine
As mentioned above, the default engine being used by Rulette is itself an implementation of the IEvaluationEngine interfaces exposed by rulette-core. This means that the brave of heart can easily create their own implementation of this interface. Although it is not possible to plug-in an engine now, feel free to ping me with you idea of an alternate implementaion and I'd be happy to discuss how to go about incorporating it into Rulette.

## Data Providers
All data providers must implement the following methods.    

    RuleSystemMetaData getRuleSystemMetaData(String ruleSystemName);
    List<Rule> getAllRules(String ruleSystemName);
    Rule saveRule(String ruleSystemName, Rule rule);
    boolean deleteRule(String ruleSystemName, Rule rule);
    Rule updateRule(String ruleSystemName, Rule rule);

The details of implementation are left to each provider. However, to maintain consistency in implementation, the default provider implementations in Rulette follow a particular logical approach explained here.    

YOU ARE NOT REQUIRED TO FOLLOW THE SAME APPROACH/STRUCTURE SO LONG AS YOU ADHERE TO THE IDataProvider CONTRACT.

### Data Model
![](http://solomonsays.in/web/imgs/rulette-modelling.png)
### Rule System
A rule system is identified by a unique name and id in a table called "rule_system". You can define the name of the rule unique column and the output column of the rule table. Multiple rule systems can be defined in the same table.

## Rule Input
Rule input definitions are stored in the "rule_input" table and mapped to their respective rule system via its id. An input must have a priority, a data type

### Rule
Rules pertaining to each rule system are stored in different tables which must be defined the "rule_system" table. The names of the columns of the rule table must be "exactly" the same as the name of the defined rule inputs. 
