
@internet protocol suit often it is called as the tcp/ip model
@the family of protocol which makes the communication over the internet and the other network possible.
![](image.webp)
@A **protocol**  is a set of rules defining how data should be communicated between devices over a      network 
@the "launguages"  that the computer used to communicate.

@ since the early days of computer networking , there have been several attempts to define the functions needed for computers to communicate with each other.

@in the older days the computer produces my apple mac cannot able to communicate the IBM server

@ there have been several rules for specific organication that makes difficult to send data over the network.
![](image-41.webp)
-------------------------------------------------


@A **standard**  is an agreed upon specification that describes  how the data or technology should work .
@With vendor neutral standards , devices of all types of companies , os can communicate with each other.
![](image-42.webp)


**How Internet Began?**
@Early work on computer networks that would evolve into today's internet began in the 1960s.
@The US department of Defence's ARPA (Advanced Research Project Agency) funded ARPANET, which came online in 1969  to connect mainframes at universities and labs around the country.
@ that time they orginally used a protocol called NCP  (Network Control Program)

@Vint Cerf and Bob Khan  (Working at ARPA) began developing TCP(Transmission Control Program) in 1974.
that later devided in to two protocols that are still used today.
1.TCP (Transmission Control Protocol)
2.IP (Internet protocol)

@these two protocols from the foundation of the protocol suit known as TCP/IP today.

@ARPANET fully switched to TCP/IP on janauary 1,1983.

@TCP/IP became dominant over vendor-proprietary solutions at the time , because it was **published as a set of open protocols that the any vendor could implemenet**
![426](image-43.webp)

---------------------------------
![](image-44.webp)

@ most of the networking standards are not developed by a single vendor ,they are developed by independent standard organisations ,with participates from engineers at many contries and many companies. there are two standards organisations in the world 

![](image-45.webp)
1.IEEE->Institute of electrical and electronics engineers.
*@they also specify how to format messages  to send them to another device over the medium*

IETF->Internet Engineering Task Force![[image-46.webp|226]]
@Open community that defines protocol used on the internet 
-> they are tcp,ip,udp,http,dns etc...
@ they also publishes standards in document called RFCs (Request For Commands)
@the ieee and ietf defines the standards and the vendors like cisco , dlink are implement them.

![](image-47.webp)
* Network do a lot of jobs  to move a data from one computer to another .
* Physical transmission of signals,local delivery on a lan , routing traffic between networks ,end to end conversation , applications etc..
* A model let us group related jobs into the layers.
  * each layer has specific role 
  * Each layer uses the services of the layer below and provides services to the layer above.
* protocols live (mostly) at one layer.
* The model is a description , not a law
* ->Diffrent textbooks /courses use slightly diffrent models (4 layer,5 layer etc..)



![](image-48.webp)
Local Network Layer -> using protocols like ethernet each device sends the message to the next device on the local network layer
	![](image-49.webp)

![](../image-50.webp)
The thing that wants to know about the layer 2. is
**Is Router have mac address?**
@Even Router has the mac address for every interfaces they have.
@Switch operates at this layer.
**Is Switch have mac address?**
Yes—==**managed switches** have MAC addresses==, while **basic unmanaged switches** often don't need one (though some still have a label or internal ID)

![](../image-51.webp)
![](../image-52.webp)

HTTP is the not the port level or the transport level it is the top layer .
![644](../image-54.webp)
                          ==🟣Encapsulation & Decapsulation==


![](../image-55.webp)
![](../image-56.webp)
![](../image-57.webp)
![](../image-58.webp)
![](../image-59.webp)
	x