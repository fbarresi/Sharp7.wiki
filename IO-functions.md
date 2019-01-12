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
```c#
public int ReadArea(int Area, int DBNumber, int Start, int Amount, int WordLen, byte[] Buffer)
```

```c#
public int ReadArea(int Area, int DBNumber, int Start, int Amount, int  WordLen, byte[] Buffer, ref int BytesRead)
```

#### Parameters

|Name|Type|Note|
| ------------- | ------------- | ------------- |
|Area|int|Area identifier|
|DBNumber|int|DB Number (if Area = S7AreaDB, otherwise ignored)|
|Start|int|Offset to start|
|Amount|int|Amount of elements to read (Quantity, not the size)|
|WordLen|int|Word Size|
|Buffer|int|Buffer|
|BytesRead|int|Number of bytes read|

##### Area Table
|Name|Value|Meaning|
| ------------- | ------------- | ------------- |
|S7Consts.S7AreaPE|0x81|Process inputs|
|S7Consts.S7AreaPA|0x82|Process outputs|
|S7Consts.S7AreaMK|0x83|Merkers|
|S7Consts.S7AreaDB|0x84|DB|
|S7Consts.S7AreaCT|0x1C|Counters|
|S7Consts.S7AreaTM|0x1D|Timers|

##### WordLen Table
|Name|Value|Meaning|
| ------------- | ------------- |
|S7Consts.S7WLBit|0x01|Bit (inside a word)|
|S7Consts.S7WLByte|0x02|Byte (8 bit)|
|S7Consts.S7WLWord|0x04|Word (16 bit)|
|S7Consts.S7WLDWord|0x06|Double Word (32 bit)|
|S7Consts.S7WLReal|0x08|Real (32 bit float)|
|S7Consts.S7WLCounter|0x01C|Counter (16 bit)|
|S7Consts.S7WLTimer|0x01D|Timer (16 bit)|


#### Return value

· 0 : The Client is successfully connected (or was already connected).

· Other values : see the Errors Code List. 

#### Remarks

As said, every data packet exchanged with a PLC must fit in a PDU, whose size is fixed and varies from 240 up to 960 bytes.

This function completely hides this concept, the data that you can transfer in a single call depends only on the size available of the data area (i.e. obviously, you cannot read 1024 bytes from a DB whose size is 300 bytes).

If this data size exceeds the PDU size, the packet is automatically split across more subsequent transfers.

If either S7AreaCT or S7AreaTM is selected, WordLen must be either S7WLCounter or S7WLTimer (However no error is raised and the values are internally fixed).

Your buffer should be large enough to receive the data.

Particularly: **Buffer size (byte) = Word size * Amount**

Where:

||Word size|
| ------------- | ------------- |
|S7Consts.S7WLBit|1|
|S7Consts.S7WLByte|1|
|S7Consts.S7WLWord|2|
|S7Consts.S7WLDWord|4|
|S7Consts.S7WLReal|4|
|S7Consts.S7WLCounter|2|
|S7Consts.S7WLTimer|2|

#### Notes
* When **WordLen = S7WLBit** the Offset (Start) must be expressed in bits.
E.g. The Start for DB4.DBX10.3 is (10*8)+3 = 83.

* Since Amount is the number of elements read, BytesRead returns the effective number of bytes.

### WriteArea
#### Description

This is the main function to write data into a PLC. It’s the complementary function of ReadArea(), the parameters and their meanings are the same.

The only difference is that the data is transferred from the byte buffer into PLC.

#### Declaration
```c#
public int WriteArea(int Area, int DBNumber, int Start, int Amount, int WordLen, byte[] Buffer)
```
```c#
public int WriteArea(int Area, int DBNumber, int Start, int Amount, int WordLen, byte[] Buffer, ref int BytesWritten)
```

See [ReadArea](https://github.com/fbarresi/Sharp7/wiki/IO-functions#ReadArea) for parameters and remarks.
 

Use [S7Helper](https://github.com/fbarresi/Sharp7/wiki/S7Helper) methods to insert S7 data types (int, word, real …) into the byte buffer.

 