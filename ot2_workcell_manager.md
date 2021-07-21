# Purpose
The purpose behind the ot2_workcell_manager is to provide a manager who keeps track of all the workers, it also is responsible for housing services to send files to other workers and run services on other workers. The manager is also responsible for adding to the queues of the worker nodes. 

# Files
* **ot2_workcell_manager/**
	* **ot2_workcell_manager/**
		* master.py (Controls the state of the system)  
		* state_reset_handler.py (Allows for human intervention into the error system) 
* **ot2_workcell_manager_client/**
	* **ot2_workcell_manager_client/**
		* register_api.py (registration to the master api)
		* retry_api.py (api to allow users to run a function in an isolated manner)
		* worker_info_api.py (api to allow workers to retrieve other worker info from the master)

# Dependencies
This section goes over the dependencies of the packages.
## ot2_workcell_manager
Dependencies:
1. [ot2_client](ot2_controller)
2. [arm_client](arm_controller)
3. [ot2_workcell_manager_client](ot2_workcell_manager)
4. [workcell_interfaces](workcell_interfaces)

## ot2_workcell_manager_client
Dependencies:
1. [workcell_interfaces](workcell_interfaces)

# ot2_workcell_manager bringup 
1. source ~/ot2_ws/install/setup.bash  
2. ros2 run ot2_workcell_manager master

# state_reset_handler bringup
1. source ~/ot2_ws/install/setup.bash  
2. ros2 run ot2_workcell_manager state_reset_handler

# File Documentation
This section discusses the various files in the packages. 