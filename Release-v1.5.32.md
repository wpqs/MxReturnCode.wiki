### Additional Functionality

1. Support Azure Blob recording of errors (GetErrorUserMsg()) and logging - see [Implement Blob Messages](https://github.com/wpqs/MxReturnCode/wiki/Implementation-Blob-Messages)

2. Added MxErrorLog.GetProductName() - package product name of assembly passed to Init() or if not set MxLogMsg.DefaultContainerName

2. MxUserMsg supports messages that aren't errors - types warning, info, success, other (MxWarn, MxInfo, MxPass, MxErr, MxMsg)
   allows all text displayed to user from your code to be held in Resources so other languages are supported

3. Email reporting
	- Exception information and technical error message are not added to body of email - instead link to Blob reference
		avoids exposing potentially sensitive information to users in exceptions or technical error messags
    - AppName and AppVersion taken from Attributes set in Assembly passed in MxReturnCode.Init() 

4. Added MxErrorLog.IsValidEmail() - static method to provide uniform checking of email address

### Breaking changes

1.  IsContinue() removed
    functionality now provided by IsError() and IsError(true)
    CHECK: Replace IsContinue with IsError()

2.  ResetSuccess() removed
    no need to allow setting of _errorCode = NoResultError - see changes 3,4
    CHECK: Remove calls to ResetSuccess() 

3.  IsError() returns false if SetResult() or SetError() not called (_errorCode > MxErrorLog.NoError)
    avoids the need for IsContinue() in the body of a method
    CHECK: Code that depends on IsError() catching SetResult() not called

4.  IsError(true) returns false only if SetError() not called (_errorCode != MxErrorLog.NoError) 
    intended for error handling at the end of method as catches if SetResult not called or any other error
    CHECK: Add parameter for all IsError() statements involved in error handling

5.  IsSuccess(true) returns true if SetResult() not set
    The converse of IsError(true)
    CHECK: Add parameter for all IsSuccess() statements involved in error handling

6.  MxErrorLog.SuccesstReset renamed  MxErrorLog.SuccessReset
    fixed typo
    CHECK: Replace any existing use with new name

7.  MxErrorLog.UnknownError renamed NoResultError
    more descriptive name
    CHECK: Replace any existing use with new name

8.	MxErrorLog.MxErrNotFound moved to MxUserMsg.MxErrNotFound
    CHECK: Replace any existing use with new name

9.	MxUserMsg.MsgNotFound renamed MxUserMsg.MxMsgNotFound
    CHECK: Replace any existing use with new name

10.  MxErrorLog.DefaultReportErrorTo removed
	now provided by MxReturnCode.Init() param
	CHECK: Remove any existing use 

11. MxResult ctor MxReturnCode(string invokeDetails, T defaultResult = default(T), string reportTo = null) - removed reportTo param
	now provided by MxReturnCode.Init() param
	CHECK: Remove any existing use 

12. MxErrorLog ctor MxErrorLog(string invokeDetails, string reportTo = null) - removed reportTo param
	now provided by MxReturnCode.Init() param
	CHECK: Remove any existing use 
	
13. MxErrorLog.SetReportErrorTo() replaced with MxResultCode.SetReportErrorTo
	CHECK: Change any existing use to MxResultCode.SetReportErrorTo("email")

14. MxErrorLog.GetReportErrorTo() replaced with MxResultCode.GetReportErrorTo()
	CHECK: Change any existing use to MxResultCode.GetReportErrorTo()

15.  MxUserMsg.Init() replaced with MxReturnCode.Init()
    change in parameters to support Azure Blob recording of Technical errors and logging, default ReportTo email body text
    CHECK: Change MxUserMsg.Init() to MxReturnCode.Init() 
		    ensure passed Assembly has set properties | package | Product and File Assembly Version
			if emailBodyText set then it must contain MxErrorLog.EmailFurtheDetailsSection - this will be replaced by the value from GetErrorUserMsg();
   
16. GetErrorUserMsgHtml() paramters removed
    these parameters are now set MxReturnCode.Init()
    CHECK: Remove parameters from GetErrorUserMsgHtml()

17. GetErrorTechMsg() change to error text
    when _errorCode == NoResultError returns "SetResult() not called" rather than "no error,  SetSuccess() not called"
    CHECK: Change any code that depends on the exact text returned by GetErrorTechMsg() when errorCode == NoResultError

18. GetErrorUserMsg() added param string userId and logError
    Support for SendLogMsg(userId) 
	CHECK: Add userId / logError where appropriate and any invocation that didn't use old first param default value 

### Bug Fixes

1.  Change in += operator so _errorCode = MxErrorLog.NoError if callto called SetResult() and has same MxReturnCode<type> as callby 
    correctly handles SetResult() in callby method 
   
2.  Change in += operator so any error in callby method isn't overwritten by callto
    Captures first error even if IsSuccess() is not a condition of calling a subsequent method

3.  SetResult() clears all Error fields not just _errorCode

4.  MxErrorLog.GetErrorUserMsgHtml() crashes if emailBodyPreamble is null and error is reportable
    Default emailBodyPreamble text now set in MxUserMsg.Init() 

5.  MxUserMsg.MxMsgNotFound and MxUserMsg.MxErrNotFound changed from public const string to public static readonly string 

6.  MxErrorLog.ResultSet and nine others changed from public const string to public static readonly string

