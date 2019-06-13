Inner application layer. Has dependency only on Domain layer. In project placed at ```/usecases``` package.

Use Cases should provide functionality of:
- Creating of UML blocks
- Editing of UML blocks
- Deleting of UML blocks


- Creating of UML arrows between UML blocks
- Editing of UML arrows
- Deleting of UML arrows


- Change visual representation of UML blocks
- Change visual representation of UML arrows


### Model.addReference(type, source, target)
Creates new instance of ```Reference``` with given ```type``` from ```source``` ```Element``` to ```target``` ```Element```

Arguments:
- type - ```ReferenceType```
- source - ```Element``` that sends ```Reference```
- target - ```Element``` that received ```Reference```

Return type: ```Reference```


------------------------
[Back](Architecture)