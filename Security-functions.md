With these functions is possible to know the current protection level, and to set/clear the current session password.

Especially because, if you look at the source code, there is an encoding function that translates the plain password before send it to the PLC.

**PASSWORD HACKING IS VERY FAR FROM THE AIM OF THIS PROJECT**

Detailed information about the protection level can be found in §33.19 of  "System Software for S7-300/400 System and Standard Functions".

|Function|Purpose|
| --- | --- |
|[SetSessionPassword](https://github.com/fbarresi/Sharp7/wiki/Security-functions#setsessionpassword) | Send the password to the PLC to meet its security level (login)|
|[ClearSessionPassword](https://github.com/fbarresi/Sharp7/wiki/Security-functions#clearsessionpassword)|Clears the password set for the current session (logout)|
|[GetProtection](https://github.com/fbarresi/Sharp7/wiki/Security-functions#getprotection)|Gets the CPU protection level info|

### SetSessionPassword
#### Description

Send the password to the PLC to meet its security level.

#### Declaration
```c#
public int SetSessionPassword(string Password);
```

#### Parameters

Type

Dir.

 

Password

String

In

8 chars UTF-8 string

 
#### Return value

* 0 : The function was accomplished with no errors.
* Other values : see the Errors Code List. 

#### Remarks

A password accepted by a PLC is an 8 chars string, a greater password will be truncated, and a smaller one will be "right space padded".


### ClearSessionPassword
#### Description

Clears the password set for the current session (logout).

#### Declaration
```c#
public int ClearSessionPassword()
```

#### Return value

* 0 : The function was accomplished with no errors.
* Other values : see the Errors Code List. 


### GetProtection
#### Description

Gets the CPU protection level info.

#### Declaration
```c#
public int GetProtection(ref S7Protection Protection)
```
#### Parameters