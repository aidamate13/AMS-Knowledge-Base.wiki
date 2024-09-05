>[!NOTE]
>To send mail into PDF we will make use of the various standard classes of SAP related to BCS ( Business Communication Services ).
>Also, we have SBWP transaction code where we can see the mail which we have sent.
>We can use SOST transaction while sending the mail to external system in order to check whether everything works properly or not in our system.

# Implementation :-

* Step 1 :- Create a executable program in ABAP Editor.

* Step 2 :- Call the function module of our smartform in our program and get the OTF data.

![image](https://github.com/user-attachments/assets/284d62d4-3317-4b3f-99d0-87b5a945887a)

* Step 3 :- Now we have OTF data, so we will convert it to BIN_FILE using CONVERT_OTF function module, It will return me the BIN_FILE.

![image](https://github.com/user-attachments/assets/3f5fe5d0-ffe1-4a93-9e02-c40788a29b2d)

* Step 4 :- We have got our BIN_FILE in form of XSTRING format, now we need to convert it into binary format. So, we will use SCMS_XSTRING_TO_BINARY function module for the same purpose.

![image](https://github.com/user-attachments/assets/829df9b4-da32-41cc-ba54-b6a78b4fc0a9)


* Step 5 :- Now, we have the contents which I want to send a email, So now I will create a send request using CL_BCS class.

We have a CREATE_PERSISTENT method in CL_BCS class which we will use for create request purpose.
It will return me the object for CL_BCS class.

![image](https://github.com/user-attachments/assets/93471976-bf3f-4fb2-b4d9-19d6349440e5)

* Step 6 :- Now, we need to create the user where I want to send the email, Suppose I want to send the mail to a SAP user, so we will use CL_SAPUSER_BCS class to create SAP user.

We will use CREATE method , It will return us the SAP user object

![image](https://github.com/user-attachments/assets/bc4a481c-4df2-47c9-a153-126cb119f138)

* Step 7 :- Since, I have got the user, so now, I can add the recipient, so for adding the recipient I will CL_BCS class.

We have ADD_RECIPIENT method in CL_BCS which we can use to add the recipient.
In this method we will pass the recipient ( i.e. object of SAP user class which we got above ).

![image](https://github.com/user-attachments/assets/d22c43b6-a3c0-449e-af0a-61adbc7cf566)

* Step 8 :- In the above step we have created a SAP user, now Suppose I want to send my document to any external user, then I will have to create a recipient for external user.

For the same purpose, we have CL_CAM_ADDRESS_BCS class.

![image](https://github.com/user-attachments/assets/7bbea943-61f0-42cf-aa5f-d920aa18f1e1)

* Step 9 :- So, we have got the external address, then we will add this recipient to CL_BCS class in the same way we added the SAP user to CL_BCS class.

![image](https://github.com/user-attachments/assets/4181c681-0a91-4909-a742-418727f54a1d)

* Step 10 :- Now, we have added the recipient, now we will create the document for the same purpose.

We will provide, subject, text and will attach the PDF for the same purpose in the document part.
We will use CREATE_DOCUMENT method of CL_DOCUMENT_BCS class to create the document.


![image](https://github.com/user-attachments/assets/f2976793-e0aa-4521-bec0-34e3a23aa693)

![image](https://github.com/user-attachments/assets/4d49d680-8400-464c-98a9-e8286551f0c3)

* Step 11 :- Now we need to attach the Title for Our Smartform, for the same purpose. We will use ADD_ATTACHMENT method for CL_DOCUMENT_BCS.

Also we will attach the binary file our smartform.

![image](https://github.com/user-attachments/assets/09104f2b-685d-42f4-aaa0-363896115b1e)

* Step 12 :- Now, we have to set the document before sending it.

So, we will use the SET_DOCUMENT method of CL_BCS class to set the document.
We will pass the object of CL_DOCUMENT_BCS class into this method.

![image](https://github.com/user-attachments/assets/04fd9808-d826-4e95-bfa7-3f319e5bc06b)

* Step 13 :- Since, I want to send my mail immediately, I will use SET_SEND_IMMEDIATELY method of CL_BCS class and pass it to true.

![image](https://github.com/user-attachments/assets/1b4f22df-a130-4015-8745-d32fe43a9613)

* Step 14 :- Now we will send the mail.

For this purpose, we will use SEND method of CL_BCS class.
It will return me true or false, whether mail is send or not.

![image](https://github.com/user-attachments/assets/b995841a-c05b-4456-8ceb-61541d9a52dc)

* Step 15 :- If the SEND returns the true value we, can commit the work.

![image](https://github.com/user-attachments/assets/a7154382-0f8a-4575-8a69-fc4de5b8cfa8)

```
*&---------------------------------------------------------------------*
*& Report ZAR_SMARTFORM_MAIL
*&---------------------------------------------------------------------*
*&
*&---------------------------------------------------------------------*
REPORT zar_smartform_mail.

DATA : lv_fm_name TYPE rs38l_fnam.

PARAMETERS : p_emp_id TYPE zar_employee_id.

CALL FUNCTION 'SSF_FUNCTION_MODULE_NAME'
  EXPORTING
    formname           = 'ZAR_SMARTFORM_IMAGE'
*   VARIANT            = ' '
*   DIRECT_CALL        = ' '
  IMPORTING
    fm_name            = lv_fm_name
  EXCEPTIONS
    no_form            = 1
    no_function_module = 2
    OTHERS             = 3.

DATA : ls_control    TYPE ssfctrlop,
       ls_job_output TYPE ssfcrescl.

ls_control-getotf = 'X'.

CALL FUNCTION lv_fm_name
  EXPORTING
    control_parameters = ls_control
    p_emp_id           = p_emp_id
  IMPORTING
*   DOCUMENT_OUTPUT_INFO       =
    job_output_info    = ls_job_output
*   JOB_OUTPUT_OPTIONS =
  EXCEPTIONS
    formatting_error   = 1
    internal_error     = 2
    send_error         = 3
    user_canceled      = 4
    OTHERS             = 5.

DATA : lt_lines TYPE TABLE OF tline.
DATA : lv_bin_file TYPE xstring.
CALL FUNCTION 'CONVERT_OTF'
  EXPORTING
    format                = 'PDF'
*   MAX_LINEWIDTH         = 132
  IMPORTING
*   BIN_FILESIZE          =
    bin_file              = lv_bin_file
  TABLES
    otf                   = ls_job_output-otfdata
    lines                 = lt_lines
  EXCEPTIONS
    err_max_linewidth     = 1
    err_format            = 2
    err_conv_not_possible = 3
    err_bad_otf           = 4
    OTHERS                = 5.

DATA : lt_binary_tab TYPE solix_tab.

CALL FUNCTION 'SCMS_XSTRING_TO_BINARY'
  EXPORTING
    buffer     = lv_bin_file
*   APPEND_TO_TABLE       = ' '
* IMPORTING
*   OUTPUT_LENGTH         =
  TABLES
    binary_tab = lt_binary_tab.

DATA : lo_bcs TYPE REF TO cl_bcs.

TRY.
    CALL METHOD cl_bcs=>create_persistent
      RECEIVING
        result = lo_bcs.
  CATCH cx_send_req_bcs.
ENDTRY.

DATA : lo_cl_sapuser_bcs TYPE REF TO cl_sapuser_bcs.

TRY.
    CALL METHOD cl_sapuser_bcs=>create
      EXPORTING
        i_user = 'S419AH02'
      RECEIVING
        result = lo_cl_sapuser_bcs.
  CATCH cx_address_bcs.
ENDTRY.

TRY.
    CALL METHOD lo_bcs->add_recipient
      EXPORTING
        i_recipient = lo_cl_sapuser_bcs
*       i_express   =
*       i_copy      =
*       i_blind_copy =
*       i_no_forward =
      .
  CATCH cx_send_req_bcs.
ENDTRY.

DATA : lo_external_user TYPE REF TO cl_cam_address_bcs.

TRY.
    CALL METHOD cl_cam_address_bcs=>create_internet_address
      EXPORTING
        i_address_string = 'atulsing2505@gmail.com'
*       i_address_name   =
*       i_incl_sapuser   =
      RECEIVING
        result           = lo_external_user.
  CATCH cx_address_bcs.
ENDTRY.

TRY.
    CALL METHOD lo_bcs->add_recipient
      EXPORTING
        i_recipient = lo_external_user
*       i_express   =
*       i_copy      =
*       i_blind_copy =
*       i_no_forward =
      .
  CATCH cx_send_req_bcs.
ENDTRY.

DATA : lt_text TYPE TABLE OF soli,
       ls_text TYPE soli.

ls_text-line = 'Dear Sir'.
APPEND ls_text TO lt_text.
CLEAR ls_text.

ls_text-line = 'Below is the attached Smartform'.
APPEND ls_text TO lt_text.
CLEAR ls_text.

ls_text-line = 'Thanx and Regards'.
APPEND ls_text TO lt_text.
CLEAR ls_text.

ls_text-line = 'Amrit Raj'.
APPEND ls_text TO lt_text.
CLEAR ls_text.

DATA : lo_document type ref to CL_DOCUMENT_BCS.

TRY.
    CALL METHOD cl_document_bcs=>create_document
      EXPORTING
        i_type    = 'RAW'
        i_subject = 'Employee Details'
*       i_length  =
*       i_language     = SPACE
*       i_importance   =
*       i_sensitivity  =
        i_text    = lt_text
*       i_hex     =
*       i_header  =
*       i_sender  =
*       iv_vsi_profile =
      RECEIVING
        result    = lo_document.
  CATCH cx_document_bcs.
ENDTRY.

DATA : lo_title type SO_OBJ_DES.
CONCATENATE 'Employee Id' ':' p_emp_id into lo_title.

TRY.
CALL METHOD lo_document->add_attachment
  EXPORTING
    i_attachment_type     = 'PDF'
    i_attachment_subject  = lo_title
*    i_attachment_size     =
*    i_attachment_language = SPACE
*    i_att_content_text    =
    i_att_content_hex     = lt_binary_tab
*    i_attachment_header   =
*    iv_vsi_profile        =
    .
  CATCH cx_document_bcs.
ENDTRY.

TRY.
CALL METHOD lo_bcs->set_document
  EXPORTING
    i_document = lo_document
    .
  CATCH cx_send_req_bcs.
ENDTRY.

TRY.
CALL METHOD lo_bcs->set_send_immediately
  EXPORTING
    i_send_immediately = 'X'
    .
  CATCH cx_send_req_bcs.
ENDTRY.

DATA : lv_result type OS_BOOLEAN.
TRY.
CALL METHOD lo_bcs->send
*  EXPORTING
*    i_with_error_screen = SPACE
  RECEIVING
    result              = lv_result
    .
  CATCH cx_send_req_bcs.
ENDTRY.

If lv_result is NOT INITIAL.
  COMMit work.

  message 'Mail is sent.' type 'S'.

else.
  message 'Message Mail is not sent' type 'E'.
endif.
```





