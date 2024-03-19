# Class: `Parser`

Command line parser utility

## Constructor: `_G.pos.Parser()`
Create a new parser

## Fields
| Variable | Description |
|----------|-------------|
| `flags: {string: CLFlag}` | Table of known command line flags |

## Instance Functions
| Signature | Return | Description |
|-----------|--------|-------------|
| [`parse(args)`](#parse) | `string[], {string: any}` | Parse command line arguments. Pulls out flags and values, and respects quotation marks |
| [`addFlag(name, short?)`](#addFlag) | `nil` | Add a flag to the parser |

## Classes

[`CLFlag`](#CLFlag)

# Detail

## Functions

### `parse`
```lua
Queue:func(args: string[]): string[], {string: any}
```
Parse command line arguments

#### Parameters
- `args: string[]` - Command line arguments

#### Returns
- `arguments: string[]` - Arguments without flags
- `flags: {string: any}` - Table of flags found (full flag name if known)

---

### `addFlag`
```lua
Queue:addFlag(name: string, short?: string): nil
```
Add a flag to the parser

#### Parameters
- `name: string` - Flag name
- `short?: string` - Short name for flag

---

## Classes

### `CLFlag`

| Variable | Description |
|----------|-------------|
| `name: string` | Flag full name |
| `short: string?` | *(Optional)* Flag short name |