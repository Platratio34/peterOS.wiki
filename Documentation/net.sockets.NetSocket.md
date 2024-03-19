**v1.8**

# Class: `NetSocket`

Networking Socket handler

## Constructor: `_G.net.sockets.NetSocket(remote, port?)`
Instantiate a new network socket

### Parameters
- `remote: string|NetAddress` - Address of the other end of the socket
- `port?: number` - *(Optional)* Port for the socket (Defaults to [`net.standardPorts.network`](net#standardports))

## Fields
| Variable | Description |
|----------|-------------|
| `id: number` | **READ ONLY** Socket ID |
| `name: string` | Socket name |
| `connected: boolean` | If the socket is connected to the remote |
| `remote: string\|NetAddress` | Socket end address (IP or hostname) |
| `port: number` | Networking port for socket |
| `onPacketCallback: nil\|fun(packet: NetSocket.Packet)` | On packet callback function |
| `_open: boolean` | **PROTECTED** If the socket is open (ready to accept incoming and outgoing data) |
| `__remoteAddr: NetAddress` | **PRIVATE** IP address of socket end |
| `__nextPacketId: number` | **PRIVATE** ID of next outgoing data packet |
| `__lastPacket: nil\|NetSocket.Packet` | **PRIVATE** Last sent data packet |
| `__packetQueueOut: pos.Queue` | **PRIVATE** Queue of pending outgoing data packets |
| `__dataQueueIn: pos.Queue` | **PRIVATE** Incoming packet buffer |
| `__waiting: boolean` | **PRIVATE** If the socket is waiting on a confirmation of the last data packet |
| `__handlerID: number` | **PRIVATE** Event handler ID |
| `__lastRemoteID: number` | **PRIVATE** Last data packet ID from remote |
| `__timer: number` | **PRIVATE** Timer ID for confirmation timeout |
| `__tries: number` | **PRIVATE** Number of attempts to send last data packet |
| `__remoteSocketId: nil\|number` | **PRIVATE** *Net Level* NAT ID for socket at remote |
| `TYPE: string` | **STATIC** Message type for socket: `socket` |
| `MAX_TRIES: number` | **STATIC** Maximum retries to send a packet: `3` |
| `ON_PACKET_EVENT: string` | **STATIC** OS event type for on packet: `socket_on_packet` |

## Instance Functions
| Signature | Return | Description |
|-----------|--------|-------------|
| [`__init__(remote, port?)`](#__init__) | `NetSocket` | **PACKAGE** *Internal* Initialize the socket |
| [`send(data)`](#send) | `nil` | Send a data packet through the socket |
| [`open()`](#open) | `nil` | Open the socket. Must be called before trying to send data. |
| [`close()`](#close) | `nil` | Closes the socket and sends close message. |
| [`hasData()`](#hasDat) | `boolean` | Check if the socket has any data waiting to be pulled from it |
| [`poll(time?)`](#poll) | `any?` | Get the next packet's data if present |
| [`isOpen()`](#isOpen) | `boolean` | Returns if the socket has been opened |
| [`_sendDataPacket(packet)`](#_sendDataPacket) | `nil` | **PROTECTED** Send a data packet to he remote |
| [`_sendPacket(packet)`](#_sendPacket) | `nil` | **PROTECTED** Send a generic packet top the remote |
| [`_onPacket(packet)`](#_onPacket) | `nil` | **PROTECTED** Process an incoming packet |

## Classes

[`NetSocket.Packet`](#NetSocketPacket)

[`NetSocket.Message`](#NetSocketMessage)

# Detail

## Functions

### `__init__`
```lua
NetSocket:__init__(remote: string|NetAddress, port?: number): nil
```
**PACKAGE**

Initialize the socket

#### Parameters
- `remote: string|NetAddress` - Address of the other end of the socket
- `port?: number` - Port for the socket (Defaults to [`net.standardPorts.network`](net#standardports))

---

### `send`
```lua
NetSocket:send(data: any): nil
```
Send a data packet through the socket

#### Parameters
- `data: any` - Data to send

---

### `open`
```lua
NetSocket:open(): nil
```
Open the socket. Must be called before trying to send data.

Will reset packet IDs and queues.

---

### `close`
```lua
NetSocket:close(): nil
```
Closes the socket and sends close message. Data can not be sent after closing unless queue has been re-opened.

---

### `hasData`
```lua
NetSocket:hasData(): boolean
```
Check if the socket has any data waiting to be pulled from it

#### Returns
- `has: boolean`

---

### `poll`
```lua
NetSocket:poll(time?: number): boolean
```
Get the next packet's data if present, else returns `nil`

#### Parameters
- `time?: number` - *Optional* Wait time for next packet, omit to not wait

#### Returns
- `data: any?` Next packet from socket or `nil` if no more packets left

---

---

### `isOpen`
```lua
NetSocket:isOpen(): boolean
```
Returns if the socket has been opened

#### Returns
- `open: boolean`

---

### `_sendDataPacket`
```lua
NetSocket:_sendDataPacket(packet: NetSocket.Packet): nil
```
**PROTECTED**

Send a data packet to the remote, resetting last packet and timer

#### Parameters
- `packet: NetSocket.Packet` - Data packet to send

---

### `_sendPacket`
```lua
NetSocket:_sendPacket(packet: NetSocket.Packet): nil
```
**PROTECTED**

Send a generic packet to the remote

#### Parameters
- `packet: NetSocket.Packet` - Packet to send

---

### `_onPacket`
```lua
NetSocket:_onPacket(packet: NetSocket.Packet): nil
```
**PROTECTED**

Processes an incoming packet

#### Parameters
- `packet: NetSocket.Packet` - Packet to process

---

## Classes

### `NetSocket.Packet`

## Fields
| Variable | Description |
|----------|-------------|
| `id: number` | Packet id, `-1` for control messages |
| `data: any` | Packet data, action for control message |

### `NetSocket.Message`

Extends [`NetMessage`](net#NetMessage)

## Fields
| Variable | Description |
|----------|-------------|
| `header: NetSocket.Message.Header` | **Type Override** Header table |
| `body: NetSocket.Packet` | **Type Override** Socket packet |

### `NetSocket.Message.Header`

Extends [`NetMessage.Header`](net#NetMessageHeader)

## Fields
| Variable | Description |
|----------|-------------|
| `originSocketId?: number` | Origin NAT socket ID |
| `destSocketId?: number` | Destination NAT socket ID |