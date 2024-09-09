# The REUSE_ALV_GRID_DISPLAY function.

The REUSE_ALV_GRID_DISPLAY is commonly used in ABAP to display data on the output.

In order for the reuse_alv_grid_display to work we need the followings:

1. A local/global (not DB) table that contains the retrieved data.

2. The layout structure.

3. The field catalog table. Is a table that contains all the fields we want to display on the output, the order of the field, the column title (if we don't need the standard one) and much more options.

_Only for adding or changing a button from the GUI_STATUS. Else the default/standard is used_

4. The PF_STATUS (GUI_STATUS). Is responsible for the button of the screen on ALV.

![image](https://github.com/user-attachments/assets/55fb1622-75f6-449e-ba75-f12dac63349d)

5. The USER_COMMAND. Is responsible to handle the events/click of the buttons.

`
FORM display_alv.

  gv_repid = sy-repid.

  CALL FUNCTION 'REUSE_ALV_GRID_DISPLAY'
    EXPORTING
*     I_INTERFACE_CHECK        = ' '
*     I_BYPASSING_BUFFER       = ' '
*     I_BUFFER_ACTIVE          = ' '
      i_callback_program       = gv_repid
      i_callback_pf_status_set = 'PF_STATUS'
      i_callback_user_command  = 'USER_COMMAND'
*     I_CALLBACK_TOP_OF_PAGE   = ' '
*     I_CALLBACK_HTML_TOP_OF_PAGE       = ' '
*     I_CALLBACK_HTML_END_OF_LIST       = ' '
*     I_STRUCTURE_NAME         =
*     I_BACKGROUND_ID          = ' '
*     I_GRID_TITLE             =
*     I_GRID_SETTINGS          =
      is_layout                = gs_layout
      it_fieldcat              = gt_fieldcat
*     IT_EXCLUDING             =
*     IT_SPECIAL_GROUPS        =
*     IT_SORT                  =
*     IT_FILTER                =
*     IS_SEL_HIDE              =
*     I_DEFAULT                = 'X'
*     I_SAVE                   = ' '
*     IS_VARIANT               =
*     IT_EVENTS                =
*     IT_EVENT_EXIT            =
*     IS_PRINT                 =
*     IS_REPREP_ID             =
*     I_SCREEN_START_COLUMN    = 0
*     I_SCREEN_START_LINE      = 0
*     I_SCREEN_END_COLUMN      = 0
*     I_SCREEN_END_LINE        = 0
*     I_HTML_HEIGHT_TOP        = 0
*     I_HTML_HEIGHT_END        = 0
*     IT_ALV_GRAPHICS          =
*     IT_HYPERLINK             =
*     IT_ADD_FIELDCAT          =
*     IT_EXCEPT_QINFO          =
*     IR_SALV_FULLSCREEN_ADAPTER        =
* IMPORTING
*     E_EXIT_CAUSED_BY_CALLER  =
*     ES_EXIT_CAUSED_BY_USER   =
    TABLES
      t_outtab                 = gt_out_alv
    EXCEPTIONS
      program_error            = 1
      OTHERS                   = 2.
  IF sy-subrc <> 0.
* Implement suitable error handling here
  ENDIF.

ENDFORM.

FORM fieldcatalog.

  CLEAR: wa_fieldcat.
  wa_fieldcat-fieldname = 'QMNUM'.
  wa_fieldcat-ref_fieldname = 'QMNUM'.
  wa_fieldcat-ref_tabname = 'QMEL'.
  APPEND wa_fieldcat TO gt_fieldcat.

  CLEAR: wa_fieldcat.
  wa_fieldcat-fieldname = 'PARVW'.
  wa_fieldcat-ref_fieldname = 'PARVW'.
  wa_fieldcat-ref_tabname = 'IHPA'.
  APPEND wa_fieldcat TO gt_fieldcat.

  CLEAR: wa_fieldcat.
  wa_fieldcat-fieldname = 'PARNR'.
  wa_fieldcat-ref_fieldname = 'PARNR'.
  wa_fieldcat-ref_tabname = 'IHPA'.
  APPEND wa_fieldcat TO gt_fieldcat.

ENDFORM.

FORM build_layout.

  gs_layout-colwidth_optimize = 'X'.
  gs_layout-zebra = 'X'.
  gs_layout-box_fieldname = 'CHECKED'.

ENDFORM.

FORM user_command USING pi_ucomm LIKE sy-ucomm
                          pi_selfield TYPE slis_selfield.

  CASE pi_ucomm.
    WHEN 'DEL_ROW'.
      BREAK e0005842.
  ENDCASE.

ENDFORM.

FORM status_set USING pi_extab TYPE slis_t_extab.

  SET PF-STATUS 'ZSTANDARD' EXCLUDING pi_extab.

ENDFORM.
`