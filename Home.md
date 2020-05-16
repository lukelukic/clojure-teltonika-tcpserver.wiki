## Intro
The project is designed to work with Teltonika vehicle tracking devices using _Codec8_ or _Codec8Extended_.

More information about mentioned codecs can be found [here](https://wiki.teltonika-gps.com/view/Codec).

Teltonika devices are designed to be attached to the vehicle, and using _**gprs/gsm**_ over _**tcp **_(or udp) send current vehicle readings to the tcp server. 

Some of the data being sent to the server are it's current speed, fuel level, rpm etc.. Settings are highly configurable and can be designed using the **_[configurator](https://wiki.teltonika-gps.com/view/FMB120_Configuration)_**.

## Usage

If your are using **Leiningen** just hit _lein run_ and you're up and running on port 5002.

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

