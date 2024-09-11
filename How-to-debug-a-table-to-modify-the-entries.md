# There are 3 ways to change data into a table.

### First option: From Maintenance View (SM30)

The easiest way:

![image](https://github.com/user-attachments/assets/e5f16b79-7f2c-4373-b81e-b4a17382d99d)

But in order for this to work the table should have a maintenance view.

### First option: By activating debugger on SE16N (right before you execute the query)

In case the table doesn't have any view, we can go with the alternative way of debugger.

We go to SE16N and we activate the debugger by writing on command line the /H

![image](https://github.com/user-attachments/assets/f261a15d-6a7c-4215-bf49-4a8fadf93dee)

After that we change these 2 variables "GD-SAPEDIT" and "GD-EDIT":

From empty to 'X'.

![image](https://github.com/user-attachments/assets/7f439157-693a-4174-bd79-1e00c25b8bc9)

![image](https://github.com/user-attachments/assets/ee7288d5-6235-4fa7-bdff-cac6f1675e3d)

After that we press F8 or Continue button

![image](https://github.com/user-attachments/assets/ed701b33-6f9b-47cd-9b46-7420c5cf553c)

And now we can insert/delete/update a row of the table.

![image](https://github.com/user-attachments/assets/d5f80152-0b1c-439c-88de-b5d335e74b6c)


### First option: From a standard FM.

There is a standard FM "SE16N_INTERFACE" that can make above step automatically.

We go to SE37, we write the FM name and we press execute or F8.

![image](https://github.com/user-attachments/assets/31c92780-a471-406c-8ca4-7e05bf7847a3)

When we run the FM we populate the name of the table -> I_TAB (name), the edit -> I_EDIT (X) and the sap edit -> I_SAPEDIT (X)

![image](https://github.com/user-attachments/assets/d735a651-8990-46cd-856d-a2d4618629f0)

![image](https://github.com/user-attachments/assets/d57a2c61-40a7-43c3-baeb-eee6db8c8f9d)

After we click on execute or F8.

And now the table can be edited.

![image](https://github.com/user-attachments/assets/9de58574-f815-49d1-8c1c-ca0c22b7b31a)


