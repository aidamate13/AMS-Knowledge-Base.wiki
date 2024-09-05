## 1. Normal/Regular Function Module :-

* It can be called inside the system.

* Here Pass by value + Pass by reference both is fine.


## 2. RFC Function Modules :-

* You can call from same system or from another possible.

* In RFC function module you can only have pass by value.

* In the same system if you are going to add the DESTINATION

* NONE’ while calling the RFC then it’ll be called in separate session.


## 3. UPDATE Function Modules :-

* This is generally used to update the database record.

* Update Function Module can be called from the same system. ( Background RFC / trfc / grfc )

* This is used to achieve generally the SAP LUW.

* Some time we use from performance perspective also.

* When COMMIT WORK gets executed then Update starts getting executed.


> [!NOTE] Important Questions on Update Function Modules :-
> When Update function Module gets Triggered ?
> ON COMMIT WORK
> IF a update function module gets failed, under which transaction we can see that ?

> OR

> What is the T-Code for monitoring the Update function module failures ?

> SM13