#  Pre-requisites
 1. Java 1.7
 2. MySQL 5.x
----------------------------
# Setup
 1. Execute the setup.sql script on your MySQL server. This creates a database called rule_system
    and creates the necessary tables in it.
 2. Create a table containing your rules.
 3. Map this table in the rule_system.rule_system table as shown in the sample-setup.sql script.
 4. For each rule input, add a row to the rule_system.rule_input table with the input's type 
    (Value/Range), data type and priority order.
 5. Put rulette-core in your class path/any other way adding library dependency to your code

 That's  it! Rulette is all set up and ready to use.