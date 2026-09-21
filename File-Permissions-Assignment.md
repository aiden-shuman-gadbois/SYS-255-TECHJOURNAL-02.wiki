# HOW TO CREATE GROUPS AND ASSIGN PERMISSIONS

* first create your group: "groupadd {groupname}"

* Then assign your users to said group(s): "usermod -aG {groupname} {username}"

* Now you have a couple options on how to assign permissions. 

* You can give everybody permissions to a directory or file by: "chmod a+rwx {filename/directory}"

* or you can give a group permissions: "chmod {the level of permission represented via a number 1-7} {groupname} {directory/file}"

* Or you can give a single person permissions "setfacl -m {username:permissionlevel} {directory/file}"