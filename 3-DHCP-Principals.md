### 1. Options

Options can be used to extend the ability of DHCP. In a defautl DHCP configuraiton the DHCP server sends back the info that a device needs to communcate with other devices on it's same subnet. Options can be used to extend this functialaity and allow for the requesting device to learn other things about it's network, like a default gate way.

### 2. Reservations

DHCP Reservations are used to ensure that a device always has the same IP address. the device can be configured to use DHCP, but on the DHCP server will always offer the same address to that device. 

### 3. Message Types

Option 53 in DHCP defines the message type. This is an integer value that represents the various DHCP message types. The types are: DISCOVER, OFFER, REQUEST, ACK, NAK, DECLINE, RELEASE, INFORM