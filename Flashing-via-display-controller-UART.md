To flash .lsh via UART.
I used a cheap PL2303 USB TTL adapter I had laying around.

Display connector from top to bottom: 1: Red/White, 2: Blue/White, 3: Black/White (GND), 4: Green/White (TX), 5: Yellow/White (RX).

Connect 1 and 2 to each other to power the controller without display.
Connect 3/GND to GND of your adapter. Connect 4/TX to RX of your adapter. Connect 5/RX to TX of your adapter.

lishuiflash.exe didn't detect my USB serial, so I used Lishui LSH_File_Update_Tools from https://www.lsdzs.com/prodownload/

After you press the program button, turn on the power to the controller.

<img width="971" height="635" alt="image" src="https://github.com/user-attachments/assets/f6c821bc-835a-4020-9044-d9452eaed038" />

Good luck!