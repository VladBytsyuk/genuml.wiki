Inner application layer. Contains only core data structures. 
Has no dependencies on other application layers.
In project placed at ```/domain``` package.

## Model
Class ```Model``` is a representation of project ```Element``` and ```Reference``` instances. It is a top level class of whole Domain module.

Can be represented as directed graph, where ```Element``` instances are verticies
and ```Reference``` instances are edges.

Contains properties:
- ```elements``` - list of all ```Element``` object
- ```references``` - list of all ```Reference``` object

### Element
Class ```Element``` is a representation of UML block.

Contains properties:
- ```id``` - id of ```Element``` object
- ```elementType``` - ```ElementType``` of ```Element``` object
- ```name``` - name of ```Element``` object
- ```properties``` - list of ```Property``` that describe all properties (fields)
declared in this ```Element``` object
- ```methods``` - list of ```Method``` that describe all methods declared in this ```Element``` object
- ```presentation``` - ```ElementPresentation``` visual characteristic of ```Element``` instance that must be saved in model

### ElementType
Class ```ElementType``` is an enum class that contain values ```INTERFACE```, ```FINAL_CLASS```,
```OPEN_CLASS```, ```ABSTRACT_CLASS``` and ```ENUM_CLASS```. *(values can be added in the future)*

### ReferenceType
Class ```ReferenceType``` is an enum class that contain values ```ASSOCIATION```, ```AGGREGATION```,
```COMPOSITION``` and ```GENERALIZATION```.

### Reference
Class ```Reference``` is a representation of arrows between UML blocks.

Contains properties:
- ```id``` - id of ```Reference``` object
- ```referenceType``` - ```ReferenceType``` of ```Reference``` object
- ```source``` - ```Element``` object that holds ```Reference```
- ```target``` - ```Element``` object that receives ```Reference```
- ```presentation``` - ```ReferencePresentation``` visual characteristic of ```Reference``` instance

### Property
Class ```Property``` is a data stucture that holds all information about class property.
Stored in a ```Element``` as a property.

Contains properties:
- ```visibilityModifier``` - instance of enum class ```VisibilityModifier```
- ```mutability``` - possibility change ```Property``` value
- ```name``` - name of ```Property``` object
- ```type``` - type of ```Property``` object
- ```nullability``` - possibility of return ```null``` from ```Property```


### Method
Class ```Method``` is a data stucture that holds all information about class method.
Stored in a ```Element``` as a property.

Contains properties:
- ```visibilityModifier``` - instance of enum class ```VisibilityModifier```
- ```name``` - name of ```Method``` object
- ```arguments``` - list of ```Argument``` for ```Method```
- ```returnType``` - type of ```Method``` object
- ```nullability``` - possibility of return ```null``` from ```Method``` object


### Argument
Class ```Argument``` is an data structure that holds method argument information.

Contains properties:
- ```name``` - name of ```Argument``` object
- ```type``` - type of ```Argument``` object


### VisibilityModifier
Class ```VisibilityModifier``` is an enum class that contain values ```PUBLIC```, ```PRIVATE```,
```PROTECTED``` and ```INTERNAL```.


### ElementPresentation
Class ```ElementPresentation``` holds conformity on ```Element``` id and its visual representation, such as:
- ```coordinate``` - ```Coordinate``` of element left-top corner
- ```size``` - ```Size``` of ```Element``` UML block on canvas
- ```style``` - ```ElementStyle``` of ```Element``` UML block

It's used to save in Model any change that user commits in the editor (such as increasing UML block or reorganizing references).


### Coordinate
Class ```Coordinate``` is a data structure that holds ```(x, y)``` point - position of UML element on canvas.

### Size
Class ```Size``` is a data structure that holds ```(width, height)``` of UML element on canvas.

### ElementStyle
Class ```ElementStyle``` is a data structure that holds user style decisions of current UML element.

Contains properties:
- ```bkgColor``` - HEX color code of UML block backround color
- ```borderColor``` - HEX color code of UML block border color
- ```fontColor``` - HEX color code of UML block font color
- ```fontSize``` - value of UML block font size


### ArrowPresentation
Class ```ArrowPresentation``` is a data structure that holds:
- ```start``` - ```Coordinate``` of arrow start
- ```end``` - ```Coordinate``` of arrow end
- ```style``` - ```ArrowStyle``` of arrow

### ArrowStyle
Class ```ArrowStyle``` is a data structure that holds user style decisions of current UML element.

Contains properties:
- ```color``` - HEX color code of arrowd color
- ```strokeColor``` - HEX color code of arrow stroke color
- ```fontColor``` - HEX color code of arrow font color
- ```fontSize``` - value of arrow font size
- ```thickness``` - value of arrow thickness


------------------------
[Back](Architecture)