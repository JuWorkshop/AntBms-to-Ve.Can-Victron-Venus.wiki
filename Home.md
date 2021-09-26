Welcome to the AntBms-to-Ve.Can-Victron-Venus wiki!

Read Ant Bms, decoding / encoding and transfer to Venus Gx, Cerbo, bbb ect to Ve.Can input. (according RecBms, BYD, LG, CAN protocol)

Add Library : FlexCAN_T4

Part list:                                                                                                                         
-teensy3.2(serial2 port: pin 9 and 10 connect to AntDisplayPort (rx/tx).                                                           
-120 Ohm 1/2w CAN bus terminator                                                                                                   
-SN65HDV230/SN65HDV233 (teensy3.2 pin 3 and 4 (rx/tx can port))                                                                                                    


![](https://raw.githubusercontent.com/JuWorkshop/AntBms-to-Ve.Can-Victron-Venus/main/images/0_Teensy3%2C2_vecan_sch_rect.png)





Config CAN port 500kbit/s:
![](https://raw.githubusercontent.com/JuWorkshop/AntBms-to-Ve.Can-Victron-Venus/main/images/1_Venus_CAN_conf.png)

Control traffic (packets input):
![](https://raw.githubusercontent.com/JuWorkshop/AntBms-to-Ve.Can-Victron-Venus/main/images/2_CAN_diag.png)

New menu bms device auto create:
![](https://raw.githubusercontent.com/JuWorkshop/AntBms-to-Ve.Can-Victron-Venus/main/images/3_Menu.png)

Details menu:
![](https://raw.githubusercontent.com/JuWorkshop/AntBms-to-Ve.Can-Victron-Venus/main/images/4_Menu_details.png)

Alarms page:
![](https://raw.githubusercontent.com/JuWorkshop/AntBms-to-Ve.Can-Victron-Venus/main/images/5_Menu_alarm.png)

Device info:
![](https://raw.githubusercontent.com/JuWorkshop/AntBms-to-Ve.Can-Victron-Venus/main/images/6_Menu_device.png)

Parameter send from Teensy code:
![](https://raw.githubusercontent.com/JuWorkshop/AntBms-to-Ve.Can-Victron-Venus/main/images/7_Menu_parameters.png)

Vrm:
![](https://raw.githubusercontent.com/JuWorkshop/AntBms-to-Ve.Can-Victron-Venus/main/images/vrm.png)

SNHVD233:
![](https://raw.githubusercontent.com/JuWorkshop/AntBms-to-Ve.Can-Victron-Venus/main/images/SN65HVD233.jpg)