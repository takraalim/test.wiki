```uml
@startuml
ユーザー -> UserController: detail()
Activate UserController

UserController --> UserController: getViewItem()
|||
@enduml
```