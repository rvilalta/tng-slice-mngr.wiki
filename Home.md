# Welcome to the **tng-slice-mngr wiki**!

Here we document the Network Slice Manager module belonging to SONATA (by 5GTango), both in terms of its internal design and usage.

The Slice Manager has two objects to deal with. On one hand, there is the Network Slice Template and on the other hand, the network Slice Instantiation. The first component defines a set of services that might be deployed into a part of the network later on by using an instantiation of that template through a Network Slice Instantiation object.

## **Architecture and Internal Processes **
### **Architecture**

![Slice manager Architecture](https://github.com/sonata-nfv/tng-slice-mngr/blob/master/doc/images/architecture.JPG)

### ** Internal Process (I): Create Network Slice Template **

![NetSlice Template Creation](https://github.com/sonata-nfv/tng-slice-mngr/blob/master/doc/images/NST_creation.JPG)

### ** Internal Process (II): Create Network Slice Instantiation **

![NetSlice Instantiation Creation](https://github.com/sonata-nfv/tng-slice-mngr/blob/master/doc/images/NSI_creation.JPG)

## **APIs information**
To understand better how this component work, check the different API options for each one of the two objects:
* [NetSlice Template API](https://github.com/rvilalta/tng-slice-mngr/wiki/NetSlice-Template-API-description)
* [NetSlice Instance API](https://github.com/rvilalta/tng-slice-mngr/wiki/NetSlice-Instance-API-description)

## **Component Usage Modes**

This component allows you to work with an emulator of the SP (no SP is necessary), please reffer this [page](https://github.com/rvilalta/tng-slice-mngr/wiki/About-the-work-modes...) for further information.

##**How to start "playing" with the Network Slice manager ??**
1. Create a template
2. Launch an instantiation of the previous template
3. Use any of the other options available in the APIs (presented in "APIs information" section).