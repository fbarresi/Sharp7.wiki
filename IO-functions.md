These functions allow the S7Client to exchange data with a PLC.

|Function|Purpose|
| ------------- | ------------- |
|[ReadArea](https://github.com/fbarresi/Sharp7/wiki/IO-functions#ReadArea)|Reads a data area from a PLC|
|[WriteArea](https://github.com/fbarresi/Sharp7/wiki/IO-functions#WriteArea)|Writes a data area into a PLC|
|[ReadMultiVars](https://github.com/fbarresi/Sharp7/wiki/IO-functions#ReadMultiVars)|Reads different kind of variables from a PLC simultaneously|
|[WriteMultiVars](https://github.com/fbarresi/Sharp7/wiki/IO-functions#WriteMultiVars)|Writes different kind of variables into a PLC simultaneously|

### ReadArea
#### Description

This is the main function to read data from a PLC.
With it you can read DB, Inputs, Outputs, Merkers, Timers and Counters.

#### Declaration

public int ReadArea(int Area, int DBNumber, int Start, int Amount, int WordLen, byte[] Buffer)


public int ReadArea(int Area, int DBNumber, int Start, int Amount, int  WordLen, byte[] Buffer, ref int BytesRead)

