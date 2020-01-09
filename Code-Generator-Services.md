
In this section is the declaration as well as the Java Documentation for all the methods present in the Services which are accessible by those who which to extend this plug-in.

## Code Generator Services

#### String gettersSetters(Map<String,String> fields):

```java
       /**
	 * Generates both Getters and Setters for the fields given as parameter
	 * 
	 * @param fields A map containing the association between the field name and type:
	 * <br>
	 * <i>Map Keys:</i> field name
	 * <br>
	 * <i>Map Values:</i> field type (int, boolean, List<String>, ...)
	 * 
	 * @return A string with both getter and setter methods code, or an empty String (= "") if all of the given fields already have both get and set methods implemented
	 */
	String gettersSetters(Map<String,String> fields);
```

#### String getter(Map<String,String> fields):

```java
       /**
	 * Generates Getters for the fields given as parameter
	 * 
	 * @param fields A map containing the association between the field name and type:
	 * <br>
	 * <i>Map Keys:</i> field name
	 * <br>
	 * <i>Map Values:</i> field type (int, boolean, List<String>, ...)
	 * 
	 * @return A string with the getter method code, or an empty String (= "") if all of the given fields already have a get method implemented
	 */
	String getter(Map<String,String> fields);
```

#### String setter(Map<String,String> fields):

```java
       /**
	 * Generates Setters for the fields given as parameter
	 * 
	 * @param fields A map containing the association between the field name and type:
	 * <br>
	 * <i>Map Keys:</i> field name
	 * <br>
	 * <i>Map Values:</i> field type (int, boolean, List<String>, ...)
	 * 
	 * @return A string with the setter method code, or an empty String (= "") if all of the given fields already have a set method implemented
	 */
	String setter(Map<String,String> fields);       
```

#### String surroundWithTryCatch():

```java
      /**
	 * Surrounds the piece of code which is selected in the JavaTextEditor with a Try/Catch
	 * 
	 * @return A String with the code selected already surrounded by the Try/Catch
	 */
	String surroundWithTryCatch(); 
```

#### String generateConstructor(Map<String,String> fields):

```java
       /**
	 * Generates the code to the constructor method with the fields given as parameter
	 * 
	 * @param fields A map containing the association between the field name and type:
	 * <br>
	 * <i>Map Keys:</i> field name
	 * <br>
	 * <i>Map Values:</i> field type (int, boolean, List<String>, ...)
	 * 
	 * @return A String with the constructor code, or an empty String (= "") if it already exists
	 */
	String generateConstructor(Map<String,String> fields);
```

#### String generateToString(List<String> fields):

```java
       /**
	 * Generates the code for the toString method
	 *
	 * @param fields list of field names (non-null) to use in the toString method
	 * @return A String with the toString method code, or an empty String (= "") if it already exists
	 */
	String generateToString(List<String> fields);
```

#### String addMethod(String methodName, String returnType, String privacyModifier, Map<String,String> parameters):

```java
       /**
	 * Generates a method code structure
	 * 
	 * @param methodName The name of the method 
	 * @param returnType The return type of the method (void, int, String, ...)
	 * @param privacyModifier The modifier which concerns the method privacy (private, protected, ...)
	 * @param parameters A map containing the association between the parameter name and type:
	 * <br>
	 * <i>Map Keys:</i> parameter name
	 * <br>
	 * <i>Map Values:</i> parameter type (int, boolean, List<String>, ...)
	 * 
	 * @return A String with the generated method code,  or an empty String (= "") if it already exists
	 */
	String addMethod(String methodName, String returnType, String privacyModifier, Map<String,String> parameters);
```

## ClassInformation Services

#### List<FieldDeclaration> getFieldDeclarations():

```java
       /**
	 * Gets a list with the FieldDeclarations present in the current JavaTextEditor file
	 * 
	 * @return A list of FieldDeclaration objects
	 */
	public List<FieldDeclaration> getFieldDeclarations(){
		return fieldDeclarations;
	}
```

#### List<MethodDeclaration> getMethodDeclarations():

```java
       /**
	 * Gets a list with the MethodDeclarations present in the current JavaTextEditor file
	 * 
	 * @return A list of MethodDeclaration objects
	 */
	public List<MethodDeclaration> getMethodDeclarations(){
		return methodDeclarations;	
	}
```

#### List<String> getFields():

```java
       /**
	 * Gets a list with the name of the fields present in the current JavaTextEditor file
	 * 
	 * @return A list of String with the name of the fields
	 */
	public List<String> getFields(){
		processFields();
		return fields;
	}
```

#### List<String> getMethods():

```java
       /**
	 * Gets a list with the name of the methods present in the current JavaTextEditor file
	 * 
	 * @return A list of String with the name of the methods
	 */
	public List<String> getMethods(){
		methods.clear();
		
		for(MethodDeclaration m: methodDeclarations) {

			methods.add(m.getName().toString());
		}
		
		return methods;
	}
```

#### String getClassName():

```java
       /**
	 * Gets the name of the class present in the JavaTextEditor
	 * @return A String with the class name
	 */
	public String getClassName() {
		return file.getName().replace(".java", "");
	}
```

#### Map<String, String> getfieldNameType():

```java
       /**
	 * Gets a map with the name and type association of the fields present in the current JavaTextEditor file
	 * 
	 * @return A map containing the association between the field name and type:
	 * <br>
	 * <i>Map Keys:</i> field name
	 * <br>
	 * <i>Map Values:</i> field type (int, boolean, List<String>, ...)
	 */
	public Map<String, String> getfieldNameType(){
		processFields();
		return fieldNameType;
	}
```