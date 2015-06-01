# Siptrack templates

Siptrack templates can be used to set default attributes on devices. You can create templates that are only used for inheritance or only used for device creation. 

[[http://i.imgur.com/3AbdMK2.png|width=700px]]

Templates have attributes of their own but only the attributes under *Template Rules* are inherited down to other devices or templates. 

Inheritance searches up in the Device tree, so when creating a template you can always select any templates above that category to inherit from. 

[[http://i.imgur.com/G3iytkZ.png|width=700px]]

# Add a local admin account

For example you can make sure each server created with the *Linux server* template has a local admin account called *admin*. By clicking on *Add rule* and *Password*. 

[[http://i.imgur.com/oNi4GbV.png|width=700px]]

# Add device summary information

Adding regular attributes you can mark them as important to display them in the device summary. 

[[http://i.imgur.com/UFXICR8.png|width=700px]]

# Apply templates

Then when a device is created these rules will all be applied from top to bottom. 

[[http://i.imgur.com/TgTYHSU.png|width=700px]]

Attribute rules might require input at device creation. 

[[http://i.imgur.com/MdUSZVy.png|width=700px]]