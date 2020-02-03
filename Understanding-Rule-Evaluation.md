## Use case
Let us take the case of defining and using the taxation rule system included in the rulette-examples package and examined in the [case study](https://github.com/kislayverma/Rulette/wiki/Case-Study-:-Modelling-Value-Added-Tax). This is just some random data to see how the output would change for different inputs.

![](https://static.wixstatic.com/media/346caa_fd388606545b473bb18911a675faa1b1~mv2.png/v1/fill/w_974,h_241,al_c,lg_1,q_90/346caa_fd388606545b473bb18911a675faa1b1~mv2.webp)    

Also, consider that rule input priorities are:

1. source state
2. item type
3. material
4. mrp threshold

## Understanding the rules
First let's understand the defined rule-set.

1. There are no rules defined for any state other than Karnataka.
2. There is no default rule for states.
3. There is a default rule for all other input other than source state. This implies that anytime we pass in a source state Karnataka and any specific value for any of the other inputs, we are sure to get at least this rule (rule#1)

## Evaluating for different inputs

### NULL, NULL, NULL, NULL
#### getAllApplicableRules()
All rules will be returned, since we are not applying any filter on the rule-set.    
#### getRule()
No rule will be returned.    
We start going over rule inputs in decreasing order of priority. 

1. Nothing matches in the source state column since specific rules are defined only for Karnataka state. 
2. We stop right there and return nothing.

### Karnataka, NULL, NULL, NULL
#### getAllApplicableRules()
All rules will be returned, since we are not applying any filter on the rule-set excpet for state, and Karnatak is the only state defined anyway.    
#### getRule()
Rule#1 will be returned.    
We start going over rule inputs in decreasing order of priority. 

1. All rules match for the source state column.
2. Next, only rule#1 matches for item type.
3. Since we have only one candidate, we return that.

### Karnataka, NULL, Cotton, NULL
#### getAllApplicableRules()
Rule#1,2,3,5 will be returned after applying filtering for Karnatak and Cotton in order of priority.
#### getRule()
Rule#1 will be returned.    
We start going over rule inputs in decreasing order of priority. 

1. All rules match for the source state column.
2. Next, only rule#1 matches for item type.
3. Since we have only one candidate, we return that.


### Karnataka, Jeans, Cotton, NULL
#### getAllApplicableRules()
Rule#2,3 will be returned after applying filtering for Karnatak, Jeans, and Cotton in order of priority.
#### getRule()
Rule#1 will be returned.    
We start going over rule inputs in decreasing order of priority. 

1. All rules match for the source state column.
2. Next, only rule#1,2,3 matches for item type.
3. Next, only rule#1 matches (as default rule for material type).
4. Since we have only one candidate, we return that.


