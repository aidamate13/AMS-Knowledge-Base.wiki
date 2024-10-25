### Intro

When it’s not possible to download the notes from the t-code SNOTE we can implement them manually.

Example of problem on download:

![image](https://github.com/user-attachments/assets/6388b5f2-d7cd-4ae9-9d8c-bb890869e548)

We check if the note already exist in the system by using t-code SNOTE and then select Note Browser: 

![image](https://github.com/user-attachments/assets/194a009c-bda5-4e6a-9db0-9c57a015c0e2)

We insert the note number and press execute.

![image](https://github.com/user-attachments/assets/7f626bee-a79d-43cb-8273-8d548383ba77)

We login on Sap Support Portal ([SAP support](https://support.sap.com/en/index.html)) with an account that has a password changed in the last 6 months in order to be able to download files.

After login, we search for the note (in our case is the 2911869) and we found on the header the download option:

![image](https://github.com/user-attachments/assets/b28086b9-eb86-47ff-ba0c-d86591f18627)

The download file is the following:

![image](https://github.com/user-attachments/assets/351e2de0-0195-43bf-a714-ef5d7ff1a9da)

This file needs to be unzipped by a program that is provided by SAP. (sapcar.exe can be download from the software center of SAP suspport)
We can create a temp fold in Desktop and add both files inside: 

![image](https://github.com/user-attachments/assets/242d2347-bcc0-4a6c-b4ff-e0b32a990bf5)

Now, in order to run the program, we must use CMD or Windows PowerShell.

### For the PowerShell and CMD execution:

Hold shift on keyboard and right click on the empty space of the folder. It shows the following option and we click on it:

![image](https://github.com/user-attachments/assets/0d11c65a-cc0f-495e-ab03-d4785377efe6)

And then the PowerShell its open with the full path of your folder.

In PowerShell need to write:

.\sapcar.exe -xvf .\XXXXX_the_downloaded_note_file.SAR

![image](https://github.com/user-attachments/assets/7c7ba01f-bb3d-49cc-b7fa-5b1b1c8db334)

In the CMD version you have to go to the path that is the program and also the .exe and SAR no needs to contain the “.\”

![image](https://github.com/user-attachments/assets/26138e5f-2974-4b6e-9ea5-a8f47a30604f)

And the result needs to be for both cases:

![image](https://github.com/user-attachments/assets/1d950bfd-e03f-4e9e-aac6-a8157aa64281)

The program returns a new file that is .zip and need to be unzipped by a common program (WinZip). Contains a .txt file that will be used into the sap.

![image](https://github.com/user-attachments/assets/8af2e028-184b-49d7-97e9-15f18de9d13c)

### Note Implementation

Now we have to go to SE38 and execute the report: SCWN_REGISTER_NOTES

At the selection screen insert the note number and execute:

![image](https://github.com/user-attachments/assets/93626e3c-4efc-4628-be80-380204600c7e)

Here we have 2 options, download and upload manually. We select the upload.

![image](https://github.com/user-attachments/assets/d27697fe-dcff-4b82-b9dc-c770b2f7df4d)

And then we select the .txt that was unzipped previously.

Now the note is uploaded but not yet implemented.

![image](https://github.com/user-attachments/assets/99007759-d822-4873-90bb-91ffd8a6a714)

If the note doesn’t contain any pre-implementation or prerequisites, we can press the execute button.

Else we can go to the t-code SNOTE and implement the note as usual.

![image](https://github.com/user-attachments/assets/f452f265-b712-4571-b31c-5473baf9cdeb)