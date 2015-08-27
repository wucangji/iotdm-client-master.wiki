Welcome to the iotdm-client-master wiki!


[Iotdm (Internet of Thing Data Management)](https://wiki.opendaylight.org/view/IoTDM:Main) is data-centric server or middleware that will act as a oneM2M compliant IoT Data Broker (IOTDM) and enable authorized applications to retrieve IoT data uploaded by any device.  

 OneM2M message can be carried by different protocols. The binding documents(TS-0004,TS-0008,TS-0009,TS-0010) show the specific binding between protocls message and OneM2M message. A summary can be found [here](https://wiki.opendaylight.org/images/9/93/API_Calls_Examples.pdf).

This project aims to provide a oneM2M-compliant client that encapsulate all the complexity of protocol-to-oneM2M binding. The API for developer is based on data model (Java classes) generated from OneM2M XSD.