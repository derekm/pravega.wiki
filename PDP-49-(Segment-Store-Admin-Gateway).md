Table of Contents:
- [Motivation](https://github.com/pravega/pravega/wiki/PDP-49:-Segment-Store-Admin-Gateway#motivation)
- [Requirements](https://github.com/pravega/pravega/wiki/PDP-49:-Segment-Store-Admin-Gateway#requirements)
- [Design](https://github.com/pravega/pravega/wiki/PDP-49:-Segment-Store-Admin-Gateway#design)
- [Assumptions](https://github.com/pravega/pravega/wiki/PDP-49:-Segment-Store-Admin-Gateway#assumptions)
- [Limitations](https://github.com/pravega/pravega/wiki/PDP-49:-Segment-Store-Admin-Gateway#limitations)
- [Discarded Approaches](https://github.com/pravega/pravega/wiki/PDP-49:-Segment-Store-Admin-Gateway#discarded-approaches)
- [References](https://github.com/pravega/pravega/wiki/PDP-49:-Segment-Store-Admin-Gateway#references)

# Motivation
As the use of Pravega becomes more widespread, the system is tested in more heterogenous scenarios and workloads. As a natural consequence, we have found bugs in the system that that have been proven to be hard to recover, as they could have impacted the internal metadata of Pravega. One of the main roadblocks we have found to recover from these failure is the lack of a low-level interface that enabled developers to understand and repair the current state of the system's metadata. 

To solve this problem, we propose the Segment Store Admin Gateway. In a nutshell, the Segment Store Admin Gateway it is a new service in Segment Store instances that allows developers/administrators performing low-level requests on any Segment (including internal Segments) via the Pravega Admin CLI. Note that this is not a static set of repair/debug utilities; instead, the Segment Store Admin Gateway is an extensible end-to-end communication channel that can easily incorporate new debug/repair commands.

This document described the main design decisions and considerations if the Segment Store Admin Gateway.

# Requirements
1. The Segment Store Admin Gateway should enable us to inspect and repair internal Segments (including Container metadata and storage Segments). This is critical to repair the system in situations in which the metadata of Containers has been impacted.
2. New repair/debug commands should be easy to add, even on demand, as we find problems when Pravega is deployed in the wild.
3. The performance of the system should not be impacted.
4. The Segment Store Admin Gateway can execute destructive operations on data if the developer sends a request to do so. This means that we need to keep this mechanism disabled by default and enable it on demand when needed. Also, we should not expose the Segment Store Admin Gateway externally (e.g., via Pravega Operator published ports).
5. If Pravega is deployed with security enabled, the Segment Store Admin Gateway should also require the proper credentials prior executing admin requests.

# Design
There are two main components to enable the Segment Store Admin Gateway: the _Segment Store Admin service_ and the _Admin CLI client_. The communication between these two components is done via _Admin Commands_ (i.e., extending Wire Commands).

* **Segment Store Admin service**: Server-side endpoint to accept Admin Commands issued by users via Admin CLI.
  * _Configuration_: We allow the Segment Store Admin Gateway to be enabled and disabled via a configuration setting (`pravegaservice.admin.gateway.enable`). Due to security reasons, we disable it by default and it should be enabled on purpose if it is required (for Pravega Standalone, it is enabled by default). Also, the Segment Store Admin Gateway will be listening on a dedicated port on a Segment Store that is configured via `pravegaservice.admin.gateway.port`.
  * _Endopoint_: As suggested in [Issue 5915](https://github.com/pravega/pravega/issues/5915), we have created a separate `ConnectionListener` for the Segment Store Admin Gateway. However, as this `ConnectionListener` shares a lot of similarities with the existing `PravegaConnectionListener`, we have decided to create an `AbstractConnectionListener` with all the common functionality. This class has two methods that subclasses can implement for adopting a specific behavior: i) `createEncodingStack()`, which allows subclasses to define the set of message encoders and decoders, and ii) `createRequestProcessor()`, which enables subclasses to instantiate the appropriate `RequestProcessor` to handle the messages. Apart from minimizing code duplication, this structure also allows the addition of other gateways in the future with minimal effort.

* **Admin CLI client**: To generate requests against the Pravega Admin Gateway, we have implemented each admin operation supported in the server as a separate command in the Pravega Admin CLI (`segmentstore` commands).
From the client perspective, there are few aspects that should be taken into account: security settings of requests, generation of commands, connections. etc. We have observed that most of this is already implemented in the case of the Controller sending Wire Commands to the Segment Store via `SegmentHelper`. For this reason, we decided to also use `SegmentHelper` in the Pravega Admin CLI to implement the initial set of operations requested in [Issue 5915](https://github.com/pravega/pravega/issues/5915).

* **Admin Commands**: The Admin Commands is a super-set of existing Wire Commands.
  * _Wire Commands Extension_: Given that we have decided to re-use the existing Wire Protocol stack to implement the Segment Store Admin Gateway, any new Admin-specific command will be added to the existing list of `WireCommands`. In `WireCommands`, the negative ids are mostly idle, whereas all the commands use positive command ids. In the case of adding a new admin-specific command, we suggest using the negative ids available from -126 up to -3, as they are free and we can draw a distinction between regular and admin commands based on ids. Note that adding admin commands would not impact the compatibility of existing Pravega clients and servers.

* **Security**: Security is an important concern for this feature, given that actions executed against the Segment Store Admin Gateway may be destructive, especially if executed by non-expert users. These are the initial set of security considerations we have taken so far:
  * _Disable Pravega Admin Gateway by default_: By default, the admin port and connection listener will not be active. This removes the possibility of executing any kind of admin command against the server. Only a user with permissions to update the Segment Store configuration and restart it will be able to enable this feature.
  * _Do not expose the admin port externally_: This feature will not include any change in the Pravega Operator related to exposing public ports. That is, the Pravega Admin Gateway will be only accessed from inside the cluster itself. This means that a user should have permissions to get into the cluster to run admin commands.
  * _Keep security scheme as for other commands_: Both the `AdminConnectionListener` and the Segment Store Admin CLI keep the same authentication and authorization scheme as the rest of Pravega components. That is, if security is enabled in Pravega, only a user with the right credentials set in the Pravega Admin CLI will be able to execute commands against the server.

## Steps to extend Segment Store Admin Gateway with new commands
In its first version, the Segment Store Admin Gateway will support existing `WireCommands`. However, it is possible that we need to extend this communication channel with amdin-specific commands. These are the steps needed to add a new Admin Command:
1. Add the new Admin Command in the `WireCommands` class. Again, we suggest using the negative ids available from -126 up to -3, as they are free and we can draw a distinction between regular and admin commands based on ids.
2. Create a new method in the `AdminRequestProcessor` for the new admin command, as well as its implementation in `AdminRequestProcessorImpl`. 
3. We need to implement the client-side code to issue the new admin-specific command and handle the reply. It may be necessary either to extend `SegmentHelper` or to create a new class (perhaps extending `SegmentHelper`) to implement that new operation to be used by Admin CLI.
4. Finally, we need to create a new command in the Pravega Admin CLI to issue the new `WireCommand` request to the Segment Store service endpoint.

# Assumptions
1. Users accessing the Segment Store Admin Gateway are supposed to be expert and non-adversarial, as they actions may be destructive.
2. Adding Admin Commands would not impact the compatibility of existing Pravega clients and servers.

# Limitations
1. Enabling and disabling the Segment Store Admin Gateway may requires to restart the Segment Store instance.

# Discarded Approaches

- According to [Issue 5915](https://github.com/pravega/pravega/issues/5915), modifying segments directly in LTS is a no-go. The Segment store has evolved to either ignore or throw a `DataCorruptionException` if data in LTS changes behind its back. Going through the regular API will ensure that all caches are properly updated and that consistency is maintained.

- We could have considered using a REST API for the Admin Gateway instead of using Wire Protocol. However, that would have required us to implement all the commands from scratch via a REST API, as well as created yet another server within the Segment Store.

# References

- Original issue and discussion: [Issue 5915](https://github.com/pravega/pravega/issues/5915).
