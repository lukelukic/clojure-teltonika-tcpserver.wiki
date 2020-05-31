## Intro
The project is designed to work with Teltonika vehicle tracking devices using _Codec8_ or _Codec8Extended_.

Teltonika tracking devices are GPS based boxes attached to any kind of vehicle (car, truck, tractor) programmed to read realtime vehicle stats and deliver them to a server using either UDP or TCP protocol.

There are additional devices that can be attached to the device (eg. CAN adapter) which broadens the available vehicle readings by further integratin with the vehicle's inner computer.

Some of the data being sent to the server are it's current speed, fuel level, rpm etc.. Settings are highly configurable and can be designed using the **_[configurator](https://wiki.teltonika-gps.com/view/FMB120_Configuration)_**.

Each device sends their data as a byte stream encoded by a proprietary codec. This repository focuses on TCP server Codec8/Codec8Extended implementation. 

More information about mentioned codecs can be found [here](https://wiki.teltonika-gps.com/view/Codec).

## Communication between **Modem** and **Server**

Communication is always _modem initiated_ -. 

There are two important concepts regarding modem communication with server - **_data acquisition period_** and **_data send period_**.

Data acquisition period refers to the number of seconds modem is expected to read vehicle parameters and store them in local memory. Data send period is a number of seconds to exceed before previous readings are to be delivered to the server. 

Bearing that in mind, when modem initiates communication to the server - it always sends an array of vehicle readings. One vehicle reading is going to be refered as a **_data packet_** - in every sending session, modem is trying to deliver an array of **_data packets_**.

### Data Packets
Each data packet represents a vehicle reading captured in a moment defined by acquisition period or en event and consists of:

* IMEI - each modem has unique imei by which the exact vehicle can be infered
* Timestamp
* Latitude
* Longitude
* Altitude
* Angle
* Satelites
* Speed captured by gps
* AvlData

_**AvlData**_ is the only segment recieved by packet that varies in both data length and veriety. Modems with added CAN adapter are going to transmit much more data in an AvlData segment than those without CAN adapter.

### Communication
When trying to connect, the modem sends first byte stream consisting of:
1. Imei length (bytes long)
2. IMEI number

_Example_:
000F333536333037303432343431303133

* First two bytes are devoted to imei length - 000F meaning imei is 15 bytes in length
* The rest of the bytes are the actual IMEI number in a hex format, when parsed: _356307042441013 _

Then, after parsing the IMEI, server is left do decide if the connection should be accepted or refused by responding with either 0 or 1 in a single byte.

Accept - 0x01

Decline - 0x00

After the server's package acceptance, modem sends the rest of the data as an another lot longer byte stream.

## Usage

If your are using **Leiningen** just hit _lein run_ and you're up and running on port 5002.

Using Teltonika's configurator set the modem to send data to the server's port or use a tool to simulate the tcp packet itself. 

### Example of packet parsing:
Input (exactly how modem sends it):  
`000f333536333037303432343431303133000000000000003608010000016b40d8ea30010000000000000000000000000000000105021503010101425e0f01f10000601a014e0000000000000000010000c7cf`

Clojure output parsed to JSON: 

`{"imei":"356307042441013","preamble":0,"data-field-length":54,"codec-id":8,"number-of-data-1":1,"avl-data":[{"timestamp":1560161086000,"priority":1,"gps-element":{"longitude":0.0,"latitude":0.0,"altitude":0,"angle":0,"satelites":0,"speed":0},"io-element":{"eventIoId":1,"N":5,"N1":[{"id":21,"name":"GSM Signal","value":3},{"id":1,"name":"Digital Input 1","value":1}],"N2":[{"id":66,"name":"External Voltage","value":2.4079E7}],"N4":[{"id":241,"name":"GSM Operator","value":24602}],"N8":[{"id":78,"name":"iButton","value":0}]}}],"number-of-data-2":1,"crc-16":51151}`

To replicate this kind of behavior use any tcp client (for development, i've used _Packed Sender_) and send beforementioned input. In your editor's console, there should be a json data representation.

## Tests

Since the data is recieved from a modem via the network stream, and that it implmenets the **stream** interface, there is a stream **_test double_** - an _in memory_ stream formated exactly like the stream modem is sending.

Test is found inside test/core_test.clj

To run it, hit `lein test`

## Dependencies
Currently the only dependencies are clojure itself and `org.clojure/data.json`

## Future plans

* Attach rabbitmq as a message broker
* Add configuration file to specify both port and rabbitmq config
* Add all IO elements to the parsing process

