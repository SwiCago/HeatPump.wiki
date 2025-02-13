Supported models

Here are a list that are 100% known to work. Other most likely work as well. If you have tested and can confirm it working please list in [issue #13](https://github.com/SwiCago/HeatPump/issues/13)

The following webpage may help find your exact unit type
http://meus1.mylinkdrive.com/index.html

North America - MSZ-GL (Wall Unit) <br/>
North America - MSZ-FH (Wall unit) <br/>
North America - SEZ-KD (Horizontal Ducted unit) <br/>
North America - MXZ-8C48NAHZ) (8 zone outdoor unit) <br/>

Europe (UK,Italy) -  MSZ-SF*VE* (Wall unit) <br/>
Europe (Spain) - PEAD - RP100 - JA(L) (Horizontal Ducted Unit) <br/>

Australia - MSZ-GE80VA2 (Wall unit) <br/>
Australia - MUZ-GE80VA2 (Outdoor unit) <br/>
Australia - MSZ-GE35VAD <br/>

It is also believed that units that support connection of a KumoCloud or MelCloud wifi device via cn105 or cn100(with adapter) work.
[MelCloud List](http://innovations.mitsubishi-les.com/en/controls/wifi-adapter)
[KumoCloud List](http://www.mitsubishicomfort.com/kumocloud/compatibility)

**Note:** If your unit has cn105 port, it is most likely supported. If your unit has cn100 port, it may work as well. From the following supplement [PAC-IT51AD-E](http://meus1.mylinkdrive.com/files/PAC-IT51AD-E_Submittal.pdf) I see that
The the following pins map between cn105 and cn100. This is an adapter used for [MHK-1](https://nonul.mylinkdrive.com/item/MHK1.html)


**Verify Voltages!!!** <br/>

CN105 | CN100 | Notes | 
--- | --- | --- | 
1 | NA | 12V, can be sourced from pin 3 of cn51 or pin 1 of cn52 (not needed for ESP) |
2 | 8 | GND |
3 | 1 | 5V |
4 | 5 | TX |
5 | 4 | RX |