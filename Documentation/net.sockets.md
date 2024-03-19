**v1.8**

```lua
_G.net.sockets
```
# Overview

## Functions

| Signature | Return | Description |
| --- | --- | --- |
| [`socketExists(name)`](#socketExits) | `boolean` | Returns if a socket with name exists |
| [`makeSocket(name, remote, port)`](#makeSocket) | [`NetSocket`](https://github.com/Platratio34/peterOS/wiki/net.sockets.NetSocket) | Make a new named socket. **CLOSES SOCKET IF ONE EXISTS** |
| [`getOrMakeSocket(name, remote, port)`](#getOrMakeSocket) | [`NetSocket`](https://github.com/Platratio34/peterOS/wiki/net.sockets.NetSocket) | Gets named socket, or creates one if not present, returning the socket |
| [`getSocket(name)`](#getSocket) | [`NetSocket?`](https://github.com/Platratio34/peterOS/wiki/net.sockets.NetSocket) | Gets named socket |
| [`closeSocket(name)`](#closeSocket) | `nil` | Closes the named socket and removes it |
| [`listSockets()`](#listSockets) | `string[]` | Get a list of the names of all tracked sockets |
| [`NetSocket(remote, port)`](https://github.com/Platratio34/peterOS/wiki/net.sockets.NetSocket#constructor-_gnetsocketsnetsocketremote-port) | [`NetSocket`](https://github.com/Platratio34/peterOS/wiki/net.sockets.NetSocket) |  |

## Variables

| Variable | Description |
| --- | --- |
| [`NetSocketType: string`] | Message type for net sockets: `socket` |

## Classes

[`NetSocket`](https://github.com/Platratio34/peterOS/wiki/net.sockets.NetSocket)

# Detail

## Functions

### `socketExists`
```lua
net.sockets.socketExists(name: string): boolean
```
Returns if a socket with name exists

#### Parameters
- `name: string` - Socket name

#### Returns
- `exists: boolean`

---

### `makeSocket`
```lua
net.sockets.makeSocket(name: string, remote: string|NetAddress, port: number): NetSocket
```
Make a new named socket. **CLOSES SOCKET IF ONE EXISTS**

#### Parameters
- `name: string` - Socket name
- `remote: string|NetAddress` - Socket remote address (hostname, IP or HW)
- `port: number` - Socket port

#### Returns
- `socket: NetSocket`

---

### `getOrMakeSocket`
```lua
net.sockets.getOrMakeSocket(name: string, remote: string|NetAddress, port: number): NetSocket
```
Gets named socket, or creates one if not present, returning the socket

#### Parameters
- `name: string` - Socket name
- `remote: string|NetAddress` - Socket remote address (hostname, IP or HW)
- `port: number` - Socket port

#### Returns
- `socket: NetSocket`

---

### `getSocket`
```lua
net.sockets.getSocket(name: string): NetSocket?
```
Gets named socket

#### Parameters
- `name: string` - Socket name

#### Returns
- `socket: NetSocket?`

---

### `closeSocket`
```lua
net.sockets.closeSocket(name: string): nil
```
Closes the named socket and removes it

#### Parameters
- `name: string` - Socket name

---

### `listSockets`
```lua
net.sockets.listSockets(): string[]
```
Get a list of the names of all tracked sockets

#### Returns
- `socketNames: string[]`