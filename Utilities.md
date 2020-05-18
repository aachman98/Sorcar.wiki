# Append String

![Append String](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140354.png)

Appends or concatenates two input strings.

### Inputs

|Socket|Type|Description
|---|---|---|
|A|[[String\|Sockets#string]]|1st string data|
|B|[[String\|Sockets#string]]|2nd string data|

### Outputs

|Socket|Type|Description
|---|---|---|
|Value|[[String\|Sockets#string]]|Concatenated string data|

## Example

# Boolean Operation

![Boolean Operation](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140404.png)

Boolean algebra on two input bool (AND, OR, XOR, ...).

### Inputs

|Socket|Type|Description
|---|---|---|
|X|[[Bool\|Sockets#bool]]|1st bool data|
|Y|[[Bool\|Sockets#bool]]|2nd bool data|

### Outputs

|Socket|Type|Description
|---|---|---|
|Value|[[Bool\|Sockets#bool]]|Resulting bool data|

## Example

# Break Vector

![Break Vector](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140411.png)

Split vector into its component axes (X, Y & Z).

### Inputs

|Socket|Type|Description
|---|---|---|
|Vector|[[Vector\|Sockets#vector]]|Vector of size 3|

### Outputs

|Socket|Type|Description
|---|---|---|
|X|[[Number\|Sockets#number]]|X component|
|Y|[[Number\|Sockets#number]]|Y component|
|Z|[[Number\|Sockets#number]]|Z component|

## Example

# Clamp

![Clamp](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140416.png)

Clamp the input value X between Min & Max (Min <= X <= Max).

### Inputs

|Socket|Type|Description
|---|---|---|
|X|[[Number\|Sockets#number]]|Value to be clamped|
|Min|[[Number\|Sockets#number]]|Minimum value allowed|
|Max|[[Number\|Sockets#number]]|Maximum value allowed|

### Outputs

|Socket|Type|Description
|---|---|---|
|Value|[[Number\|Sockets#number]]|Clamped value|

## Example

# Comparison Operation

![Comparison Operation](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140421.png)

Compares two numbers (<, >, <=, >=, ...) and returns a bool.

### Inputs

|Socket|Type|Description
|---|---|---|
|X|[[Number\|Sockets#number]]|1st number data|
|Y|[[Number\|Sockets#number]]|2nd number data|

### Outputs

|Socket|Type|Description
|---|---|---|
|Value|[[Bool\|Sockets#bool]]|Comparision bool data|

## Example

# Component Info

![Component Info](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140427.png)

Returns the location & normal data of all selected components (averaged) or first selected component (by increasing order of index).

### Inputs

|Socket|Type|Description
|---|---|---|
|Object|[[Object\|Sockets#object]]|Object input data|
|Component|[[String\|Sockets#string]]|Type of selection (Vertices/Edges/Faces)|
|Average|[[Bool\|Sockets#bool]]|If true, then returns the average value of location & rotation for all the selected components|

### Outputs

|Socket|Type|Description
|---|---|---|
|Location|[[Vector\|Sockets#vector]]|Center of selected component(s). Locations of constituting vertices is averaged in case of edges|
|Normal|[[Vector\|Sockets#vector]]|Normal of selected component(s). Normals of constituting vertices is averaged in case of edges|

## Example

# Custom Python Script

![Custom Python Script](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140432.png)

Evaluate custom python code in runtime, providing users with control over every data & functionality accessible through Blender's python console.

### Inputs

|Socket|Type|Description
|---|---|---|
|In|[[Universal\|Sockets#universal]]|Any type of data that needs to pass through unmodified (accessible by "Out" output socket)|
|Script|[[String\|Sockets#string]]|Python code to execute (return values not supported yet)|
|Repeat|[[Number\|Sockets#number]]|Execute script n multiple times)|

### Outputs

|Socket|Type|Description
|---|---|---|
|Out|[[Universal\|Sockets#universal]]|Unmodified "In" data|

## Example

# Get Array Element

![Get Array Element](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140438.png)

Returns the element at the index in the input array.

### Inputs

|Socket|Type|Description
|---|---|---|
|Array|[[Array\|Sockets#array]]|Array data|
|Index|[[Number\|Sockets#number]]|Index of the element to return|

### Outputs

|Socket|Type|Description
|---|---|---|
|Element|[[Universal\|Sockets#universal]]|Element data (of any type) in the array at the specified index|

## Example


# Get Variable

![GetVariable](https://i.ibb.co/HHC7Sj3/GetVar.png)

Fetches a previously stored variable (See Set Variable Node), identified by it's name.

### Inputs

|Socket|Type|Description
|---|---|---|
|NodeTree|[[String]]|Graph to fetch the variable from|
|Name|[[String]]|Variable name|


### Outputs

|Socket|Type|Description
|---|---|---|
|Out|[[Universal\|Sockets#universal]]|Variable value|

## Example

# Make Array

![Make Array](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140442.png)

Creates and returns an array of values of any data type.

### Inputs

|Socket|Type|Description
|---|---|---|
|---|[[Array Placeholder\|Sockets#array-placeholder]]|Attached sockets will be added to the array (remains unlinked)|

### Outputs

|Socket|Type|Description
|---|---|---|
|Array|[[Array\|Sockets#array]]|Array data|

## Example

# Map Range

![Map Range](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140448.png)

Maps the input value "X" from "Out Min" to "Out Max" (either clamped or unclamped) depending on "In Min" & "Out Min".

### Inputs

|Socket|Type|Description
|---|---|---|
|X|[[Number\|Sockets#number]]|Value to be mapped|
|In Min|[[Number\|Sockets#number]]|Minimum expected value of X|
|In Max|[[Number\|Sockets#number]]|Maximum expected value of X|
|In Min|[[Number\|Sockets#number]]|Minimum required value after mapping|
|In Max|[[Number\|Sockets#number]]|Maximum required value after mapping|
|Clamp|[[Bool\|Sockets#bool]]|If true, then clamps the resulting value between "Out Min" and "Out Max"|

### Outputs

|Socket|Type|Description
|---|---|---|
|Value|[[Number\|Sockets#number]]|Mapped value|

## Example

# Maths Operation

![Maths Operation](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140453.png)

Apply mathematical operation in two input values (+, -, *, /, ...).

### Inputs

|Socket|Type|Description
|---|---|---|
|X|[[Number\|Sockets#number]]|1st numerical data|
|Y|[[Number\|Sockets#number]]|2nd numerical data|
|Operation|[[String\|Sockets#string]]|Operation to be performed (X \<op\> Y)|

### Outputs

|Socket|Type|Description
|---|---|---|
|Value|[[Number\|Sockets#number]]|Resulting numerical data|

## Example

# Object Info

![Object Info](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140459.png)

Returns info about object and its components state.

### Inputs

|Socket|Type|Description
|---|---|---|
|Object|[[Object\|Sockets#object]]|Location of the object|

### Outputs

|Socket|Type|Description
|---|---|---|
|Location|[[Vector\|Sockets#vector]]|World-space location of the object (pivot point)|
|Rotation|[[Vector\|Sockets#vector]]|World-space rotation of the object (pivot point)|
|Scale|[[Vector\|Sockets#vector]]|World-space scale of the object (pivot point)|
|Selected Vertices|[[Array\|Sockets#array]]|Array of all selected vertices of the object|
|Selected Edges|[[Array\|Sockets#array]]|Array of all selected edges of the object|
|Selected Faces|[[Array\|Sockets#array]]|Array of all selected faces of the object|
|Unelected Vertices|[[Array\|Sockets#array]]|Array of all unselected vertices of the object|
|Unelected Edges|[[Array\|Sockets#array]]|Array of all unselected edges of the object|
|Unelected Faces|[[Array\|Sockets#array]]|Array of all unselected faces of the object|
|Total Vertices|[[Array\|Sockets#array]]|Array of all the vertices of the object|
|Total Edges|[[Array\|Sockets#array]]|Array of all the edges of the object|
|Total Faces|[[Array\|Sockets#array]]|Array of all the faces of the object|


## Example

# Print

![Print](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140505.png)

Prints the input string value to console (for dubug purposes).

### Properties

|Property|Type|Description
|---|---|---|
|Force Re-evaluate|[[Bool\|Sockets#bool]]|Force execution of all nodes connected in the network regardless of whether they have been executed once before|

### Inputs

|Socket|Type|Description
|---|---|---|
|String|[[String\|Sockets#string]]|String data to print to console|

### Outputs

|Socket|Type|Description
|---|---|---|
|Value|[[String\|Sockets#string]]|String value logged|

## Example

# Scene Info

![Scene Info](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140540.png)

Returns info about current scene.

### Properties

|Property|Type|Description
|---|---|---|
|Realtime|[[Bool\|Sockets#bool]]|If true, then the node network will be re-evaluated on frame change (**Use with caution**)|

### Outputs

|Socket|Type|Description
|---|---|---|
|Start Frame|[[Number\|Sockets#number]]|Starting frame of timeline in the scene|
|Current Frame|[[Number\|Sockets#number]]|Current frame of timeline in the scene|
|End Frame|[[Number\|Sockets#number]]|Ending frame of timeline in the scene|
|System Time|[[Number\|Sockets#number]]|No. of seconds elapsed (system time)|

## Example

# Set Variable

![GetVariable](https://i.ibb.co/2YnNdnm/SetVar.png)

Sets a variable for fetching later, identified by it's name.

### Inputs

|Socket|Type|Description
|---|---|---|
|NodeTree|[[String]]|Graph the variable belongs to|
|In|[[Universal\|Sockets#universal]]|Input Value to be stored 
|Name|[[String]]|Variable name|
|Value|[[Universal\|Sockets#universal]]|Input Value to be stored

*Note* Both In and Value must be set to store the variable's value


### Outputs

|Socket|Type|Description
|---|---|---|
|Out|[[Universal\|Sockets#universal]]|Variable value|
|Value|[[Universal\|Sockets#universal]]|Variable value|

## Example

![Example](https://i.ibb.co/hVfPv2c/Set-Variable.png)

# Trigonometric Operation

![Trigonometric Operation](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140545.png)

Apply trigonometric operations on input value.

### Inputs

|Socket|Type|Description
|---|---|---|
|X|[[Number\|Sockets#number]]|Numerical data|
|Operation 1|[[String\|Sockets#string]]|Type of ratio|
|Operation 2|[[String\|Sockets#string]]|Simple, inverse or hyperbolic ratio|

### Outputs

|Socket|Type|Description
|---|---|---|
|Value|[[Number\|Sockets#number]]|Resulting value|

## Example

# Vector Operation

![Vector Operation](https://raw.githubusercontent.com/huiyao8761380/SCimages/master/Nodes/Utilities/QQ%E6%88%AA%E5%9B%BE20191130140551.png)

Apply vector-based math operations (dot product, cross product, ...)

### Inputs

|Socket|Type|Description
|---|---|---|
|X|[[Vector\|Sockets#vector]]|1st vector data|
|Y|[[Vector\|Sockets#vector]]|2nd vector data|
|K|[[Number\|Sockets#number]]|Scalar numberical data|
|Operation|[[String\|Sockets#string]]|Vector operation to apply|

### Outputs

|Socket|Type|Description
|---|---|---|
|Value|[[Vector\|Sockets#vector]]|Resulting vector data|

## Example
