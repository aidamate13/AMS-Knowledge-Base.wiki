## How the timestamp is working and is calculating on SAP

The timestamps for example in table COEP are calculated based on the formula of "Seconds since 1.1.1990,0:00 GMT * 10000".

So the starting Date/Time for the seconds is the above.

To retrieve the timestamp you can use the FM:

"RKE_TIMESTAMP_CONVERT_INPUT"

![image](https://github.com/user-attachments/assets/54d04ea6-c4ad-46dd-a640-6444e80f308a)
