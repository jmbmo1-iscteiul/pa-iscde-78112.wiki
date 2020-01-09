## Code Generator Interface

This code generation component has features that facilitate code generation, such as buttons for generating Getters / Setters, constructors, toString method, among others.

![interface](https://user-images.githubusercontent.com/43990364/72080050-fb226b00-32f3-11ea-87ad-210d1d70a02e.png)

The button that is represented by the text "Equals Code" is the result of the extension implemented by the plug-in specified on the Code Generator Extensions page.

## Functionalities

The code to be generated will always be inserted where the user's cursor is in the Java Text editor. It is therefore important to place the cursor at the desired position so that methods are not implemented inside others by mistake.

When pressed, most buttons will display a new window where you will be asked to select the fields on which code generation will work.

Below are images that represent what would happen if you press the button represented by the text "Generate toString Method"

![generateToString1](https://user-images.githubusercontent.com/43990364/72081570-a3d1ca00-32f6-11ea-8cde-0f5e2c83d865.png)

![generateToString2](https://user-images.githubusercontent.com/43990364/72081520-8b61af80-32f6-11ea-9bc6-dfed9ed2a9db.png)

## Error and Information Messages

When code generation is successful the code will be inserted at the position where the user cursor is, as explained previously. However, sometimes error or information messages will be shown when trying to generate code that already exists in the editor.

For example, when trying to add getters / Settes to a field that already has a getter, the following message appears. However, the code for the setter, which does not exist, is successfully entered.

![getterBolo](https://user-images.githubusercontent.com/43990364/72082090-8b15e400-32f7-11ea-9346-fe95e98c13b2.png)

When attempting to insert a constructor with the same type of parameters as another that already exists, the following message is shown.

![constructor](https://user-images.githubusercontent.com/43990364/72082239-c1ebfa00-32f7-11ea-9853-40f9772aad34.png)


