# Use cases Trip execution
[[Use cases]] > Use cases Trip execution

## T1
[back to top](#Use-cases-T)
### Description
As an MP I want to request the TO to open an asset, like a bike, so the end user can start using it. Instructions can be shown in advance. (See T16)

**Implementation**  
| Type | object | remarks |
|---|---|---|
|Endpoint| POST /legs/{id}/events | Operation: SET_IN_USE|
|[[Process Identifier]]| `tripExecution.LOCK_UNLOCK_REMOTELY` | to indicate that it must be opened remotely by the TO |

**Applies to**  
Bike, scooters, shared-cars, PT gates

## T2 
[back to top](#Use-cases-T)  
### Description
As an MP I would like to open a bike with Bluetooth lock in order to let the traveler us it. Bluetooth operations are nowadays done using SDK or external app solutions.

**Implementation**  
| Type | object | remarks |
|---|---|---|
|Endpoint| POST /legs/{id}/events | Operation: SET_IN_USE|
|[[Process Identifier]]| `tripExecution.LOCK_UNLOCK_APP` | to indicate that it must be opened by an app |
|[[Process Identifier]]| `tripExecution.LOCK_UNLOCK_BLUETOOTH` | in case the Bluetooth operations are known by the MP |
|[[Process Identifier]]| `tripExecution.LOCK_UNLOCK_OWN_SDK` | requires that the MP app has the SDK incorporated |
|[[Process Identifier]]| `tripExecution.LOCK_UNLOCK_DEEPLINK` | requires that the end user installs (automatically) the app of the TO to unlock/lock the asset |

**Applies to**


T3 | MP | close an asset without ending the leg | let the user pause
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**
T4 | MP | close an asset with ending the leg | let the user end the leg
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**
T5 | MP | directly open an asset directly after booking | reduce actions
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**
T6 | TO | indicate the taxi is heading towards the pick up location | inform the user to prepare
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**
T7 | MP | inform the TO the traveler is delayed | take the delay into account
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**
T8 | MP | inform the TO the traveler wants to use the asset a bit longer | take this into account (planning?)
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**
T9 | TO | inform the MP that a specific asset has been assigned to the trip | give the MP the ability to control it
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**
T10 | TO | inform the MP the progress of the trip | to show it on the end users map
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**
T11 | TO | ask confirmation of the MP to switch to another asset | alter the leg (financial consequences)
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**
T12 | TO | add ancillaries to a leg (like a helmet) | to add them to the bill
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**
T13 | TO | remove ancillaries to a leg | make it possible to change ancillaries (exchanging helmets)
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**
T14 | MP | indicate that the leg is near to ending | execute end-of-ride actions, like opening a fence
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**
T15 | MP | fetch a digital ticket at inspection time
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**
T15 | MP | fetch a digital ticket at inspection time
**Implementation**
| Type | object | remarks |
|---|---|---|
**Applies to**

