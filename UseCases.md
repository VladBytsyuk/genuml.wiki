Inner application layer. Has dependency only on Domain layer. In project placed at ```/usecases``` package.

Use Cases should provide functionality of:
- Creating / Editing / Deleting of UML blocks
- Creating / Editing / Deleting of UML arrows between UML blocks
- Change visual representation of UML blocks / arrows

## Templates
Use cases should contain spawn functions that creates ```Element``` and ```Reference``` instances with given argument by template.

### createClass(name, type)
Return: ```Element``` instance with 
- ```id``` - generated id
- ```elementType``` - type given from function argument
- ```name``` - name given from function argument
- ```properties``` - empty list
- ```methods``` - empty list

### createOpenClass(name)
Return: result of ```createClass(name, ElementType.OPEN_CLASS)

### createFinalClass(name)
Return: result of ```createClass(name, ElementType.FINAL_CLASS)

### createAbstractClass(name)
Return: result of ```createClass(name, ElementType.ABSTRACT_CLASS)

### createEnumClass(name)
Return: result of ```createClass(name, ElementType.ENUM_CLASS)


------------------------
[Back](Architecture)