When adding MxReturnCode to your project

1. Create a class for defining your User Messages, for example 
```
public static class UserMsg
{
public const string SupportedCultures = "en;fr-FR;";      //must end with ;

//Messages
public const string MxMsgNotFound = "MxMsgNotFound";
//"Message not found. Coding defect. Please report this problem" 

//Errors
public const string MxErrTest = "MxErrTest";
//"Error test. Coding defect. Please report this problem"
}
```
2. Add a string for each additional message you create in your project following the convention of MxMsgNotFound or MxErrTest. If you intend to publish your package then choose a prefix that is likely to be unique rather than Mx.

3. For each of your projects that will display user messages create a resource file for each of the cultures you want to support (see UserMsg.SupportedCultures). 

4. Add strings for each user message defined in UserMsg to each of the resources files you have created. User error messages should follow the convention - first sentence=summary. last sentence=action. [rest]=detail (full stop + space after summary and details, but not after action. 

5. When publishing a package with User Messages provide a copy of the associated UsrMsg class in the project's Wiki so people using your package know what strings they need to provide in their resources files. For example, anyone using MxResult knows they need to provide resource strings for "MxMsgNotFound" and "MxErrTest" as well as having a suggestion for their values.

### NOTES:
* You must add a string to your resources files for MxMsgNotFound and format its value like a User error message - i.e. "Message not found. Coding defect. Please report this problem"

* You must support 'en' and set your project's Assembly Neutral Language as 'en' (English without any qualifying culture like GB, US). 

* The resource file to support 'en' must be called 'Resources.resx' and the resource files to support other cultures must have the name of the culture in the name, for example 'Resources.fr-FR.resx'. To ensure the correct locations of these resource files select the Properties folder of the project (as shown in Solution Explorer), right click | Add new item - Resources File.

 
