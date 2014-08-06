# Integration of 3rd party systems


* write an integration application
* write the integration as an application, because your integration has state.
* write an integration thing

your integration thing will register it self as an observer to the integration application. If the thing
gets a message from the application, this message will be transformed in an erlyThing message and 
thrown in the system.

# Orchestration 

* implement the message you want to consume
* write your orchestration thing 
* use the fun_runner to orchestrate  