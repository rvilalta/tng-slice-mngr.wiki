### Architecture
The proposed Network Slice Manager internal architecture is shown in the following figure. The Network Slice Manager is a Service Platform (SP) functional block that interacts with OSS (Operations Support Systems) and is responsible to access the SP MANO APIs for NS control.

![Slice manager Architecture](https://github.com/sonata-nfv/tng-slice-mngr/blob/master/doc/images/architecture.JPG)

The Network Slice Manager is a consumer of the REST APIs exposed by the MANO framework (reference point Os-Ma-nfvo [1](https://github.com/rvilalta/tng-slice-mngr/wiki/Architecture-and-Internal-Processes#references)) and the Infrastructure Abstraction (IA). Within a Network Slice Manager, one can identify two main functions:

* The first function is responsible for assigning services and applications to network slices and for managing the lifecycle of these slices. We will call it the Slice Lifecycle Manager

* The second function is responsible for mapping network slices to NSs. We will call it the Slice2NS Mapper

### Internal Process (I): Create Network Slice Template

![NetSlice Template Creation](https://github.com/sonata-nfv/tng-slice-mngr/blob/master/doc/images/NST_creation.JPG)

### Internal Process (II): Create Network Slice Instantiation

![NetSlice Instantiation Creation](https://github.com/sonata-nfv/tng-slice-mngr/blob/master/doc/images/NSI_creation.JPG)



#### References
[1] ETSI European Telecommunications Standards Institute. ETSI GS NFV-SOL003. Website,July 2017.