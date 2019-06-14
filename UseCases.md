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

#### createInterface(name)
Return: result of ```createElement(name, ElementType.INTERFACE)```

#### createOpenClass(name)
Return: result of ```createElement(name, ElementType.OPEN_CLASS)```

#### createFinalClass(name)
Return: result of ```createElement(name, ElementType.FINAL_CLASS)```

#### createAbstractClass(name)
Return: result of ```createElement(name, ElementType.ABSTRACT_CLASS)```

#### createEnumClass(name)
Return: result of ```createElement(name, ElementType.ENUM_CLASS)```

## createReference(source, target, type)
Return: ```Reference``` instance with 
- ```id``` - generated id
- ```referenceType``` - ```ReferenceType``` given from function argument
- ```source``` - source ```Element``` given from function argument
- ```target``` - target ```Element``` given from function argument

#### createReferenceAssociation(source, target)
Return: result of ```createReference(source, target, ReferenceType.ASSOCIATION)```

#### createReferenceAggregation(source, target)
Return: result of ```createReference(source, target, ReferenceType.AGGREGATION)```

#### createReferenceComposition(source, target)
Return: result of ```createReference(source, target, ReferenceType.COMPOSITION)```

#### createReferenceGeneralization(source, target)
Return: result of ```createReference(source, target, ReferenceType.GENERALIZATION)```

## createElementPresentation(coordinate)
Return ```ElementPresentation``` instance with:
- ```coordinate``` - ```Coordinate``` of element left-top corner given from function argument
- ```size``` - ```Default.Element.SIZE```
- ```style``` - ```createElementStyleDefault()```

#### createElementStyleDefault()
Return ```ElementStyle``` instance with:
- ```bkgColor``` - ```Default.Element.Color.BACKGROUND```
- ```borderColor``` - ```Default.Element.Color.BORDER```
- ```fontColor``` - ```Default.Element.Font.COLOR```
- ```fontSize``` - ```Default.Element.Font.SIZE```

## createArrowPresentation(start, end)
Return ```ArrowPresentation``` instance with:
- ```start``` - ```Coordinate``` of arrow start given from function argument
- ```end``` - ```Coordinate``` of arrow end given from function argument
- ```style``` - ```createArrowStyleDefault()```

#### createArrowStyleDefault()
Return ```ArrowStyle``` instance with:
- ```color``` - ```Deafult.Arrow.Color.BACKGROUND```
- ```strokeColor``` - ```Default.Arrow.Color.BORDER```
- ```fontColor``` - ```Default.Arrow.Font.COLOR```
- ```fontSize``` - ```Default.Arrow.Font.SIZE```
- ```thickness``` - ```Default.Arrow.Font.THICKNESS```


# Style
An abstract class that defines style values for presentation. Contains only abstract values.

### Style.Element
- ```size``` - ```Coordinate``` object
- ```colorBackground``` - string with HEX color code
- ```colorBorder``` - string with HEX color code
- ```fontColor``` - string with HEX color code
- ```fontSize``` - integer in pixels

### Style.Arrow
- ```colorBackground``` - string with HEX color code
- ```colorStroke``` - string with HEX color code
- ```fontColor``` - string with HEX color code
- ```fontSize``` - integer in pixels
- ```fontThickness``` - integer in pixels

## DefaultStyle

### DefaultStyle.Element
- ```size``` - ```Size(width = 360, height = 480)```
- ```colorBackground``` - ```#FFFFFF```
- ```colorBorder``` - ```#000000```
- ```fontColor``` - ```#000000```
- ```fontSize``` - ```16```

### DefaultStyle.Arrow
- ```colorBackground``` - ```#000000```
- ```colorStroke``` - ```#000000```
- ```fontColor``` - ```#000000```
- ```fontSize``` - ```12```
- ```fontThickness``` - ```2```

------------------------
[Back](Architecture)