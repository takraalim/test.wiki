[GitHub の Markdown (GFM) でPlantUMLを表示するChrome拡張](https://dev.classmethod.jp/articles/chrome-extension-plantuml-in-github-markdown/)

```uml
@startuml
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response

Alice -> Bob: Another authentication Request
Alice <-- Bob: another authentication Response
@enduml
```
```
@startuml
hide empty description
[*] --> ホーム画面
ホーム画面 --> アリーナTOP
アリーナTOP : this is a string
アリーナTOP : this is another string

アリーナTOP -> マッチング結果
アリーナTOP --> パーティ編成
アリーナTOP --> ランキング
マッチング結果 --> [*]
@enduml
```