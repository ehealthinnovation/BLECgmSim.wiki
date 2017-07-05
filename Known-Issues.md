* Returning a non-zero from reading CGM status, even the session is not running.
    * Currently the default status return time-offset 0, status with Session Stopped Bit Set.
* Writing an incorrect time structure to the start session time characteristic causes sensor disconnection. (07e105020a2408f004) (Coded, not it return GATT error codes)
    * Date time with missing CRC will receive GATT error code 0x80
    * Date time with incorrect CRC will receive GATT error code 0x81

* CGM simulator should read the date/time from the phone upon connection
* CGM session start time default should be a real date, (optionally use the date/time pulled from the phone?)
* Sensor not connectable after being idle for ~1 min （Coded)
* Quality should be degrading from 100 to 0, and stay at 0 until session restart (coded)