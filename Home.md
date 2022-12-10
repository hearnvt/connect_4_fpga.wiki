# connect_four_fpga
## High-level Description
This is a classic connect four game with six rows and seven columns. the user uses the buttons on the FPGA to hover over and select which column they want to drop their piece in.
## Background Information

## Description of Design

For this project, we used nine different modules, four to control the VGA and graphics being posted to the screen, and five more to control the logic for the game itself. They will all be described below.

### Top-Level Module (connect_4.v):
This module is where all of the previous logic modules are instantiated and used. It uses a FSM with four states: START, BOARD, COLUMN, and CLEAR. The START state ensures that nothing happens before the reset switch is set to 1. The BOARD state sets the point on the screen's X position and Y position to the indicated values indicated by the board.v module to the indicated colour. The COLUMN state does the same thing as the BOARD state, but gets the X position, Y position, and colour from piece_pos.v instead so that it renders the position of each of the pieces. The CLEAR state removes any points that are not permanent, which allows for the piece to be moved side to side and appear above each of the columns before the user selects which one they want to drop their piece into.

**inputs**
* clk: assigned to the onboard clock
* rst: mapped to a switch on the board, used to reset the program
* [1:0]direction: assigned to two buttons, 2'b10 represents moving left and 2'b01 represents moving right
* down: assigned to another button, used to select the column

### VGA Modules (vga_adapter.v, vga_address_translator.v, vga_controller.v, vga_pll.v):
These modules were obtained from our classmate Chris Lallo (lalloct@miamioh.edu), and are used to control the VGA output of the FPGA and allows it to post to a connected monitor. They reduce the resolution of the monitors from 640x480 to 320x240 or 160x120 based on designers choice by making each pixel a block of either 2x2 pixels or 4x4 pixels accordingly (referred to as points from here-on)

### Board Module (board.v):
This module is used to get the X and Y positions needed to make up the grid that the pieces are "dropped" into, and uses a finite state machine with four states to do so. It starts in the START state, and waits for a reset switch to be triggered before starting to draw the board in order to prevent posting before the user is ready. It then moves on to the OUTLINE state which, as it's name suggests, creates the outline for the grid. It does this by drawing the outline of the grid by drawing a 70 point by 70 point square starting at the point (35, 15). After finishing the outline, it moves on to the VERT state which renders six vertical lines, spaced apart by 10 points each, dividing the seven columns. Then the horizontal lines are created within the HORI state using similar methods to the VERT state to make the same spacing for the six rows plus the selection row. Once the grid has been completed, the 'done' signal will be set to one indicating the completion.

### Piece Positioning Module (piece_pos.v):
This module implements another finite state machine with 51 states. A START state, seven P_0_x states for each of the columns, seven P_1_x states for each of the columns,  seven P_2_x states for each of the columns,  seven P_3_x states for each of the columns,  seven P_4_x states for each of the columns,  seven P_5_x states for each of the columns, seven P_6_x states for each of the columns, with 'x' being a number between 1 and 7 representing the column, and a WAIT state. This FSM is used to control the position of the pieces. infrastructure for the win conditions has been set up in this module as well.

### Screen Clearing Module (clear.v):
This module is simply used to clear the screen and make it black while the reset switch is low. It does this by setting every pixel in one row to be black, then proceeds to the next row and does the same, making it's way all the way down the screen.

### Seven Segment Display Module (seven_segment.v):
This module, while mostly used for testing purposes, allows us to display numbers to the seven segment displays on the FGPA board. It was used to display the column and row that the user was about to place their piece into.



## Photos and Videos of the Project
https://youtube.com/shorts/x0rUC7Hg9XM
switches and buttons used:
![IMG_0126](https://user-images.githubusercontent.com/120222157/206828821-dc137e40-96da-4089-92fc-01c8b5a87f36.JPG)
Start-up screen (once reset switch has been set to on)
![IMG_0127](https://user-images.githubusercontent.com/120222157/206828823-69d2b928-15c7-4e1a-a4aa-1a671dd8de55.JPG)
All columns filled with pieces (next two images)
![IMG_0128](https://user-images.githubusercontent.com/120222157/206828824-3eba3abc-49d8-4efa-b641-feec87c7dae9.JPG)
![IMG_0129](https://user-images.githubusercontent.com/120222157/206828825-dd7cd78c-0dfd-44ec-8f6e-ce46d3c55adb.JPG)


