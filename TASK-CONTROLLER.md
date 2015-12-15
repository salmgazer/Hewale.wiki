This is the controller php class of the admin task class
This class contains the php script commands which validates the request issued by an admin to add a task, delete a task or update a task.Only an admin has such privileges to administer these task to a nurse in that zone.

This class validates inputs from the task class to ensure that a command issues to add a task contains all required variables necessary to add and if it also contains the need privileges to perform that task.Only and admin can add  task with the required field;
$task_id ,$admin_id,$desc,$start ,$end .These fields are validated in the controller class before adding or rejecting an add