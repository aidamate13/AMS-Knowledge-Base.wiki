>[!NOTE]
> SAP has provided us a class CL_EXITHANDLER for classical BADI purpose.
> We will use GET_INSTANCE method of CL_EXITHANDLER class to find the classic BADI for our requirement.


Requirement :-
While creating a material through MM01 transaction code,

![image](https://github.com/user-attachments/assets/c8c5a8bc-f2f1-4041-9894-1a573bd8211b)

![image](https://github.com/user-attachments/assets/f3716e7c-c483-4246-a996-38bbf15fc3e9)

The Customer wants that if I am providing basic unit of measure as KG then I should get a error, when I click on save button.



## **Ways to find a Classical BADI :-**

There are mainly three ways to find a Classical BADI , I will discuss the first one here and then I will discuss the rest of the two in the next part.
In this part, we will find our required Classical BADI through debugging.

**Finding Classical BADI for the above requirement :-**

* Step 1 :- Go to SE24 transaction code and display class CL_EXITHANDLER → double click on GET_INSTANCE method.

![image](https://github.com/user-attachments/assets/aeef331c-bd7e-49d1-a827-24978d3399c0)

Put a debugger as shown above.

* Step 2 :- Now go to mm01 transaction code for our requirement.

![image](https://github.com/user-attachments/assets/fec961b8-a75d-42d5-bf69-6f7fdd5c5220)

* Step 3 :- Click on save button → It will take you to the debugging mode.

![image](https://github.com/user-attachments/assets/83f5b8c6-d3b6-4535-b65b-97389ca63156)

* Step 4 :- Whatever BADI is available in this program, you get in the variable EXIT_NAME, you just need to keep pressing F8.

> [!NOTE]
> Whatever BADI you will get here, you need to go to SE18 and check the BADI that it fits to your requirement or not.

* Step 5 :- For the above requirement, the suitable BADI is given below.

![image](https://github.com/user-attachments/assets/034ee516-4d17-476b-b470-ad64d17dd7ea)

In this BADI_MATERIAL_CHECK we have a dedicated method which we will use for our requirement.

![image](https://github.com/user-attachments/assets/6110fb41-79f7-42fb-b5d0-24c5c7bbb2ad)


## **Implementing Classic BADI for our requirement :-**

* Step 1 :- Go to SE19 transaction code and select Classic BADI radio button.

![image](https://github.com/user-attachments/assets/e2f7da54-1536-45d2-b50a-8cef34e7be4c)

* Step 2 :- Pass the name of the BADI that we have found above in the debugging and click on create button.

![image](https://github.com/user-attachments/assets/7ad77e2e-50fb-42bc-acac-3a08bb2bbd99)

Provide a implementation name for our BADI.

![image](https://github.com/user-attachments/assets/1a2f7f7d-55de-4343-a9aa-0a5be574bd83)

* Step 3 :- Click on the interface tab → The name of the implementing class will be appeared automatically.

![image](https://github.com/user-attachments/assets/28626ced-c1c3-4576-a694-b38922ce5e02)

* Step 4 :- Double Click on the implementing class.

![image](https://github.com/user-attachments/assets/3ea4bbca-70b4-4dfc-8b41-4b423fe6be4a)

* Step 5 :- Double click on the check data method to write the logic.

* Step 6 :- In this method we have a table WMEINH, where we will find the entered basis unit of measure from MM01 screen, So, We can write our logic here.

![image](https://github.com/user-attachments/assets/feb6f6ec-f812-41b8-acd9-1038a79ff193)

Now, go back to BADI and activate the BADI first.

![image](https://github.com/user-attachments/assets/a5f28c5d-20e8-47f7-afd1-2252d6b02b71)



## **Testing the Implementation :-**

Go to MM01 transaction code and fill the details.

![image](https://github.com/user-attachments/assets/e48c3797-6117-4688-b7e6-db86dfb72a0e)


Press enter and fill the rest of the details.

![image](https://github.com/user-attachments/assets/c7349135-11a4-4553-8142-df5380783fa2)

Click on save button.

![image](https://github.com/user-attachments/assets/0c376aed-decf-42a8-9397-96dcc79fa3f8)

**We got the error message.**



