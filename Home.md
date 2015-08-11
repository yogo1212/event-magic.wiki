# Stuff that that's not always clear to me
... and might help you with your own implementation - or not :-)

I keep forgetting this kind of stuff and have to think hard to be able to explain it to others.. Hopefully, i can remember better after I have written it down *sigh*

## MQTT
- Why do we need to round trips for QoS 2 again?
The recipient could theoretically publish the message on initial reception and remember not to publish it again. But then he also needs to know when he can delete it, right?
- Does the recipient of a message re-send PUBACK, PUBCOMP, or PUBREC?
First of all:
The specification for V3.1 of MQTT states "[with] messages that expect a response (QoS >0 PUBLISH, PUBREL, SUBSCRIBE, UNSUBSCRIBE)[..] the sender may retry delivery" (4.2).
I'd say that implicitly means that no retries must be made for all the others.
CONNECT is not missing from that list: You need to close the transport when there is not CONNACK.

In my opinion, the reason why the last question pops up from time to time is that the incosistency of the protocol :-(
What does the QoS-field signalise? It's neither of:

1. The frame will be delivered at most/at least/exactly once
2. The frame is part of transmission that is belwill be delivered at most/at least/ exactly once

My guess is that ACK, REC and COMP are logically more like QoS 0 messages since they are not meant to be acknowledged.
A QoS 2 Publish really is a Qos 1 message that requests a bit more logic on the side.

I have seen the mosquitto client-library (while talking to a mosquitto server) die with an error upon reception of PUBRECs with unknown IDs...
So out in 'the field', PUBRECs are not welcome if there has not been a previous PUBLISH.
And that behaviour is not even specified. To the programmer, it is not clear whether he should just ignore these messages or assume a protocol-error. Even when both sides were implemented by the same guy! (sorry, Roger - i think you're doing a great job :-)
The point is: PUBCOMP, ACK, and REC really aren't QoS 1 messages. The design is not clean. And the spec isn't clear enough on dealing with zombies :-(

## Websockets
Erm - i need a break