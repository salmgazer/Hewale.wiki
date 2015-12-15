This is the task class that contains the methods for adding, deleting and updating a task by an admin.
This class communicates with the controller class to validates inputs from a user.
Only and admin has the above privileges to administer such task to a nurse in the zone.To add a task the following fields are required ; $task_id, $nurse_id, $desc, $start, $end