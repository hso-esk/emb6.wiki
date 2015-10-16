# Indroduction
## 6LoWPAN
In the last decade, IPv6 over Low power Wireless Personal Area Networks, also known as 6LoWPAN,
has well evolved as a primary contender for short range wireless communication and holds the promise
of an Internet of Things, which is completely based on the Internet Protocol.
The IEEE 802.15.4 standard specifies a maximum frame size of 127 bytes where the IPv6 specification
requires a minimum Maximum Transmission Unit (MTU) of 1280 byte. With the 6LoWPAN adaptation
layer it is possible to make use of IPv6 in small and constrained wireless networks which follows the
IEEE 802.15.4 standard.
In the meantime, various 6LoWPAN implementations are available, be it open source or commercial.
One of the open source implementations is the C-based emb6 stack which is described in this document.

## Use Cases
The emb6-stack is optimized for the use in constrained devices without an operation system. The stack
operates event driven with a scalable buffer handling for optimization on different platforms.
The typical field of application is in wireless sensor networks, e.g. for home automation or industrial
environments. Some use cases in a smart home environment are shown in Figure 1.1.
![6LoWPAN in smart home applications](https://raw.github.com/hso-esk/_meta/master/6lowpanhomeaut.png)
Figure 1.1: 6LoWPAN in smart home applications