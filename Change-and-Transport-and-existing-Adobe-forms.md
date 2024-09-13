# Change and Transport and existing Adobe forms
> On S/4 HANA Cloud

> [!IMPORTANT]
> As always we are starting by making a version check in all the systems.

After checking the versions, we download the form that we need to make the change.
Use the search bar to find the App/Tcode. The Forms are stored on the following App
### Maintain Form Templates
![image](https://github.com/user-attachments/assets/a201f61f-6d1a-406c-84cc-de4d77d10ce5)

The App displays the Name of the form, a small description for what this form is used and also the available languages (translations) of the form.

![image](https://github.com/user-attachments/assets/c732ef09-4b17-4fc2-ae8e-948db1e9251d)

By selecting the Form, we can download the original or the translated form. and then perform any change with the program “Adobe LiveCycle Designer”.

![image](https://github.com/user-attachments/assets/bed52672-e793-41a5-be99-4b1d1f6c78b6)

The download contains a .zip file and inside 2 or 3 files (depending on if we select the master or not) and we open the file with the same name as the form with the extension .xdp. 

![image](https://github.com/user-attachments/assets/e880416a-f46a-44e0-9c64-019e1abdcd10)

After the changes, we go to the app and upload the form.

All the objects are stored inside a Software Collection. In our case we can see to which collection the object is assigned if we click the Versions button.

![image](https://github.com/user-attachments/assets/3a3058e9-fdcf-442f-a9ca-a10b8c94d048)

Because now we already have a collection, the object is already saved in it. So now we have to transport the object. The App we need “Export Software Collection”.

![image](https://github.com/user-attachments/assets/a50141c0-642e-4861-a9e4-ecdf375dd2ca)

We search for the Identifier (Collection) on the left side bar.

![image](https://github.com/user-attachments/assets/9ae30fb8-9f5a-493b-8616-646badd7b32c)

On tab CONTENT we see the object/objects that we have changed on the same Collection.

We select the object that we want to transport, and we press on Export (top right).

![image](https://github.com/user-attachments/assets/57d658a1-22d9-4355-b8cb-bf79f3c21724)

If we want to transport only the objects that we have changed, we should select the Changed and Deleted Items.

![image](https://github.com/user-attachments/assets/10fe213f-5e6c-477a-af33-29ea26971c19)

It's not necessary but we can add a Note with the ticket number.

![image](https://github.com/user-attachments/assets/76bcf481-4e2a-4cf3-bf1c-ea0ee90657d7)

![image](https://github.com/user-attachments/assets/1214eaec-2649-4e7a-976c-52f6c1c2e27f)

**<ins>Keep in mind that</ins>**: In case we select All items, if the other objects are unchanged then we can transport the Collection without any issue based on the following note. But if there are changed objects that we don’t want to be transported then we have to revert the changes back to the previous version.

For changed objects:

If the transport is set to automatically import, unfortunately there isn’t any way to cancel the transport. So, if for any reason we should cancel the changes (in case we select All items by mistake and there is an object that wasn’t ready to be transported) we must revert the object and make a new transport with the previous changes.

![image](https://github.com/user-attachments/assets/020e29c2-b423-4a34-99da-7a7ada9594f7)

For unchanged objects:

Note 3103104 says that it’s safe to be transported.

![image](https://github.com/user-attachments/assets/a24258d7-022d-4573-bcaa-26fc53add6e9)

An example of All items selected.

![image](https://github.com/user-attachments/assets/9a02a161-1a4f-407c-a331-34f4bb4632fb)

![image](https://github.com/user-attachments/assets/1009fff6-b52f-4fcd-b020-4bff9b63c634)

After the successful Export, can go the system that we have to transport “Test” and open the App “Import Collection”.

![image](https://github.com/user-attachments/assets/af066018-8d40-4e21-aafa-835158963fdb)

Below we select the Collection that we have exported from DEV, and we click the Name of it.

![image](https://github.com/user-attachments/assets/ab2faa94-c62b-4f85-8d51-f70e8a068b61)

Then we select the object that we want to import and then press manual import.

![image](https://github.com/user-attachments/assets/618e3317-c2a6-4bcf-b3e3-498f48843987)

We wait a few seconds/minutes and the transport is done into the Test system.