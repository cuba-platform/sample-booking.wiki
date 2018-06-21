### Security Settings

Two important things that should be always correctly configured:

- User Roles
- Access Groups

Roles enable to manage the users' rights to perform particular actions
([docs](https://doc.cuba-platform.com/manual-6.9/roles.html)).

Access groups determine which entities can be updated, deleted, etc
by a particular user
([docs](https://doc.cuba-platform.com/manual-6.9/groups.html)).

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

It is recommended to use DTOs (Data Transfer Object) as a result of
[REST Service](https://doc.cuba-platform.com/manual-6.9/rest_api_v2_services_config.html)
method invocation to avoid sending sensitive data.

Service ([sources](https://github.com/cuba-platform/sample-booking/blob/master/modules/core/src/com/company/samplebooking/service/BookingsLoadServiceBean.java)):

![REST Service](./img/rest_service.png)

DTO ([sources](https://github.com/cuba-platform/sample-booking/blob/master/modules/global/src/com/company/samplebooking/service/BookingDTO.java)):

![DTO](./img/dto.png)