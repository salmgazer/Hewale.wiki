My comment.php class contains three functions, which represents my three functional requirement implementation. These functions are: addComment, delComment, viewComment.

addComment contains the query which allows users to add comments to a task. The parameters for this are the task_id and the message (the message which will be input by the user as a comment)

delComment contains the query which allows users to delete the comment they posted themselves. Users cannot delete comments posted by other users example: an admin cannot delete a comment posted by a nurse and vice versa. Comments are deleted based on the comment_id.

viewComment contains the query which allows users to view comments that have been posted on particular tasks. The parameter for this function is comment_id.