# Steps to Perform Testing of TTSKY25a 320 Tiny Tapeout Chirp Modulator

- Open the TTSKY25a datasheet:

  https://tinytapeout.github.io/tinytapeout-sky-25a/datasheet.pdf

  Tiny Tapeout Chirp Modulator is on address #320

- Open the Digilent project (target: **Digital Discovery**) and verify that the software connects to a board.

- Open the waveforms project and verify that it loads correctly.

- Disconnect the Digital Discovery for safety.

- Connect the digital data signals (inputs and outputs) from the TTSKY25a demo board to the Digital Discovery board as follows.

  The Digital Discovery board produces the following DATA output to the TTSKY25a demo board:

   | Signal | Digital Discovery Pin | TTSKY25a Pin | Notes |
  |--------|-----------------------|--------------|-------|
  | UART TX | DIO 0                 | `Input #0` |     9600 baud, parity N, Stop 1      |

  The Digital Discovery board produces the following CONTROL outputs:

  | Signal | Digital Discovery Pin | TTSKY25a Pin | Notes |
  |--------|-----------------------|--------------|-------|
  | Clock | DIO 3 | `clk` | 10 MHz, 50% duty cycle|
  | Reset | DIO 4 | `rst_n` | Asserted Low before starting a data transaction on the UART input |
  | Enable | DIO 11 | `ena` | Constant logic High |

  The Digital Discovery board receives the following INPUTS from the TTSKY25a demo board:

  | TTSKY25a Output | Digital Discovery Pin |Notes |
  |-----------------|----------------------|-------|
  | Output #7 (MSB) | DIO 16 | digital Chirp output MSB (output format is unsigned integer)|
  | Output #6 | DIO 11 |  |
  | Output #5 | DIO 10 |  |
  | Output #4 | DIO 9 | |
  | Output #3 | DIO 8 | |
  | Output #2 | DIO 3 | |
  | Output #1 | DIO 2 |  |
  | Output #0 (LSB) | DIO 1 | digital Chirp output LSB |
  | Bidirectional #7 | DIO 0 |  Chirp done active Low at the end of the chirp sequence|

 TTSKY25a (Project #320) digital data I/O Pins Summary

| Pin # | Input | Output | Bidirectional |
|:-----:|-------|--------|---------------|
| 0 | UART RX | o_data_0 (LSB) | - |
| 1 | - | o_data_1 | - |
| 2 | - | o_data_2 | - |
| 3 | - | o_data_3 | - |
| 4 | - | o_data_4 | - |
| 5 | - | o_data_5 | - |
| 6 | - | o_data_6 | - |
| 7 | - | o_data_7 (MSB) | o_done (Chirp Done) |

- Check that **rst** pulses Low at the beginning of a data transaction (this should already be enabled as a **PATTERN** in Digilent WaveForms software).

- Check that **ena** remains at a constant logic High (this should already be enabled as a **PATTERN** in Digilent WaveForms software).

- Enable the **10 MHz clock** stimulus from the Digital Discovery board to the TTSKY25a (this should already be enabled as a **PATTERN** in Digilent WaveForms software).

- Run the test pattern and the Logic Analyzer in Digilent WaveForms software using the **Run** button.

- Record the result. The Logic Analyzer trigger should already be configured in Digilent WaveForms software using **Digital Discovery DIO 0**.

- Save the workspace file in Digilent WaveForms software (**Ctrl+S**).

![Expected output](./images/expected_output.jpg)

![Control signals](./images/logic_pattern_stimulus.jpg)
