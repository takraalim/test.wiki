```uml
@startuml
ユーザー -> Laravel: admin/user/detail
Laravel -> UserController: detail()
Activate UserController

UserController --> UserController: getViewItem()
|||
@enduml
```