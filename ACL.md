# ACL and RBAC
* RBAC: role based access control
* the benefits to RBAC is that is it easier to audit user rights, and to correct any issues identified
* ACL: access control list
* ACL: defining access rights by a given user or user group, to a specific object, such as a document
* ABAC: attribute based access control
* ABAC: can use a variety of attributes, including user department, time of day, location of access, type of access required, etc. to determine whether a user’s access request should be granted
* RBAC is a secure method of restricting account access to authorized users
* RBAC is a method that enables account owners to add users and assign roles
* RBAC enables users to perform actions based on the scope of their assigned roles
* RBAC gives customers a greater degree of control over cloud resource use, with an additional layer of system security
* Account owner: the primary contact for the account and has full permissions to execute all capabilities for every product available. Each account has a single account owner
* Account user: is a user who has been added by the account owner and has been assigned to specific product or account roles
* Account owner: Create new users, modify existing users, and delete users. It also can make changes to contacts, including the billing contact
* A role can grant access to all of the resources relating to a single product or to multiple products
* RBAC has multiple product roles: full access and read only access
* Full Access: role has permissions to create, read, update, and delete resources within multiple designated products
* Read-only Access: role has permissions to view resources within multiple designated products
* RBAC also has custom roles: Product:admin, Product:creator, Product:observer
* Product:admin: has permissions to create, read, update, and delete resources for the designated product
* Product:creator: has permissions to create, read, and update resources for the designated product. This role cannot delete a resource
* Product:observer: has permissions to read given resources for the designated product
* There are account roles: Billing:admin, Billing:observer
* Billing:admin: has permissions to create, read, update, and delete billing and payment resources for the designated product
* Billing:observer: has permissions to read billing and payment resources for the designated product

