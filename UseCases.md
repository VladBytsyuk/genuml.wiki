Inner application layer. Has dependency only on Domain layer. In project placed at ```/usecases``` package.

Use Cases should provide functionality of:
- Creating / Editing / Deleting of UML blocks
- Creating / Editing / Deleting of UML arrows between UML blocks
- Change visual representation of UML blocks / arrows

## Templates
Use cases should contain spawn functions that creates ```Element``` and ```Reference``` instances with given argument by template.

### createOpenClass(name)
Return: ```Element``` instance with 
- ```id``` - generated id
- ```elementType``` - ```Element.Type.OPEN_CLASS```
- ```name``` - name given from function argument
- ```properties``` - empty list
- ```methods``` - empty list



------------------------
[Back](Architecture)