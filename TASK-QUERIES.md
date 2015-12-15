The task_function class contains 3  main functional requirements.These 3 requirements are methods in the task function class which are to be issued only by an admin since he alone has the privileges to do that ; addtask(), removetask() and updatetask()

addtask() has  these fields ($task_id, $nurse_id, $desc, $start, $end).This method is used by an admin to add a task to a nurse in the zone.

removetask() has the ($task_id).This method is used to remove a task assigned by a nurse to by an admin.Only an admin can do this.

updatetask()($task_id, $desc, $start, $end). This method is used to update a task assigned to a  nurse by an admin