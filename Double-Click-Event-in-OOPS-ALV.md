> [!NOTE] 
> DOUBLE_CLICK is an event in the ALV grid control and this is triggered when the user double clicks a selected cell.

To understand it more clearly, we will take requirement and implement it
Requirement :-
User will pass range of Sales Document number into the selection screen.
We will display details of Sales Document number from VBAK table in one column and as soon as User will double click on one row, we will get details from VBAP table as well in another container.
Solution 

Step 1 :- Create a executable program from ABAP Editor (SE38).

![image](https://github.com/user-attachments/assets/48e9caa1-5d8f-4483-a6d3-6821f9f2bafa)


Step 2 :- Firstly we need to create a type structure from VBAK table and another type structure from VBAP table.

![image](https://github.com/user-attachments/assets/9776153e-639c-4f51-a8b6-120028a17fe4)


Step 3 :- We need to create internal table and work area and also we will have to create objects of CL_GUI_ALV_GRID and CL_GUI_CUSTOM_CONTAINER.

![image](https://github.com/user-attachments/assets/61202715-4f1a-447f-b3f2-aeb85c046e38)


Step 4 :- We will have to create a class in which we will handle the double click event.

![image](https://github.com/user-attachments/assets/a4cd3441-599e-4c35-860b-4e7d45e09aae)


Step 5 :- Now we will create a select option for user input of Sales Document number.

![image](https://github.com/user-attachments/assets/3c6cda98-a9f8-4d45-ae4e-64255bcb4b3e)


Step 6 :- In Start of selection we will write the logic to fetch data and we will create the field catalog for first container for VBAK table..

![image](https://github.com/user-attachments/assets/189507f0-a6a9-45dd-9f84-7908e4c29d11)


Step 7 :- Now we will create object for CL_GUI_CUSTOM_COTAINER and CL_GUI_ALV_GRID and call set table for first display to display in ALV.

![image](https://github.com/user-attachments/assets/0c7a0b1d-9bca-41a8-b4dd-0512e34a8a22)


Step 8 :- We will handle the event for lo_grid1 object.

![image](https://github.com/user-attachments/assets/e6f3a974-efd6-444b-b685-b7fac2ede86f)


Step 9 :- Call screen ‘0100’.

![image](https://github.com/user-attachments/assets/e41d5ff9-3041-4288-8597-962424f2fb79)


Step 10 :- We will create two containers on screen 100.

![image](https://github.com/user-attachments/assets/8ebfeb18-0b56-400d-bdad-08624ba28de9)


Step 11 :- Now we will go to implementation part of method display where we will call method get_selected_rows to get selected rows.

![image](https://github.com/user-attachments/assets/c310409f-679a-4681-97fc-6e62f6eed64e)


Step 12 :- Here we will read the selected row and will fetch data based on selected row from VBAK table.

![image](https://github.com/user-attachments/assets/a2623890-210b-4ce7-b569-27baaeb320e6)


Step 13 :- We will find the field catalog for VBAP table and call method set table for first display.

![image](https://github.com/user-attachments/assets/54d4568e-fc78-4bde-a4d1-523ab05c16c8)


```abap

*&---------------------------------------------------------------------*
*& Report ZAR_DOCUBLE_CLICK_EVENT
*&---------------------------------------------------------------------*
*&
*&---------------------------------------------------------------------*
REPORT zar_docuble_click_event.

TYPES : BEGIN OF ty_vbak,
          vbeln TYPE vbeln_va,
          erdat TYPE erdat,
          erzet TYPE erzet,
          ernam TYPE ernam,
          vbtyp TYPE vbtypl,
        END OF ty_vbak.
TYPES : BEGIN OF ty_vbap,
          vbeln TYPE vbeln_va,
          posnr TYPE posnr_va,
          matnr TYPE matnr,
        END OF ty_vbap.

DATA : lt_vbak      TYPE TABLE OF ty_vbak,
       ls_vbak      TYPE ty_vbak,
       lt_vbap      TYPE TABLE OF ty_vbap,
       ls_vbap      TYPE ty_vbap,
       lt_fieldcat1 TYPE TABLE OF lvc_s_fcat,
       ls_fieldcat1 TYPE lvc_s_fcat,
       lt_fieldcat2 TYPE TABLE OF lvc_s_fcat,
       ls_fieldcat2 TYPE lvc_s_fcat,
       lo_cont1     TYPE REF TO cl_gui_custom_container,
       lo_cont2     TYPE REF TO cl_gui_custom_container,
       lo_grid1     TYPE REF TO cl_gui_alv_grid,
       lo_grid2     TYPE REF TO cl_gui_alv_grid.

CLASS local DEFINITION.
  PUBLIC SECTION.
    METHODS display FOR EVENT double_click OF cl_gui_alv_grid.

ENDCLASS.

CLASS local IMPLEMENTATION.
  METHOD display.
    DATA : lt_rows type table of LVC_S_ROW,
         ls_rows type LVC_S_ROW.
    CALL METHOD lo_grid1->get_selected_rows
      IMPORTING
        et_index_rows = lt_rows
*        et_row_no     =
        .
    read table lt_rows into ls_rows index 1.
    if sy-subrc eq 0.
      read table lt_vbak into ls_vbak with key vbeln = ls_rows-index.
      if sy-subrc eq 0.
        select vbeln posnr matnr
          from vbap
          into table lt_vbap
          where vbeln = ls_vbak-vbeln.

          clear lt_fieldcat2.

        ls_fieldcat2-scrtext_l = 'Sales Document Number'.
        ls_fieldcat2-fieldname = 'VBELN'.
        append ls_fieldcat2 to lt_fieldcat2.
        clear ls_fieldcat2.

        ls_fieldcat2-scrtext_l = 'Item Number'.
        ls_fieldcat2-fieldname = 'POSNR'.
        append ls_fieldcat2 to lt_fieldcat2.
        clear ls_fieldcat2.

        ls_fieldcat2-scrtext_l = 'Material Number'.
        ls_fieldcat2-fieldname = 'MATNR'.
        append ls_fieldcat2 to lt_fieldcat2.
        clear ls_fieldcat2.

        CALL METHOD lo_grid2->set_table_for_first_display
          CHANGING
            it_outtab                     = lt_vbap
            it_fieldcatalog               = lt_fieldcat2
          EXCEPTIONS
            invalid_parameter_combination = 1
            program_error                 = 2
            too_many_lines                = 3
            others                        = 4
                .

      endif.

    endif.

  ENDMETHOD.
ENDCLASS.

DATA : lv_vbeln TYPE vbeln_va.
SELECT-OPTIONS : s_vbeln FOR lv_vbeln.

START-OF-SELECTION.
select vbeln erdat erzet ernam vbtyp
  from vbak into table lt_vbak
  where vbeln in s_vbeln.

  if lt_vbak is NOT INITIAL.

    clear lt_fieldcat1.
    ls_fieldcat1-scrtext_l = 'Sales Document Number'.
    ls_fieldcat1-fieldname = 'VBELN'.
    append ls_fieldcat1 to lt_fieldcat1.
    clear ls_fieldcat1.

    ls_fieldcat1-scrtext_l = 'Creation Date'.
    ls_fieldcat1-fieldname = 'ERDAT'.
    append ls_fieldcat1 to lt_fieldcat1.
    clear ls_fieldcat1.

    ls_fieldcat1-scrtext_l = 'Time'.
    ls_fieldcat1-fieldname = 'ERZET'.
    append ls_fieldcat1 to lt_fieldcat1.
    clear ls_fieldcat1.

    ls_fieldcat1-scrtext_l = 'Created By'.
    ls_fieldcat1-fieldname = 'ERNAM'.
    append ls_fieldcat1 to lt_fieldcat1.
    clear ls_fieldcat1.

    ls_fieldcat1-scrtext_l = 'Document Category'.
    ls_fieldcat1-fieldname = 'VBTYP'.
    append ls_fieldcat1 to lt_fieldcat1.
    clear ls_fieldcat1.

create object lo_cont1
EXPORTING
  CONTAINER_NAME = 'CONT1'.
create object lo_grid1
EXPORTING
  I_PARENT = lo_cont1.
CALL METHOD lo_grid1->set_table_for_first_display
  CHANGING
    it_outtab                     = lt_vbak
    it_fieldcatalog               = lt_fieldcat1
  EXCEPTIONS
    invalid_parameter_combination = 1
    program_error                 = 2
    too_many_lines                = 3
    others                        = 4
        .

  create OBJECT lo_cont2
  EXPORTING
    CONTAINER_NAME = 'CONT2'.
  create object lo_grid2
  EXPORTING
    I_PARENT = lo_cont2.

  DATA(lo_obj) = new local( ).
  set HANDLER lo_obj->display for lo_grid1.

  CALL SCREEN '0100'.

  endif.

*&------------------------------------------------------------------
*&End of  Program
*&---------------------------------------------------------------------
``` 

**Execution Example**

Press F8 to execute.

![image](https://github.com/user-attachments/assets/92b2799d-f26a-4a36-a23b-1ef3cdb6d8c4)

![image](https://github.com/user-attachments/assets/c26b6d0e-6e42-4426-a779-bd23d849cba9)

Now double click on any row.

![image](https://github.com/user-attachments/assets/72f04b7d-2c22-4f69-b96f-4bc72cd09b9e)

