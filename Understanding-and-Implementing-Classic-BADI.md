>[!NOTE]
> SAP has provided us a class CL_EXITHANDLER for classical BADI purpose.
> We will use GET_INSTANCE method of CL_EXITHANDLER class to find the classic BADI for our requirement.


Requirement :-
While creating a material through MM01 transaction code,

![image](https://github.com/user-attachments/assets/1263be7f-a2b8-4ae9-93f6-dc1278245d0c)

![image](https://github.com/user-attachments/assets/a55063d0-169a-452f-b3cb-fbae24fb4fc4)

The Customer wants that if I am providing basic unit of measure as KG then I should get a error, when I click on save button.



## **Ways to find a Classical BADI :-**

There are mainly three ways to find a Classical BADI , I will discuss the first one here and then I will discuss the rest of the two in the next part.
In this part, we will find our required Classical BADI through debugging.

**Finding Classical BADI for the above requirement :-**

* Step 1 :- Go to SE24 transaction code and display class CL_EXITHANDLER → double click on GET_INSTANCE method.

![image](https://github.com/user-attachments/assets/393286fb-bd21-4e1f-b52c-089c8d947834)

Put a debugger as shown above.

* Step 2 :- Now go to mm01 transaction code for our requirement.

![image](https://github.com/user-attachments/assets/5cd7888d-0ac9-4913-816c-ca4b97aba322)

* Step 3 :- Click on save button → It will take you to the debugging mode.

![image](https://github.com/user-attachments/assets/2866c81a-d37e-480b-b90a-d2250ffd4147)

* Step 4 :- Whatever BADI is available in this program, you get in the variable EXIT_NAME, you just need to keep pressing F8.

> [!NOTE]
> Whatever BADI you will get here, you need to go to SE18 and check the BADI that it fits to your requirement or not.

* Step 5 :- For the above requirement, the suitable BADI is given below.

![image](https://github.com/user-attachments/assets/5859e184-671d-43f9-a9d2-8a3aab564edc)

In this BADI_MATERIAL_CHECK we have a dedicated method which we will use for our requirement.

![image](https://github.com/user-attachments/assets/2192c975-03ae-4162-ad7e-b84c4c229e45)


## **Implementing Classic BADI for our requirement :-**

* Step 1 :- Go to SE19 transaction code and select Classic BADI radio button.

![image](https://github.com/user-attachments/assets/1f5baf09-a3b6-47ba-ada3-e74ccdcfccf1)

* Step 2 :- Pass the name of the BADI that we have found above in the debugging and click on create button.

![image](https://github.com/user-attachments/assets/8bf21f0a-cff2-4971-8119-f8252068f2a2)

Provide a implementation name for our BADI.

![image](https://github.com/user-attachments/assets/72f82f26-ffcc-44f6-a6dc-4825919f8d91)

* Step 3 :- Click on the interface tab → The name of the implementing class will be appeared automatically.

![image](https://github.com/user-attachments/assets/f42f3f97-b06f-4529-af22-c149e5e3cb45)

* Step 4 :- Double Click on the implementing class.

![image](https://github.com/user-attachments/assets/b178c232-f58c-4a11-9c1c-f165b2f3a15c)

* Step 5 :- Double click on the check data method to write the logic.

* Step 6 :- In this method we have a table WMEINH, where we will find the entered basis unit of measure from MM01 screen, So, We can write our logic here.

![image](https://github.com/user-attachments/assets/f0b73116-3daa-4082-b8a5-90d54c52f907)

Now, go back to BADI and activate the BADI first.

![image](https://github.com/user-attachments/assets/2f6b0cb8-bfe0-4503-8a42-c9921c4f032a)



## **Testing the Implementation :-**

Go to MM01 transaction code and fill the details.

![image](https://github.com/user-attachments/assets/2f680908-21b6-4017-a504-3a2347accd00)

Press enter and fill the rest of the details.

![image](https://github.com/user-attachments/assets/22b4a5e3-319c-474e-aabb-de27cfa359f3)

Click on save button.

![image](https://github.com/user-attachments/assets/cc793314-3253-48f2-b037-efc90d05ffba)

**We got the error message.**



