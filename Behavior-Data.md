# Behavior Data - From Definition to Usage



### Purpose
Overview behavior data: how it is defined and how it is used in the module.

### Architecture Overview
Behavior Data is handled, for each behavior, by a behavior specific handling class. One class exists on the front end (javascript) and another class exists on the backend (java). These classes deal with retrieving, storing, and transforming their behavior's data.


### Defining Behaviors
Behavior data is defined in json format, in files with the `.json` extension under the `behaviors` directory. In this same directory a required file is the `enabled_behaviors.json` file. 

Behaviors are defined this way to allow easy modification of their relevant components.

### Module usage of data
#### Data Base Updates
The module will scan the `enabled_behaviors.json` file, and all relevant behavior files specified in it, upon startup (or if you're a developer you can hardcode it to check each time). The purpose of this is to ensure that for every concept that is defined in the `.json` files the concept also exists in the database (mapped from name to UUID by a `healthybehaviors` specific table. 

Note, although the concept will exist in the database, no data beyond a UUID and the name of the behavior will be stored in the database (e.g., if it is a form question, the text pertaining to the question will not be stored in the database). The purpose of storing the concepts in the database is to enable recording encounters and observations related to questions and forms.

#### Recording Form Data

#### Transforming Recorded observations into performance data