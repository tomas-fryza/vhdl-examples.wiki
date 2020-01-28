1. Create a new porting file **Project > New Source... > Implementation Constraints File** with file name `coolrunner` and copy/paste the following code to `coolrunner.ucf` file.

```bash
#-----------------------------------------------------------------------
# Brno University of Technology, Department of Radio Electronics
#-----------------------------------------------------------------------
# Author(s):   Tomas Fryza (tomas.fryza@vut.cz), Xilinx
# Created:     2019-01-17 10:07
# Last update: 2019-04-24 11:05
# Board:       CoolRunner-II CPLD starter board
#-----------------------------------------------------------------------
# Description: Constraints file with pin assignments.
#-----------------------------------------------------------------------

#-----------------------------------------------------------------------
# Buttons & switches
#-----------------------------------------------------------------------
# Two push buttons
NET BTN1            LOC = P94;
NET BTN0            LOC = P143;

# Two slide switches
NET SW1             LOC = P124;
NET SW0             LOC = P39;

#-----------------------------------------------------------------------
# Clock
#-----------------------------------------------------------------------
#NET clk_i           LOC = P38;

#-----------------------------------------------------------------------
# Four discrete LEDs
#-----------------------------------------------------------------------
NET LD3            LOC = P64;
NET LD2            LOC = P66;
NET LD1            LOC = P68;
NET LD0            LOC = P69;

#-----------------------------------------------------------------------
# Four-digit time-multiplexed seven-segment LED display
#-----------------------------------------------------------------------
# Digit
#NET disp_dig_o<3>   LOC = P130;
#NET disp_dig_o<2>   LOC = P129;
#NET disp_dig_o<1>   LOC = P128;
#NET disp_dig_o<0>   LOC = P126;

# Seven-segment LED segments
##NET disp_seg_o<7>   LOC = P59;  # decimal point
#NET disp_seg_o<6>   LOC = P56;  # segment a
#NET disp_seg_o<5>   LOC = P53;  # segment b
#NET disp_seg_o<4>   LOC = P60;  # segment c
#NET disp_seg_o<3>   LOC = P58;  # segment d
#NET disp_seg_o<2>   LOC = P57;  # segment e
#NET disp_seg_o<1>   LOC = P54;  # segment f
#NET disp_seg_o<0>   LOC = P61;  # segment g




#-------------------------------------------------------------------------------
# Brno University of Technology, Department of Radio Electronics
#-------------------------------------------------------------------------------
# Author(s): Tomas Fryza (tomas.fryza@vut.cz), Xilinx
# Date: 2019-01-17 10:07:25
# Board: CoolRunner-II CPLD starter board
# Description: Constraints file with pin assignments.
#-------------------------------------------------------------------------------

#-------------------------------------------------------------------------------
# Buttons & switches
#-------------------------------------------------------------------------------
# Two push buttons
#NET btn_i<1>            LOC = P94;
#NET btn_i<0>            LOC = P143;

# Two slide switches
#NET sw_i<1>             LOC = P124;
#NET sw_i<0>             LOC = P39;

#-------------------------------------------------------------------------------
# Clock
#-------------------------------------------------------------------------------
#NET clk_i               LOC = P38;

#-------------------------------------------------------------------------------
# Four discrete LEDs
#-------------------------------------------------------------------------------
#NET led_o<3>            LOC = P64;
#NET led_o<2>            LOC = P66;
#NET led_o<1>            LOC = P68;
#NET led_o<0>            LOC = P69;

#-------------------------------------------------------------------------------
# Four-digit time-multiplexed seven-segment LED display
#-------------------------------------------------------------------------------
# Digit enable
NET disp_digit_o<3>     LOC = P130;
NET disp_digit_o<2>     LOC = P129;
NET disp_digit_o<1>     LOC = P128;
NET disp_digit_o<0>     LOC = P126;

# Seven-segment LED segments
#NET disp_sseg_o<7>      LOC = P59;     # decimal point
NET disp_sseg_o<6>      LOC = P56;     # segment a
NET disp_sseg_o<5>      LOC = P53;     # segment b
NET disp_sseg_o<4>      LOC = P60;     # segment c
NET disp_sseg_o<3>      LOC = P58;     # segment d
NET disp_sseg_o<2>      LOC = P57;     # segment e
NET disp_sseg_o<1>      LOC = P54;     # segment f
NET disp_sseg_o<0>      LOC = P61;     # segment g
```

Save all files in menu **File > Save All**.

2. Connect CoolRunner-II CPLD starter board with computer via mini USB connector and Xilinx Platform Cable USB programmer via USB B connector. To generate programming file, select **Implementation** view, choose source file in Hierarchy part `top - Behavioral (top.vhd)`, and double click on **Generate Programming File** (part of **Implement Design** in Processes window).

    ![generate](Images/ise_generate.png)

3. If process "Generate Programming File" completed successfully, double click on **Configure Target Device** (also part of **Implement Design** in Processes window).

    ![configure](Images/ise_configure.png)

4. In new ISE iMPACT window, double click at **Boundary Scan**,

    ![boundary](Images/impact_boundary_org.png)

    right click at Boundary Scan window and select **Initialize Chain Ctrl+I**. Choose **Yes** in Auto Assign Configuration Files Query Dialog, select `top.jed` from your correct project folder, and confirm **OK** in Device Programming Properties dialog.

    ![chain](Images/impact_chain_org.png)

    Right click on Xilinx package symbol (make it green) and select **Program**.

    ![program](Images/impact_program_org.png)

    > **Note:** If configuration process seems to be successful, but application does not run, do not close programming ISE iMPACT window, go back to ISE Project Navigator, clean generated files in menu **Project > Cleanup Project Files...**, and generate programming file `top.jed` again.
    >

    **Do not close** ISE iMPACT window. If you want to reprogram target device, just right click on Xilinx package symbol (make it green) and select **Program**. There is no need to create a new Boundary Scan again. To erase configuration of target device, right click to Xilinx package, and select **Erase**.

### Useful tips
1. Any time you modified your code, make sure you save all files and generate a new programming file.

2. It is useful to clean up all generated files in menu **Project > Cleanup Project Files...** before a new programming file generation.

3. To close the project, use **File > Close Project**.
