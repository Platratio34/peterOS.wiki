```lua
_G.pos
```
# Overview

## Functions

| Signature | Return | Description |
| --- | --- | --- |
| [`setPath()`](#setPath) | `nil` | Set the package path to `_G.newPackagePath` |
| [`instanceClass(class, ...)`](#instanceClass) | `T` | Instance a given class |
| [`realizePath(path)`](#realizePath) | `string` | Realize path relative to current program |
| [`relizePath(path)`](#relizePath) | `string` | **DEPRECATED** Use `realizePath(path)` |
| [`version()`](#version) | `string` | Get the current PeterOS version |
| [`versionId()`](#versionId) | `string` | Get the current PeterOS version ID (`vX.X` or `vX.X-dev`) |
| [`require(path)`](#require) | `any` | Require packages from `/os/` and `/os/lib/` |

[Event Handling](https://github.com/Platratio34/peterOS/wiki/events)

## Variables

| Variable | Description |
| --- | --- |
| [`log: Logger`] | OS log |

## Sub-Modules

[`gui`](https://github.com/Platratio34/peterOS/wiki/gui)

## Classes

[`Config`](https://github.com/Platratio34/peterOS/wiki/pos.Logger)

[`Logger`](https://github.com/Platratio34/peterOS/wiki/pos.Logger)

[`Parser`](https://github.com/Platratio34/peterOS/wiki/pos.Logger)

[`Queue`](https://github.com/Platratio34/peterOS/wiki/pos.Queue)

# Detail

## Functions

### `setPath`
```lua
_G.pos.setPath(): nil
```
Set the package path to `_G.newPackagePath`

---

### `instanceClass`
```lua
_G.pos.instanceClass(class: table, ...): T
```
Instance a given class

#### Parameters
- `class: table` - Class table of type `T`
- `...` - constructor arguments

#### Returns
- `instance: T`

---

### `realizePath`
```lua
_G.pos.realizePath(path: string): string
```
Realize path relative to current program

#### Parameters
- `path: string` - Relative path

#### Returns
- `path: string` - Absolute path

---

### `relizePath`
```lua
_G.pos.relizePath(path: string): string
```
**DEPRECATED** use [`pos.realizePath(path)`](#realizepath) instead

Realize path relative to current program

#### Parameters
- `path: string` - Relative path

#### Returns
- `path: string` - Absolute path

---

### `version`
```lua
_G.pos.version(): string
```
Gets the current PeterOS version

#### Returns
- `version: string` - PeterOS version

---

### `versionId`
```lua
_G.pos.versionId(): string
```
Get the current POS version ID (`vX.X` or `vX.X-dev`)

#### Returns
- `versionId: string` - PeterOS version ID in the format `vX.X` or `vX.X-dev`

---

### `require`
```lua
_G.pos.require(path: string): any
```
Require function.

Works to require pos packages from `/os/` and `/os/lib/`

#### Parameters
- `path: string` - Package name and path (`.` separated)

#### Returns
- `package: any`

---