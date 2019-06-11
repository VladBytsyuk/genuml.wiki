Inner application layer. Contains only core data structures. 
Hasn't any dependency on other application layers.
In project placed at ```/domain``` package.

## Model
Class ```Model``` is a representation of project ```Type``` instances and dependecies
between them. 

Can be represented as directed graph, where```Type``` instances are verticies
and ```Reference``` instances are edges.

Contains properties:
- ```types``` - list of all ```Type``` object
- ```references``` - list of all ```Reference``` object

### ElementType
Class ```ElementType``` is an enum class that contain values ```INTERFACE```, ```FINAL_CLASS```,
```OPEN_CLASS```, ```ABSTRACT_CLASS``` and ```ENUM_CLASS```. *(values can be added in the future)*

### Type
Class ```Type``` is a representation of UML block. 
It's an abstract class, because it shouldn't be instantiated.

Contains properties:
- ```id``` - id of ```Type``` object
- ```elementType``` - ```ElementType``` of ```Type``` object
- ```name``` - name of ```Type``` object
- ```properties``` - list of ```Property``` that describe all properties (fields)
declared in this ```Type```  object
- ```methods``` - list of ```Method``` that describe all methods declared in this ```Type``` object

### ReferenceType
Class ```ReferenceType``` is an enum class that contain values ```ASSOCIATION```, ```AGGREGATION```,
```COMPOSITION``` and ```GENERALIZATION```.

### Reference
Class ```Reference``` is a representation of arrows between UML blocks.

Contains properties:
- ```id``` - id of ```Reference``` object
- ```referenceType``` - ```ReferenceType``` of ```Reference``` object
- ```source``` - ```Type``` object that holds ```Reference```
- ```target``` - ```Type``` object that receives ```Reference```

### Property
Class ```Property``` is a data stucture that holds all information about class property.
Stored in a ```Type``` as a property.

Contains properties:
- ```visibilityModifier``` - instance of enum class ```VisibilityModifier```
- ```mutability``` - possibility change ```Property``` value
- ```name``` - name of ```Property``` object
- ```type``` - type of ```Property``` object
- ```nullability``` - possibility of return ```null``` from ```Property```


### Method
Class ```Method``` is a data stucture that holds all information about class method.
Stored in a ```Type``` as a property.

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


## Model UML scheme
![Model UML scheme](https://github.com/VladBytsyuk/genuml/blob/develop/img/domain/model_uml_filled.png)



## ElementPresentation
Class ```ElementPresentation``` holds conformity on ```Type``` id and its visual representation, such as:
- ```id``` - id of ```Type``` instance
- ```coordinate``` - ```Coordinate``` of element left-top corner
- ```size``` - ```Size``` of ```Type``` UML block on canvas
- ```arrownsPositions``` - list of ```ArrowCoordinates``` for all ```Reference``` instances from ```Type.references```
- ```style``` - ```BlockStyle``` of ```Type``` UML block

It's used to save in Model any change that user commits in the editor (such as increasing UML block or reorganizing references).


### Coordinate
Class ```Coordinate``` is a data structure that holds ```(x, y)``` point - position of UML element on canvas.

### Size
Class ```Size``` is a data structure that holds ```(width, height)``` of UML element on canvas.

### ArrowCoordinates
Class ```ArrowCoordinates``` is a data structure that holds:
- ```id``` - id of ```Reference``` instance
- ```(start: Coordinate, end: Coordinate)``` - coordinates of arrow on canvas

### Style
Class ```BlockStyle``` is a data structure that holds user style decisions of current UML element.

Contains properties:
- ```bkgColor``` - HEX color code of UML block backround color
- ```borderColor``` - HEX color code of UML block border color
- ```fontColor``` - HEX color code of UML block font color
- ```fontSize``` - value of UML block font size


------------------------
[Back](Architecture)