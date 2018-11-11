`Revised : 11 Nov 2018`

Question: how should we model and simulate channels of communication ? 

Namely between : 
* Settlement and Settlement
* Settlement and Individual Vehicles on Mars
* Settlement and Earth

So far, we brainstorm the idea of 

* An IRC style communication channel - exchange information between the previously listed parties.
* Relay stations with message buffers, connected to message lasers, radio antennae, satellite dishes, surface cable, ground cable, fiber optics, or other exotic transmitters. 

A communication channel can be noisy, intermittent, broken, eclipsed, line-of-sight. 

Imagine that settlers will need to build radio relays in dirigibles and radio towers on mountains.

The Earth mission control may put geostationary Comm Sats on orbits around Mars.

How may the settler communicate with someone off-planet ?

There will be message buffering in relays until channel/connection can be re-established if intermittent or interrupted due to dust storm, solar flare, line-of-sight interruption). 

There should be message transfer protocol to acknowledge receipt and to hanlde redundant message routing through different channels, broadcasting, typecasting, encryption, jamming, spoofing, authentication...

Feel free to add more ideas to this page or add to its discussion.

# General thoughts about communications

> "You cannot not communicate" - Paul Watzlawick


- A message itself is no event, but can trigger multiple events
- A message is made of its logistic "envelope" and its contents
- The contents of a message only need to exist once, even if a message is transmitted to multiple users
- A message itself is no historic event, but a message can become one
- Parsing natural language should not be done by simulated settlers (obviously): Need for an intermediate language
- A message can be transmitted using multiple medias
- Messages should expire as soon as possible, unless kept archived, to reduce save file size and memory footprint.


# Implementation proposal

Lowest level messaging should be handled by the reactive programming framework. A messaging system should focus on messages, that interacts with AI. A messaging system should be a separate layer distinct from any communication system that it is based on. Communication systems handle transporting the message, while the messaging system handles the contents of communication. A messaging system could offer tools to understand the contents, but the responsibility of defining and understanding the contents should be in the person.ai namespace.

The messaging system should be simulated as a system of decentral independent units. Those units could vary in capability and functionality, but should all offer a message queue like buffering of a limited or unlimited number of messages. 

It might make sense to allow a "Mark One" messaging system unit for any settler, which represents the short-term memory of a settler and gets their messages from interacting with other more powerful messaging systems (e.g. reading an executive package from Earth)

Any settlement or vehicle should get their own technical messaging system. Ideally, such a messaging system should be a component that can fail, just like the communication systems that it makes use of.


