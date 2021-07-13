# Purpose
The purpose behind the armtalker packages (armtalker, armtalker_api) is to provide a way to communicate with the arm through a ROS 2 network and easily attach any arm protocols with little to no modification. It is also to provide a clean and easy to use API for other packages to easily obtain information about the arm, request transfers, and obtain the current state of the arm. 

# Files  
**armtalker/**   
&nbsp;&nbsp;  **armtalker/**  
&nbsp;&nbsp;&nbsp;&nbsp;    armManager.py (Manages the state of the arm)  
&nbsp;&nbsp;&nbsp;&nbsp;    armTransferHandler.py (Manages transfer service)  
&nbsp;&nbsp;  **launch/**  
&nbsp;&nbsp;&nbsp;&nbsp;    arm_bringup.launch.py (Launches the arm)  
  
**armtalker_api/**  
&nbsp;&nbsp;  **armtalker_api/**  
&nbsp;&nbsp;&nbsp;&nbsp;    transfer_api.py (An api for other OT2s to use to transfer items)  

# Dependencies 
This section discusses the package dependencies. 
## armtalker 
dependencies are: 
1. [rostalker2interface](TODO)
2. [mastertalker_api](TODO)
3. [armtalker_api](armtalker)
4. [ot2talker_api](TODO)

## armtalker_api
dependencies are: 
1. [rostalker2interface](TODO)
2. [mastertalker_api](TODO)

# Arm Bring up (launch arm) 
1. source ~/ros2tests/install/setup.bash
2. ros2 launch armtalker arm_bringup.launch.py

# File Documentation
This section discusses the various APIs available for armtalker. 
## transfer_api.py usage 
### Functions - 
1. transfer(self, from_name_or_id, to_name_or_id, item, arm_name_or_id)
2. _transfer(args)

### Function Explanations - 
transfer(...) explanation:  This function allows a OT-2 node to add itself to a transfer queue, when both sides, <from_name_or_id> <to_name_or_id>, are both in the queue it signals that both OT-2s are halted and ready to receive a transfer. Once that is the case, the arm will then execute a transfer protocol moving the <item> between the 2 OT-2s. It will then let the caller (one of the OT-2s) know that the transfer was complete, and put an entry in the completed queue so that when the second OT-2 calls it will also know that the transfer was completed. Both OT-2s during the transfer period are spinning and not doing any work in order to prevent a possible collision with the arm during the transfer period. Errors are caught by the **retry** function (retry_api in mastertalker). This is gone over in the _transfer(...) explanation.  

_transfer(...) explanation: This function is a middleman function, in other words, its job is to provide a segway to the transfer(...) function. This allows this function to be run in a retry_function (retry_api in mastertalker). It will take in a list (args), the function will then format it correctly so that the parameters are inputted correctly, i.e., args[0] -> self, args[1] -> from_name_or_id, args[2] -> to_name_or_id etc. 

### Function Documentation 
transfer(...) documentation: 

## armManager.py 

## armTransferHandler.py
