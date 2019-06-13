Inner application layer. Has dependency only on Domain layer. In project placed at ```/usecases``` package.

Use Cases should provide functionality of:
- Creating / Editing / Deleting of UML blocks
- Creating / Editing / Deleting of UML arrows between UML blocks
- Change visual representation of UML blocks / arrows

# Templates
Use cases should contain spawn functions that creates ```Element``` and ```Reference``` instances with given argument by template.

## createElement(name, type)
Return: ```Element``` instance with 
- ```id``` - generated id
- ```elementType``` - type given from function argument
- ```name``` - name given from function argument
- ```properties``` - empty list
- ```methods``` - empty list

### createInterface(name)
Return: result of ```createElement(name, ElementType.INTERFACE)```

### createOpenClass(name)
Return: result of ```createElement(name, ElementType.OPEN_CLASS)```

### createFinalClass(name)
Return: result of ```createElement(name, ElementType.FINAL_CLASS)```

### createAbstractClass(name)
Return: result of ```createElement(name, ElementType.ABSTRACT_CLASS)```

### createEnumClass(name)
Return: result of ```createElement(name, ElementType.ENUM_CLASS)```

## createReference(source, target, type)
Return: ```Reference``` instance with 
- ```id``` - generated id
- ```referenceType``` - ```ReferenceType``` given from function argument
- ```source``` - source ```Element``` given from function argument
- ```target``` - target ```Element``` given from function argument

### createAssociationReference(source, target)
Return: result of ```createReference(source, target, ReferenceType.ASSOCIATION)```

### createAggregationReference(source, target)
Return: result of ```createReference(source, target, ReferenceType.AGGREGATION)```

### createCompositionReference(source, target)
Return: result of ```createReference(source, target, ReferenceType.COMPOSITION)```

### createGeneralizationReference(source, target)
Return: result of ```createReference(source, target, ReferenceType.GENERALIZATION)```

## createElementPresentation()
Return ```ElementPresentation``` instance with:
- ```id``` - id of ```Element``` instance
- ```coordinate``` - ```Coordinate``` of element left-top corner
- ```size``` - ```Size``` of ```Element``` UML block on canvas
- ```style``` - ```ElementStyle``` of ```Element``` UML block


------------------------
[Back](Architecture)