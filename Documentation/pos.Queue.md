**v1.8**

# Class: `Queue`

Instantiate a new queue

## Constructor: `_G.pos.Queue()`
Instantiate a new network socket

## Fields
| Variable | Description |
|----------|-------------|
| `__arr: any[]` | **PRIVATE** |
| `__first: number` | **PRIVATE** |
| `__last: number` | **PRIVATE** |

## Instance Functions
| Signature | Return | Description |
|-----------|--------|-------------|
| [`__init__()`](#__init__) | `nil` | **PRIVATE** Initialize the queue |
| [`enqueue(item)`](#enqueue) | `nil` | Adds an item to the end of the queue |
| [`dequeue()`](#dequeue) | `any?` | Removes the first item from the queue and return it |
| [`peek()`](#peek) | `any?` | Return the fist item in the queue without removing it |
| [`size()`](#size) | `number` | Get the number of items in the queue |
| [`clear()`](#clear) | `nil` | Clear all items from the queue |

# Detail

## Functions

### `__init__`
```lua
Queue:__init__(): nil
```
**PRIVATE**

Initialize the queue

---

### `enqueue`
```lua
Queue:enqueue(item: any): nil
```
Adds an item to the end of the queue

#### Parameters
- `item: any`

---

### `dequeue`
```lua
Queue:dequeue(): any?
```
Removes the first item from the queue and return it

#### Returns
- `item: any?`

---

### `peek`
```lua
Queue:peek(): any?
```
Return the fist item in the queue without removing it

#### Returns
- `item: any?`

---

### `size`
```lua
Queue:size(): number
```
Get the number of items in the queue

#### Returns
- `size: number`

---

### `clear`
```lua
Queue:clear(): number
```
Clear all items from the queue

---