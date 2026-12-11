Overview:
<br>This is my first PCB project. 
I made a devboard using KiCad to learn the basics of schematics and wiring and other elements of making PCBs. 
 A devboard is meant to connect various hardware elements back to one central spot which allows you to control and program it.
<br>Schematic:
<br><img width="619" height="425" alt="image" src="https://github.com/user-attachments/assets/f21611bf-baa5-4769-bf4e-326ac29d8bea" />
<br>PCB:
<br><img width="230" height="440" alt="image" src="https://github.com/user-attachments/assets/0d9a79df-4299-434c-a083-bde771ff3bbb" />
<br>3D Model:
<br><img width="554" height="450" alt="image" src="https://github.com/user-attachments/assets/a6aae66c-a1b6-420c-970d-865091d9a316" />

<br>Credits: 
<br>Hack Club and  @Kai Pereira for the tutorial on how to make a dev board 

<br>Known Issues: 
<br>No known errors DRC checker, but a few warnings regarding silkscreen clipping and tolerance. 

<br>Bill of Materials:
<br>"C1, C11, C12, C17, C2, C3, C4, C5, C6, C7, C8",0402,11,0.1uF,
<br>"C10, C9",0402,2,1uF,
<br>"C13, C14",0603,2,10uF,
<br>"C15, C16",0402,2,33pF,
<br>J1,USB_C_Receptacle_HRO_TYPE-C-31-M-12,1,USB_C_Receptacle,
<br>"J2, J3",PinHeader_1x20_P2.54mm_Vertical,2,Conn_01x20,
<br>J4,PinHeader_1x03_P2.54mm_Vertical,1,Conn_01x03,
<br>"R1, R2",0402,2,5.1K,
<br>"R3, R4",0402,2,27,
<br>"R5, R6",0402,2,1K,
<br>R7,0402,1,10K,
<br>SW1,SW_Push_SPST_NO_Alps_SKRK,1,SW_Push,
<br>U1,QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm,1,RP2040,
<br>U2,SOT-23,1,MCP1700x-330xxTT,
<br>U4,Winbond_USON-8-1EP_3x2mm_P0.5mm_EP0.2x1.6mm,1,W25Q16JVZPIQ TR,
<br>Y1,Crystal_SMD_3225-4Pin_3.2x2.5mm,1,12 MHz,

