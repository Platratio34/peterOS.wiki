# Class: `RemoteUser`

Extends [`user.LocalUser`](#user.LocalUser)

PeterOS Remote user object. No public constructor.

> [!WARNING]
> **CAN RETURN `nil`** if another user could not be authenticated with remote

## Constructor: `RemoteUser(server: string|NetAddress, userName: string, pass: string)`
Description

#### Parameters
- `server: string|NetAddress` - Remote server for authentication
- `userName: string` - Remote username
- `pass: string` - Password

## Fields
| Variable | Description |
|----------|-------------|
| `: ` |  |

## Instance Functions
| Signature | Return | Description |
|-----------|--------|-------------|
| [`()`](#Constructor) | `RemoteUser?` | Constructor |
| [`__init__()`](#__init__) | `nil` | **PACKAGE**  |
| [`save()`](#save) | `boolean` | **OVERRIDE** Saves the remote user to remote |

# Detail

## Functions

### `__init__`
```lua
Queue:__init__(): nil
```
**PACKAGE**

Description

#### Parameters
- `name: type` - Description

---

### `save`
```lua
Queue:save(): boolean
```
Saves the remote user to remote

#### Returns
- `saved: boolean` - Description

---