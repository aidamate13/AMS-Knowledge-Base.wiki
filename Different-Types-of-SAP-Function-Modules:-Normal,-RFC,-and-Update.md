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



***

# Requirement :-
* Suppose, we have a vendor portal which is extended to SAP.
* So, the requirement is when Vendor Login to the Portal, We have to show him the list of Purchase Order though RFC.

# Solution :-

## Part 1 :- Creating function Module

* Step 1 :- Go to SE37.

* Step 2 :- Give name and function group.

![image](https://github.com/user-attachments/assets/648aaeb9-4b0d-48c9-88f9-5a921843fc1d)

* Step 3 :- Open the attributes tab and select remote enabled module.

![image](https://github.com/user-attachments/assets/968a47cd-6349-486d-8f64-59065edc7545)

* Step 4 :- Take import parameters.

![image](https://github.com/user-attachments/assets/134d9e1c-282c-44b5-8e48-c8794a5eb238)

* Step 5:- Give a export parameter to display the message in export section.

![image](https://github.com/user-attachments/assets/372ae28e-5687-48ee-9ad4-5f690b62f393)

* Step 6 :- define parameters in tables section.

![image](https://github.com/user-attachments/assets/9c8f4395-9b4b-4fff-84f3-dde5038888cc)

* Step 7 :- Write the logic in source code.

![image](https://github.com/user-attachments/assets/3c2ae33f-e2d3-46b2-a837-474ce809b041)


## Part 2 :- Creating RFC Destination

* Step 1 :- go to SM59 and click on ABAP connections.

![image](https://github.com/user-attachments/assets/7e7a746b-09b2-4a50-8511-2da8f08ad37d)

* Step 2 :- Click on create button.

* Step 3 :- Provide the destination → connection type → description → target host → instance number

![image](https://github.com/user-attachments/assets/37366997-8625-4e35-9432-49f6c4498365)

Press enter.

* Step 4 :- Click on Login and security.

* Step 5 :- In the login and security → provide language → client number → user → password → click on save.

![image](https://github.com/user-attachments/assets/ef55a7d1-9c42-4e6c-9271-5e850d13f3fa)

* Step 6 :- Click on Connection test.

![image](https://github.com/user-attachments/assets/54173f3e-7418-41d1-93bb-c5ce44e3a729)

As you can see connection was successful.


## Part 3 :- Calling RFC in the program.

* Step 1 :- Go to ABAP editor and create a executable program.

* Step 2 :- Follow the below program.

![image](https://github.com/user-attachments/assets/6d7f45f8-d3d1-4429-85c5-41034b2283f2)

We have used the destination of our RFC.


## Code Example :-
```abap
*Start of Program
***********************

DATA : lt_ekko TYPE TABLE OF ekko,
       lt_ekpo TYPE TABLE OF ekpo,
       gv_msg  TYPE string.

PARAMETERS : p_lifnr TYPE lifnr,
             p_ebeln TYPE ebeln.

START-OF-SELECTION.

  CALL FUNCTION 'ZAR_VENDOR_PO' DESTINATION 'ZDRFC'
    EXPORTING
      ip_lifnr = p_lifnr
      ip_ebeln = p_ebeln
    IMPORTING
      ep_msg   = gv_msg
    TABLES
      ot_ekko  = lt_ekko
      ot_ekpo  = lt_ekpo.

  IF lt_ekko is not INITIAL.

    CL_DEMO_OUTPUT=>DISPLAY( lt_ekko ).

  ELSEIF lt_ekpo[] is not INITIAL.
    CL_DEMO_OUTPUT=>DISPLAY( lt_ekpo ).

  ELSE.
    WRITE : gv_msg.

  ENDIF.

**********************************
*End of Program

```
