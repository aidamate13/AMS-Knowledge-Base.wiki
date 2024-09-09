# The REUSE_ALV_GRID_DISPLAY function

The REUSE_ALV_GRID_DISPLAY is commonly used in ABAP to display data on the output.

In order for the reuse_alv_grid_display to work we need the followings:

1. A local/global (not DB) table that contains the retrieved data.

2. The layout structure.

3. The field catalog table. Is a table that contains all the fields we want to display on the output, the order of the field, the column title (if we don't need the standard one) and much more options.

Only for adding or changing a button from the GUI_STATUS.

4. The PF_STATUS (GUI_STATUS). Is responsible for the button of the screen on ALV.

![image](https://github.com/user-attachments/assets/55fb1622-75f6-449e-ba75-f12dac63349d)

5. The USER_COMMAND. Is responsible to handle the events/click of the buttons.