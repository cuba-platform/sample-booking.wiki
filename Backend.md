### Security settings

Two important things that should be always correctly configured:

- User roles
- Access Groups

Roles enable to manage whether some user is allowed to perform some actions.
Access groups determine which entities can be updated, deleted, etc by some user.

#### Demo role example

Here we use denying role and allow to perform only specific actions.

Screens permissions:

![Screens permissions](./img/demo_role_1.png)

Entities permissions:

![Screens permissions](./img/demo_role_2.png)

#### Access group constraints example

User can update and delete only own entities.

![Access group constraints](./img/access_group_constraints.png)

### Return DTOs from REST Services instead of entities

It is recommended to use DTOs (Data Transfer Object) as a result of REST Service method invocation
to avoid sending sensitive data.

Service:

![REST Service](./img/rest_service.png)

DTO:

![DTO](./img/dto.png)