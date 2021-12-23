```uml
@startuml
ユーザー -> Laravel: admin/user/detail
Laravel -> UserController: detail()
Activate UserController

UserController --> UserController: getViewItem()
note right
a note
can also be defined
on several lines
end note
|||
@enduml
```