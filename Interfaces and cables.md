![](./image.webp)
the ports on the top of the image is called as the RJ-45 
RJ->Registered Jack

![](./image-10.webp)

@this connector on the image was called as the RJ-45 connector

@The RJ-45 connector is used on a end of the copper ethernet cable

**What is Ethernet?**
@Ethernet is a collection of network protocols and standards

connections between devices in a network operates as a set speed this speed is measure by a bytes.
**what is bits and bytes?**
Bits-> bits are just 0&1 while the computer interprits and also its a machine code and the computer that ables to understand.
Bytes-> 8 bits is equal to 1 byte

*@the speed on the network is measured by bits per second not bytes per second*
like (kbps.mbps,gbps etc..)
![447](./image-12.webp)

**Ethernet standards**
Defined in the IEEE 802.3 standard in 1983.
IEEE-Institute of Electrical and Electronic Engineers.
								 ==🟣Ethernet Standards (Copper)==
![](./image-13.webp)

								   UTP Cables
@ this utp stands for the unsheilded twisted pair
here

1.Unsheilded means -> there is no metal protection for the cable inside in it .

2.Twisted -> the cable inside they are twisted (because to protect against electromagnetic interference)
![144](./image-14.webp) 

@there are 8 pins in the RJ-45 connector and also there is 8 wires (copper) inside the cables.

@for the data transfer not all the 8 pins or wires are used .

@for 10baseT and 100BaseT use the 4 wires only 

@meanwhile 1000BaseT and the 10GBase T use the all 8 pins for the data transmission. 
         ![544](./image-15.webp) 
         ![](./image-17.webp)

![|635x322](./image-16.webp)

@Full Duplex transmission means both the devices can send and receive the data at the same time.

@There is no problem like Collission 

@for this connection there cable is known as the  straight through cable.

@the switches to pc and switches to router is use the straight through cable because the opposite pins connects together.

@Meanwhile the (switches to switches ) (router to router) (pc to pc ) (firewall to router ) there are same pins for send and receive data , in this case the cross over cable is used.\

@so the connection between two routers is not possible in the copper straight through cables.

![](./image-18.webp)

in the copper crossover cable the pins connected are like

@1,2 ->3,6

and the pins 

@3,6 -> 1,2


![](./image-20.webp)

![](./image-21.webp)


router firewall pc transfer data at 1&2 and receive data at 3&6
switch is the only opposite devices of these .

*the modern networks does't worry about straight through or cros over cable*

because the newer networking devices including the features called (Auto MDIX)

![](./image-22.webp)
@Auto MDI-X allows devices to automatically detect which pins the neighbour is transmitting the data on.

@and adjust themself what  pin to use for transmit and receive the data.

@in modern days we dont need to worry about straight through or cross over cables.
![](./image-23.webp)
![](./image-24.webp)

for the 10Gbase-T and 1000Base-T all 8 wires  are used.

in this 8 pairs each pairs is bidirectional which was help them to transmit and receive the data on the high speed.
![](./image-25.webp)

in these 8 pairs they all are bidirectional.
1->1
2<-2
3->3
4<-4
5->5
6<-6
7->7
8<-8

these are the thing we know about copper ethernet cables.


--------------------------------------------------------------------------------

there is a newer technology than the copper ethernet.

![](./image-26.webp)

Fiber-Optic Connections 

![](./image-27.webp)

in this cisco router there is only 4->RJ-45 port 

Remaining there are more ports on the Cisco Router they are for the fiber optic connections.

in these interfaces on the devices like switches and the routers we can insert this called

![205](./image-28.webp)this was called as the 

SFP-> Small Form Factor Pluggable

In this small form factor pluggable we can connects the cables called as the fiber optic cable.

![474](./image-29.webp)

these cables are called as the fiber optic cable.

![](./image-30.webp)
![](./image-31.webp)

there are two types of the fiber optic cables
1.Single Mode Fiber Optic Cable
2.Multi Mode Fiber Optic Cable.

![](./image-32.webp)
@Core diameter is wider than the single mode fiber which allows multiple angles of light waves to enter the fiber glass core.![318](./image-34.webp)
@allows longer cable than the UTP cables but shorter than the single mode fiber cable
@cheaper than single mode fiber.

![424](./image-35.webp)
@Core diameter is narrower than the multi mode fiber.
@lights enters at single angle.
![433](./image-36.webp)
@allows longer cable length than both the utp and the multi mode fiber.
@more expensive.
![](./image-37.webp)
![](./image-38.webp)

![](./image-39.webp)


![](./image-40.webp)
