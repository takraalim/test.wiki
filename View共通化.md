```uml
@startuml
ユーザー -> Laravel: detail()
Laravel -> UserController: detail()
Activate UserController

UserController --> UserController: getViewItem()
|||
@enduml
```