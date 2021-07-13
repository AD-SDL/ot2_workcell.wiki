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
#### Functions - 
1. transfer(self, from_name_or_id, to_name_or_id, item, arm_name_or_id)
2. _transfer(args)

#### Function Explanations - 
transfer(...) explanation:  This function allows a OT-2 node to add itself to a transfer queue, when both sides, <from_name_or_id> <to_name_or_id>, are both in the queue it signals that both OT-2s are halted and ready to receive a transfer. Once that is the case, the arm will then execute a transfer protocol moving the <item> between the 2 OT-2s. It will then let the caller (one of the OT-2s) know that the transfer was complete, and put an entry in the completed queue so that when the second OT-2 calls it will also know that the transfer was completed. Both OT-2s during the transfer period are spinning and not doing any work in order to prevent a possible collision with the arm during the transfer period. Errors are caught by the **retry** function (retry_api in mastertalker). This is gone over in the _transfer(...) explanation.  

_transfer(...) explanation: This function is a middleman function, in other words, its job is to provide a segway to the transfer(...) function. This allows this function to be run in a retry_function (retry_api in mastertalker). It will take in a list (args), the function will then format it correctly so that the parameters are inputted correctly, i.e., args[0] -> self, args[1] -> from_name_or_id, args[2] -> to_name_or_id etc. 

#### Function Documentation -
transfer(...) documentation: Using the worker_info_api in [mastertalker_api](TODO) to obtain node information about the 2 OT2s doing the transfer and the arm that will do the transfer. It then creates a request using the service [Transfer](rostalker2interface) and makes a request to the service /arm/<arm_id>/transfer, once it receives a response from the service it then decides what to do. A 10 (WAITING) signal will cause it to retry again after 6 seconds, an error will also cause it to retry with a wait of 6 seconds. If it is successful (0, SUCCESS) then it returns (0, SUCCESS) to whoever called it allowing the caller to do some work again. 

_transfer(...) documentation: Takes in list (called args) and just formats the input so that items in the list are mapped to parameters in the transfer(...) function call. It then returns whatever transfer returns. 

#### Services used -
/arm/<arm_id>/transfer     service type: [Transfer](TODO)  

#### APIs used - 
worker_info_api.py         API info: [mastertalker_api](TODO)   

## armManager.py 
#### Purpose 
The purpose of the arm manager is to provide the state of the arm to other nodes in the system and to make the master aware that this arm exists in the system. Upon an error, it is the manager's job to remove itself from the master's records and to either stop actions or attempt to repair itself. In the future, it also might be responsible for regulating transfer requests, but at the moment that is done by the transfer handler. 

#### get_id_handler documentation 
Provide a way for the armTransferHandler to obtain the ID of the arm from the manager, since the armTransferHanlder can't also register to the master along with the manager (multiple IDs). 

#### Services provided -
/arm/<arm_name>/get_id     **service type:** [GetId](TODO) 

#### APIs used -
worker_info_api.py         **API info:** [mastertalker_api](TODO)
register_api.py            **API info:** [mastertalker_api](TODO)  
retry_api.py               **API info:** [mastertalker_api](TODO)  

#### Services used - 
/register                  **service type:** [Register](TODO)  
/deregister                **service type:** [Destroy](TODO)  
/get_node_info             **service type:** [GetNodeInfo](TODO)  

## armTransferHandler.py
#### Purpose 
Handle transfer service requests and keep the arm protocols separate from ROS 2 so that they require little to no change to be attached to the rostalker2 code. The job is also to provide a way to block OT-2s from doing anything when a transfer is being requested or under progress. 

#### transfer_handler documentation
There are 2 queues used, a transfer queue and a completed queue. Upon a service call, the OT-2 will provide information to create an identifier, it creates 2 identifiers its own and its partners. This is of the form (<from_name> + " " + <to_name> + " " + <item of transfer> + " Node: " + <name of OT2 caller>) its partner's identifier would be (<from_name> + " " + <to_name> + " " + <item of transfer> + " Node: " + <name of OT2 partner>). It then checks to see if its partner already completed the transfer in the complete queue by searching for its partner's identifier in that queue. If it doesn't find it, it then searches to see if its partner requested a transfer in the transfer queue, if its partner did it then removes it from the transfer queue, completes the transfer, and adds its own identifier to the completed queue for its partner to find. If its partner's identifier isn't in the transfer queue, it then adds its own identifier in the transfer queue for its partner to find and complete the transfer. 

#### ROS2 Parameters - 
name                       **default value:** 'insert_arm_name_here'     **Usage:** To provide a name for the arm nodes 

#### Services provided -
/arm/<arm_id>/transfer     **service type:** [Transfer](TODO) 

#### APIs used -
worker_info_api.py         **API info:** [mastertalker_api](TODO)  
retry_api.py               **API info:** [mastertalker_api](TODO)  

#### Services used - 
/get_node_info             **service type:** [GetNodeInfo](TODO)
/arm/<arm_name>/get_id     **service type:** [GetId](TODO)
