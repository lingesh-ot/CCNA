A computer network is a digital telecommunications network which allows nodes to share the resources. In computing devices exchange data with each other using connections (data links) between nodes .These data links are established over cable media such as wires or optic cables.
or wireless media such as wifi.

what is nodes?
![](../image-1.webp)
 
these are the network nodes which allows them to share the resources.
 Building a network

        these two pc here are the sample networks which they share the resources with  each other.
	eg:
	the pc1 shares the resources (image.png)  to the pc2.
	here the pc1 is act as a server and the pc2 act as a clients
 

 🟣** Servers and Clients**==



![](../image-3.webp)

**A Client**
A client is a device that access a service made available by a server.

**A server**
A server is a device that provides functions or services for the client .

**Servers and Clients**
![](../image-2.webp)
Here the computer travels via the internet to access the youtube video via various nodes on the internet .
here the server is which provide the service.
*The same device can be a client in some situations and a server in other situations

--------------------------------------------------------------------------



                           ==🟣**SWITCHES**==
the pc that we saw before cannot connect to the internet directly it actually connect to the various devices it initially connect to the device called as switch,
Switches have lot of interfaces or ports to connect many end hosts (usually 24)
*switches are used to forward traffic to within a lan(a local area network) *
![](../image-4.webp)
In switch not only pc connected there are alsot the many devices like printers laptops ect...
 *Do not provide connectivity between lans or over the network*

                           ==🟣**ROUTER**== 
*if the traffic wants to travel between the lan or over the internet the device called router is used.
Routers has less network interfaces compared to switches. 
![](../image-6.webp)
if the pc1 wants the file from the server1 on the tokyo branch 
1.first it sends the requests to the sw1
2.switch1 sends the request to the R1
3.The Router1 sents the request over the internet to reach the Router2 on the tokyo branch.
4.then the r2 sents the request to the Sw2 the SRV1.

![](../image-7.webp)
                     ==🟣**Firewall**==
	![](../image-8.webp)
	"the data that travel on the internet will also expose to the hacker
those hackers penetrate inside the local area network and the network exposed to be hacked.
*to avoid this there is a special device called as the firewall*
there are two types of firewalls namely
1.the software firewall(which was installed on the laptop ,pc)
2.the hardware firewall (a seperate device which is used to monitor the traffic that come across the network)
![](../image-9.webp)
*the firewall should be placed inside or outside the network*

there is also modern firewall which also called  a next generation firewall -> which has things likes ips, ids
IPS->intrusion prevention system.
IDS->intrusion detection system.

@firewalls monitors and control network traffic based on the configured rules
@can be placed inside the network or outside the network (before it reaches the router or 'after reaches the router)
@firewalls are known as next genereation firewalls when they include more modern and advanced filtering capabilities.


1.Network Firewalls
are hardware devices that filter traffic between networks

2.Host Based Firewall
are software applications that filter traffic entering and exiting a host machine like pc,laptop etc...


