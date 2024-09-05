>[!NOTE]
>We know that background jobs run by their own in the background and there is no interaction with them.
>Now, Suppose a background job got executed and we are getting some wrong data in the output, then how will I debug my background job.

## Transaction code for Debugging :-

* Step 1 :- Go to SM37 transaction code and give a job name into it.

* Step 2 :- Click on execute button.

![image](https://github.com/user-attachments/assets/b4d7a472-bdc6-410a-917f-af5af4bae459)

* Step 3 :- Now write JDBG transaction code and press enter.

![image](https://github.com/user-attachments/assets/3c80f9ef-4f12-4c2b-94b5-fe2470a40488)

We can see, we have entered into the debugging mode.

Now, Press F7 multiple times until you reach the program in which you have written your entire code.

![image](https://github.com/user-attachments/assets/d88e68a9-b9b5-49d9-a069-14e8acb8d4d5)

Here, you can debug your program as you want