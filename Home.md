## Intro
The project is designed to work with Teltonika vehicle tracking devices using _Codec8_ or _Codec8Extended_.

More information about mentioned codecs can be found [here](https://wiki.teltonika-gps.com/view/Codec).

Teltonika devices are designed to be attached to the vehicle, and using _**gprs/gsm**_ over _**tcp **_(or udp) send current vehicle readings to the tcp server. 

Some of the data being sent to the server are it's current speed, fuel level, rpm etc.. Settings are highly configurable and can be designed using the **_[configurator](https://wiki.teltonika-gps.com/view/FMB120_Configuration)_**.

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

