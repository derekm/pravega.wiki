**Status: Work In Progress.**
Discussion and comments in [Issue 3246](https://github.com/pravega/pravega/issues/3246).


Table of Contents:
1. [Motivation](#motivation)  
2. [Requirements](#requirements)  
3. [Design](#design)  
4. [API Changes](#API-changes)
5. [Consistency Behavior](#Consistency-behavior)
6. [Server-Side Changes](#server-side-changes)  
7. [Limitations](#limitations)  

***

# Motivation
Enable a way to add Tags to a given Stream. Tags are _**singleton labels**_ that are useful specify identifying attributes of a Pravega Stream that are meaningful and relevant to users. These singleton tags do not directly imply semantics to the core Pravega system. Tags can be used to organize and select a subset of Streams under a given Scope.

This will enable the ability to tag streams with the type of content indicating whether the stream contains video, JSON, or something else for the given Scope.

Example labels:
* `contentType=video` 
* `camera=NorthWing-1`
* `location=pillarB3`
* `sensor_12_3`

# Requirements
The requirements for this feature are listed below.

## a. Syntax and character set
* A valid Tag or singleton label can be up to `256` Unicode characters in length.
* A Stream can be associated with up to `128` Tags.
* ~~A valid Tag or singleton label must begin with an alphanumeric character (`[a-z0-9A-Z]`)~~
* ~~A valid tag contains dashes (`-`), equals(`=`), underscores (`_`), dots (`.`), and alphanumeric between.~~

## b. Security
* Same pattern as followed by other Controller APIs
  - READ permissions for all the get APIs.
  - READ_UPDATE permissions for all the update/create APIs.

## c. All the operations (CRUD) on Stream tags are under a given scope.


# Design
At a high level, the controller will use the workflow of UpdateStream to manage tags and maintain an inverted index. 

The UpdateStream GRPC API call will ensure the controller updates the metadata by modifying the `io.pravega.controller.store.stream.records.StreamConfigurationRecord` on the TableSegment with the new config and change the state of the record to `io.pravega.controller.store.stream.State#UPDATING` . 

Post this an `io.pravega.shared.controller.event.UpdateStreamEvent`is posted on an internal Stream. The EventProcessor on the Controller will process this event and ensure the inverted indexes are updated in a TableSegment. Once this update is done the StreamConfigurationRecord on the TableSegment is updated to a state `io.pravega.controller.store.stream.State#ACTIVE`. The UpdateStream API will complete the future only when the above steps are completed by the controller. The EventProcessor on the Controller ensures any pending update tasks are taken up by other Controllers in an event of a Controller pod going down.  

In case of multiple updates to the StreamConfiguration only one update is allowed at a time and the other update requests to the Controller are returned as a failure. 

# API Changes

## 1. Controller GPRC APIs
The below GRPC APIs on the controller will be modified or added. The client(both JAVA and RUST client) will use these APIs to implement the Stream Tag-related functionality. The user will be allowed to pass labels along with the StreamConfiguration while creating and updating a Stream. This implies
io.pravega.client.stream.StreamConfiguration` class will now contain a new attribute that represents a Set of Labels.

a. **CREATE STREAM**
The user can pass the labels to be associated with a Pravega Stream along with the Stream Configuration. The GRPC API will follow the below pattern. (No changes from the previous API here.)
```java 
CompletableFuture<Boolean> createStream(final String scope, final String streamName, 
                                                            final StreamConfiguration streamConfig);
```

b. **UPDATE STREAM**
The user will be able to update the labels along with the Stream Configuration using the updateStream API. The GRPC API will follow the below pattern. ( No changes from the previous controller API here.)
```java
CompletableFuture<Boolean> updateStream(final String scope, final String streamName, 
                                                            final StreamConfiguration streamConfig);
```

c. **GET TAGS**
Get tags API is a new GRPC API that will enable users to fetch the current tags for a given Scope and Stream.
```java 
CompletableFuture<Set<String>> getTags(final String scope, final String streamName);
```

d. **LIST STREAMs** with a given tag.
The below GRPC API will be added that will enable users to fetch Streams under a given Scope that matches the provided tag.
```java
/**
 * List Streams under a scope which the matching tag. 
 * A continuation token will be used by the GRPC server to paginate the results.
 */
public AsyncIterator<Stream> listStreamsForTag(String scopeName, String tag)
```

## 2. REST APIs
The below already existing REST APIs on the controller will be updated to handle tags.
- `/scopes/{scopeName}/streams`
- `/scopes/{scopeName}/streams/{streamName}`


# Consistency behavior
- The update tag APIs are strongly consistent given that it is treated similarly to an update stream operation.
- In case of a concurrent read and update operation the read APIs will show the current state of the tags and once the future for the update operation completes the newer state will be returned.

# Server-Side Changes
## Segment Store
- No changes expected here. The controller will interact with the TableSegments to store the Tag metadata and the reverse index.

## Controller
- The UpdateStream workflow will be modified to update the tags information and ensure an inverted index for the tags is populated.

# Limitations
- Tagging Scopes is out of scope for this PDP. There has been a discussion on adding metadata fields to Scope which would help describe/group the scopes better. This should be addressed in a seperate PDP.
