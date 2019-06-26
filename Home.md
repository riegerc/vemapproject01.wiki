Welcome to the vemapproject01 wiki!<br><br>
brought rolerights.php to a working level<br>
the new right 'editPermission' is required to view this page, **there will be NO menu entry for this page!**<br>
please only give the permission 'editPermission' (aka PERM_EDIT_PERM) to the role internalAdmin, thanks.<br>
also changed the $userLevel, this variable should get a permission const like for example: PERM_INSERT_INTO_CATALOGUE<br>
the check of the $userLevel in the init.php has changed to: `if(!$prem->hasPermission($userLevel))`<br><br>


***
if someone makes a big (or important) change in the project write here some lines, thanks.<br>
or just create a new page, but then there must be a link from this page.