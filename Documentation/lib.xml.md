```lua
local xml = pos.require('lib.xml')
```
# Overview

> [!IMPORTANT]
> This is a loaded library and must loaded and referenced using `pos.require('lib.xml')`
>
> It is **NOT** injected into the global table

## Functions

| Signature | Return | Description |
| --- | --- | --- |
| [`parse(str)`](#parse) | `XMLElement` | Parses a string form XML data |
| [`parseForTag(str)`](#parseForTag) | `XMLElement?, string?` | Parse a string for the next XML Element |
| [`XMLElement(name?)`](#XMLElement) | `XMLElement` | Create a new XMLElement |
| [`xmlElementToString(element)`](#xmlElementToString) | `string` | Convert an XMLElement to a string |

## Constants

`PARENT_ELEMENT_NAME`: `_xml_` - Name of XML parent element for parsing

## Classes

[`XMLElement`](lib.xml.XMLElement)

# Detail

## Functions

### `parse`
```lua
xml.parse(str: string): XMLElement
```
Parses a string form XML data

#### Parameters
- `str: string` - String to parse

#### Returns
- `xml: XMLElement` - Parent XML element

---

### `parseForTag`
```lua
xml.parseForTag(str: string): XMLElement?, string?
```
Parse a string for the next XML Element

#### Parameters
- `str: string` - String to parse

#### Returns
- `xmlElement: XMLElement` - XML element, if present
- `recaning: string` - String after XML element (string includes respective closing element)

---

### `XMLElement`
```lua
xml.XMLElement(name: string?): XMLElement
```
Create a new XMLElement

See [`XMLElement`](lib.xml.XMLElement) for more information

#### Parameters
- `name: string?` - *(Optional)* Name of the XML element

#### Returns
- `xmlElement: XMLElement` - New XML element

---

### `xmlElementToString`
```lua
xml.xmlElementToString(element: XMLElement): 
```
Convert an XMLElement to a string

#### Parameters
- `: XMLElement` - XML element to convert to a string

#### Returns
- `xmlElement: string` - The XML element as a string

---