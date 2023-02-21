

> This entity relationship model allows for the tracking of users, their memberships in organizations, the organizations themselves, the employees and groups within those organizations, and the farms owned or managed by those organizations.

`User` This model represents the users of the system. They have a unique ID, name, email, password, phone number, and address.

`Membership` This model represents the membership of a user in an organization. A user can have multiple memberships in different organizations, and each membership has a unique ID, user ID, organization ID, date joined, and whether the membership is active or not.

`Organization` This model represents the organizations in the system. Each organization has a unique ID, name, description, location, phone number, and email address.

`Employee` This model represents the employees of an organization. An organization can have multiple employees, and each employee has a unique ID, organization ID, name, position, email address, and phone number.

`Group` This model represents the groups within an organization. Each group has a unique ID, organization ID, name, and description.
Farm: This model represents the farms that an organization owns or manages. Each farm has a unique ID, organization ID, name, location, size, and number of employees.

### Models relations
                                           User
+-------------------------------------------+
| id (PK)                                   |
| name                                      |
| email                                     |
| password                                  |
| phone                                     |
| address                                   |
+-------------------------------------------+

                                          Membership
+-------------------------------------------+
| id (PK)                                   |
| user_id (FK)                              |
| organization_id (FK)                      |
| date_joined                               |
| is_active                                 |
+-------------------------------------------+

                                          Organization
+-------------------------------------------+
| id (PK)                                   |
| name                                      |
| description                               |
| location                                  |
| phone                                     |
| email                                     |
+-------------------------------------------+

                                          Employee
+-------------------------------------------+
| id (PK)                                   |
| organization_id (FK)                      |
| name                                      |
| position                                  |
| email                                     |
| phone                                     |
+-------------------------------------------+

                                          Group
+-------------------------------------------+
| id (PK)                                   |
| organization_id (FK)                      |
| name                                      |
| description                               |
+-------------------------------------------+

                                          Farm
+-------------------------------------------+
| id (PK)                                   |
| organization_id (FK)                      |
| name                                      |
| location                                  |
| size                                      |
| number_of_employees                       |
+-------------------------------------------+


