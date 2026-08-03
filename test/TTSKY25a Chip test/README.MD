#Steps to perform testing ot TTSKY25a 320 Tiny Tapeout Chirp Modulator:

STEP+ Open TTSKY25a datasheet: https://tinytapeout.github.io/tinytapeout-sky-25a/datasheet.pdf
STEP+ Open the digilent project (target: DIGITAL DISCOVERY) and verify that the software connets to a board.
STEP+ Disconnect the Digital Discovery for safety

STEP+ Connect the digital data signals (Inputs and Outputs) from TTSKY25a demo board to Digital Discovery board as follows:
The Digital Discovery board produces these data outputs:
-UART TX (Digital Discovery DIO 0)(connected to TTsky25a UART RX - pin Input #0)

The Digital Discovery board receives as input these data outputs from TTSKY25a:
-Output #7 (MSB) (Digital Discovery DIO 16)(connected to TTsky25a - pin Output #7) 
-Output #6       (Digital Discovery DIO 11)(connected to TTsky25a - pin Output #6)
-Output #5       (Digital Discovery DIO 10)(connected to TTsky25a - pin Output #5)
-Output #4       (Digital Discovery DIO 9)(connected to TTsky25a - pin Output #4)
-Output #3       (Digital Discovery DIO 8)(connected to TTsky25a - pin Output #3)
-Output #2       (Digital Discovery DIO 3)(connected to TTsky25a - pin Output #2)
-Output #1       (Digital Discovery DIO 2)(connected to TTsky25a - pin Output #1)
-Output #0 (LSB) (Digital Discovery DIO 1)(connected to TTsky25a - pin Output #0)

Table of TTSKY25a I/O pins:

| #   		| Input    	| Output    		| Bidirectional 		|
| ------ 	| ----- 	| ------- 			| o_done (Chirp Done)	|
| 0 		| UART RX 	| o_data_0 (LSB) 	| -						|
| 1 		| - 		| o_data_1 		 	| -						|
| 2 		| - 		| o_data_2 		 	| -						|
| 3 		| - 		| o_data_3 		 	| -						|
| 4 		| - 		| o_data_4 		 	| -						|
| 5 		| - 		| o_data_5 		 	| -						|
| 6 		| - 		| o_data_6 		 	| -						|
| 7 		| - 		| o_data_7 (MSB) 	| -						|

STEP+ Connect the control signals from Digital Discovery board to TTSKY25a as follows:
The Digital Discovery board produces these control outputs:
- Clock (Digital Discovery DIO 3) (TTSKY25a pin clk, 10 MHz)
- Reset (Digital Discovery DIO 4)(TTSKY25a pin rst_n, asserted Low before starting a data transaction) 
- Enable(Digital Discovery DIO 11)(TTSKY25a pin ena, logic High)


STEP+ Check that "rst" will pulse low at the beginning on a data transaction (this should be already enabled as "PATTERN" in Digilent Waveforms SW)
STEP+ Check that "ena" will be logic High constant (this should be already enabled as "PATTERN" in Digilent Waveforms SW)
STEP+ Enable the 10 MHz clock stimulus from Digital Discovery board to TTSKY25a (this should be already enabled as "PATTERN" in Digilent Waveforms SW)
 
STEP+ Run the test pattern and logic in Digilent Waveforms SW using the button "RUN".
STEP+ Record the result (the result screenshot TRIGGER should be already set as in Digilent Waveforms SW, using Digital Discovery DIO 0)
STEP+ Save the Workspace file in Digilent Waveforms SW (CTRL+S)
