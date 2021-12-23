```uml
@startuml
ユーザー -> Laravel: admin/user/detail
Laravel -> UserController: detail()
Activate UserController

UserController --> UserController: getViewItem()
note right
userDataType に入っているとincludeになる
userDataListにデータが入るコレクションでxxxxDataクラスになる
end note
|||
deactivate UserController
@enduml
```