In order to be able to extend this component the user must create an extension with the help of <i>MANIFEST.MF</i>. In the <i>Extension</i> tab you should create a new element by giving it a class and a name for respective button (field <i>buttonText</i>)

![Extension image](https://user-images.githubusercontent.com/43990364/72075176-23f23280-32eb-11ea-960d-d57d3d297964.PNG)

To extend this component you will need to implement the following interface. It allows the user to return a String with the code to generate upon pressing the respective component extension button with the help of ClassInformation and CodeGenerator Services.. 

```java
       /**
	 * Generates the code to be inserted in the JavaTextEditor upon pressing the respective button
	 * 
	 * @param editor ClassInformation object which contains methods that support the generation of new code
	 * @param codeGenServices CodeGeneratorServices object that provides the functionalities of all the buttons present in the CodeGenerator interface and extras
	 * 
	 * @return A String with the code generated
	 */
	String generateCode(ClassInformation editor, CodeGeneratorServices codeGenServices);
```

Here is the code for the code generation component extension provided in this repository, which implements the equals method:

```java
<extension
         point="pt.iscde.codegenerator.userCode">
      <userCode
            class="pt.iscde.codegenerator.ext.CodeGen"
            buttonText="Equals Method">
      </userCode>
        
   </extension>
```