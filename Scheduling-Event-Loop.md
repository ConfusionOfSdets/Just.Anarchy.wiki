# What is a Schedule?
A Schedule can be provided to an AnarchyActionFactory to control System-Wide behaviours (ie. actions that implement ICauseScheduledAnarchy).  

The schedule controls the following things:

* Delay - _How long to wait before starting the action_
* Interval - _How long between executions_
* Iteration Duration - _How long to perform the action (if applicable)_
* Total Duration - _How long in total do you want the schedule to run_
* Repeat Count - _How many times do you want to run the action_

# Anatomy of a Scheduled Execution
The flow can be visualised as-follows:

_<Insert Diagram Here>_