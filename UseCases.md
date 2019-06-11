Inner application layer. Contains only pure (*extension?*) functions that received any ```Model``` element and returns new modified ```Model``` element. Has dependency only on Domain layer. In project placed at ```/usecases``` package.

## Element

### changeName
Takes ```Element``` class instance and creates new instance with new ```Element.name```

Arguments:
- newName - ```String```

Return type: ```Element```


------------------------
[Back](Architecture)