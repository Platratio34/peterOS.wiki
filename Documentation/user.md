```lua
_G.user
```
# Overview

## Functions

| Signature | Return | Description |
| --- | --- | --- |
| [`sudo(psw)`](#sudo) | `boolean` | Set user as super user |
| [`isSu()`](#isSu) | `boolean` | Check if the current user is the super user |
| [`setSuPass(cPass, nPass)`](#setSuPass) | `boolean` | Set the super user password |
| [`hasPerm(perm)`](#hasPerm) | `boolean` | Check if the current user has the specified permission |
| [`changeUser(name, pass)`](#changePass) | `boolean` | Change the current user |
| [`getUser()`](#getUser) | `string` | Get the current user name |

## Classes

[`LocalUser`](https://github.com/Platratio34/peterOS/wiki/user.LocalUser)

[`RemoteUser`](https://github.com/Platratio34/peterOS/wiki/user.RemoteUser)

# Detail

## Functions

### `sudo`
```lua
_G.user.sudo(psw: string): boolean
```
Set user as super user

#### Parameters
- `psw: sting` - Password

#### Returns
- `isSu: boolean` - If the user is now super user

---

### `isSu`
```lua
_G.user.isSu(): boolean
```
Check if the current user is the super user

#### Returns
- `isSu: boolean` - If the user is currently super user

---

### `setSuPass`
```lua
_G.user.setSuPass(cPass: string, nPass: string): boolean
```
Set the super user password

#### Parameters
- `cPass: string` - Current password
- `nPass: string` - New Password

#### Returns
- `changed: boolean` - If the password was changed

---

### `hasPerm`
```lua
_G.user.hasPerm(perm: string): boolean
```
Check if the current user has the specified permission

#### Parameters
- `perm: string` - Permission to check for

#### Returns
- `has: boolean`

---

### ``
```lua
_G.user.(name: string, pass: string): boolean
```
Change the current user

#### Parameters
- `name: string` - New username
- `pass: string` - New user password

#### Returns
- `changed: boolean`

---

### `getUser`
```lua
_G.user.getUser(): string
```
Get the current user name. **DOES NOT GET SUPER USER**

#### Returns
- `user: string`

---