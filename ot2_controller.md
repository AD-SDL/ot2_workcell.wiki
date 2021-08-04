# Purpose
The purpose behind the ot2_controller / ot2_client packages (ot2_controller, protocol_manager, load_run_api, publish_ot2_state_api) is to provide a way to communicate with the ot2 through a ROS 2 network and easily attach any arm protocols with little to no modification. It is also to provide a clean and easy-to-use API for other packages to easily obtain information about the ot2, request transfers, and obtain the current state of the ot2.

# Files
**ot2_controller/**  
&nbsp;&nbsp;	**ot2_controller/**  
&nbsp;&nbsp;&nbsp;&nbsp;		ot2_controller.py (Controls the OT2 )  
&nbsp;&nbsp;&nbsp;&nbsp;		protocol_manager.py (removes items from the queue in manager)  

**ot2_client/**  
&nbsp;&nbsp;	**ot2_client/**  
&nbsp;&nbsp;&nbsp;&nbsp;	load_run_api.py (TODO)  
&nbsp;&nbsp;&nbsp;&nbsp;	publish_ot2_state_api.py (api to publish the state of the ot2 to manager)  

# Dependencies 
This section discusses the package dependencies. 

## ot2_controller 
dependencies are: 
1. [workcell_interfaces](workcell_interfaces)
2. [ot2_workcell_manager_client](ot2_workcell_manager)
3. [arm_client](arm_controller)
4. [ot2_client](ot2_controller)

## ot2_client
dependencies are: 
1. [workcell_interfaces](workcell_interfaces)
2. [ot2_workcell_manager_client](ot2_workcell_manager)

# OT2 Bring Up (Launch ot2)
**launch bob** (For testing): 
1. source ~/ot2_ws/install/setup.bash
2. ros2 launch ot2_controller ot2_bob_bringup.launch.py

**launch alex** (For testing): 
1. source ~/ot2_ws/install/setup.bash
2. ros2 launch ot2_controller ot2_alex_bringup.launch.py

# File Documentation 
This section discusses the various APIs available to ot2_controller. 

## load_run_api.py
This API houses all the old load and run functions, these currently have no use and are just kept for storage purposes please refer to the functions in the ot2_controller and protocol_manager for loading and running files 

#### Functions -
1. run (_run for retry support)
2. load (_load for retry support) 
3. load_and_run 

## publish_ot2_state_api.py
#### Function