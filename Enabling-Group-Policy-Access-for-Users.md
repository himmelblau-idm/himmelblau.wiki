# Creating a Group with Group Policy permissions

In order for AAD users to have access to Group Policy, they must be assigned a role with read access to the policies. Unfortunately, Microsoft does not provide a specific role for these policies, and as of this writing, the necessary role permissions cannot be assigned manually. Therefore, you must assign your users one of the following roles:

* Global Reader
* Security Reader
* Reports Reader

The _Reports Reader_ is the least permissive on this list, so we'll choose this role.

One approach will be to create a single group that all our Group Policy users can inherit this role from. When creating this new group, ensure that the _Azure AD roles can be assigned to the group_ option is set to _Yes_.

![](https://raw.githubusercontent.com/wiki/openSUSE/himmelblau/create_group.png)

Once the group is created, add the _Reports Reader_ role using the _Assigned roles_ tab for the group.

![](https://raw.githubusercontent.com/wiki/openSUSE/himmelblau/assign_roles.png)

Next, you'll need to add the _DeviceManagementConfiguration.Read.All_ delegated permission to your App API permissions.

![](https://raw.githubusercontent.com/wiki/openSUSE/himmelblau/gp_perm.png)

Finally, add your Linux users as members of this new group.