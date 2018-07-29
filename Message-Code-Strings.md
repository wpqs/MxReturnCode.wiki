When adding MxReturnCode to your project

1. Create a class for defining your User Messages, for example 

`    public static class UserMsg
    {
        public const string SupportedCultures = "en;fr-FR;";      //must end with ;
        //resource strings for ReturnCode.SetError(param=errorMsgUserKey)
        //---------------------------------------------------------------
            //Messages
        public const string MxMsgNotFound = "MxMsgNotFound";      //"Message not found. Coding defect. Please report this problem" 
            //Errors - first sentence=summary. last sentence=action. [rest]=detail (full stop + space after summary and details, but not after action)
        public const string MxErrTest = "MxErrTest";              //"Error test. Coding defect. Please report this problem"
        //end of resource strings

    }`

2. Add a string for each additional message you create in your project following the convention of MxMsgNotFound and MxErrTest. If you intend to publish your package then choose a prefix that is likely to be unique rather than Mx.

3. For each of your projects that will display user messages create a resource file within the Properties folder for each of the cultures you want to support (see UserMsg.SupportedCultures). You must support 'en' and set your project's Assembly Neutral Language as 'en' (English without any qualifying culture like GB, US). The resource file to support 'en' must be called 'Resources.resx' and the resource files to support other cultures must have the name of the culture in the name, for example 'Resources.fr-FR.resx'.

4. Add strings for each user message defined in UserMsg to each of the resources files you have created. User error messages should follow the convention documented in UserMsg for MxErrTest. You must add a string for MxMsgNotFound and format its value like a User error message - i.e. "Message not found. Coding defect. Please report this problem"
