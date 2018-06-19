### Security Settings

Two important things that should be always correctly configured:

- User Roles
- Access Groups

Roles enable to manage the users' rights to perform particular actions.
Access groups determine which entities can be updated, deleted, etc by a particular user.

#### Demo Role Example

Here we use the denying role and allow to perform only specific actions.

Screens permissions:

![Screens permissions](./img/demo_role_1.png)

Entities permissions:

![Screens permissions](./img/demo_role_2.png)

#### Access Group Constraints Example

Users can update and delete only their own entities.

![Access group constraints](./img/access_group_constraints.png)

### Return DTOs from REST Services instead of Entities

It is recommended to use DTOs (Data Transfer Object) as a result of REST Service method invocation
to avoid sending sensitive data.

Service:

![REST Service](./img/rest_service.png)

DTO:

![DTO](./img/dto.png)