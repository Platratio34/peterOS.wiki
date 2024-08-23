# Class: `lib.xml.XMLElement`

> [!IMPORTANT]
> The `XMLElement`'s children can be accessed with `XMLElement[i]` where `i` is the index of the child

## Constructor: `xml.XMLElement(name: string?)`
Create a new XMLElement

> [!IMPORTANT]
> The constructor for `XMLElement` is part of the [xml library](lib.xml)

#### Parameters
- `name: string?` - *(Optional)* Name of the XML element

## Fields
| Variable | Description |
|----------|-------------|
| `: ` |  |

## Instance Functions
| Signature | Return | Description |
|-----------|--------|-------------|
| [`__init__(name?)`](#__init__) | `nil` | **PACKAGE** Initialize this XML element |
| [`addChild(child)`](#addChild) | `nil` | Add a child to this XML element |

# Detail

## Functions

### `__init__`
```lua
Queue:__init__(name: string): nil
```
**PACKAGE**

Initialize this XML element

#### Parameters
- `name: string?` - *(Optional)* Element name

---

### `addChild`
```lua
Queue:addChild(child: XMLElement): nil
```
Add a child to this XML element

**Will set child's `parent` element**

#### Parameters
- `child: XMLElement` - Child element to add

---