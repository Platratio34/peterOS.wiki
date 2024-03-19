# Class: `Logger`

Basic to file logger

## Constructor: `_G.pos.Logger(path: string, printToConsole?: boolean, copyOld?: boolean)`
Creates a new logger

#### Parameters
- `path: string` - Absolute path to log file OR file name in `/home/.pgmLog/`
- `printToConsole?: boolean` - *(Optional)* If the logger should also print to the shell
- `copyOld?: boolean` - *(Optional)* If the old log file on path should be copied to `<path>_old.log`

## Fields
| Variable | Description |
|----------|-------------|
| `path: string` | *(Read Only)* Log file path |
| `print: boolean` | If the logger should also print to the shell |
| `logTime: boolean` | If time should be inclined in the log |
| `__level: LoggerLevel` | **PRIVATE** Log level (`DEBUG`-`NONE`) |
| `__file: Handle?` | **PRIVATE** File write handle |
| `__errorFile: Handle?` | **PRIVATE** Error file write handle |

## Instance Functions
| Signature | Return | Description |
|-----------|--------|-------------|
| [`__init__(path, printToConsole?, copyOld?)`](#__init__) | `nil` | **PACKAGE** Initializes the logger |
| [`fileIsOpen()`](#fileIsOpen) | `boolean` | Checks if the file is currently open for writing |
| [`setPath(path)`](#setPath) | `nil` | Sets the file path for new log messages |
| [`setLevel(level)`](#) | `nil` | Sets the logging severity level |
| [`getLevel()`](#) | `LoggerLevel` | Gets the current logging severity level |
| [`flush()`](#) | `nil` | Flushes the file. Called after every write |
| [`write(str)`](#) | `nil` | Write a line to the log file |
| [`getTimeString()`](#getTimeString) | `string` | Get a formatted string for the current time |
| [`debug(message)`](#debug) | `nil` | Logs a `DEBUG` message |
| [`info(message)`](#info) | `nil` | Logs a `INFO` message |
| [`warn(message)`](#warn) | `nil` | Logs a `WARN` message |
| [`error(message)`](#error) | `nil` | Logs a `ERROR` message |
| [`fatal(message)`](#fatal) | `nil` | Logs a `FATAL` message |
| [`_writeError(str)`](#_writeError) | `nil` | **PROTECTED** Write a error line to the log file |

## Enums

[`LoggerLevel`](#LoggerLevel)

# Detail

## Functions

### `__init__`
```lua
Queue:__init__(): nil
```
**PACKAGE**

Initializes the logger

#### Parameters
- `path: string` - Absolute path to log file OR file name in `/home/.pgmLog/`
- `printToConsole?: boolean` - *(Optional)* If the logger should also print to the shell
- `copyOld?: boolean` - *(Optional)* If the old log file on path should be copied to `<path>_old.log`

---

### `isFileOpen`
```lua
Queue:isFileOpen(): boolean
```
Checks if the file is currently open for writing

#### Returns
- `fileIsOpen: boolean`

---

### `setPath`
```lua
Queue:setPath(path: string): nil
```
Sets the file path for new log messages

#### Parameters
- `path: string` - Absolute path to log file OR file name in `/home/.pgmLog/`

---

### `setLevel`
```lua
Queue:setLevel(level: LoggerLevel): nil
```
Sets the logging severity level

#### Parameters
- `level: LoggerLevel` - Logging severity level

---

### `getLevel`
```lua
Queue:getLevel(): LoggerLevel
```
Gets the current logging severity level

#### Returns
- `level: LoggerLevel`

---

### `flush`
```lua
Queue:flush(): nil
```
Flushes the file. Called after every write

---

### `write`
```lua
Queue:write(str: string): nil
```
Write a line to the log file

#### Parameters
- `str: string` - Line to write, without trailing new line

---

### `getTimeString`
```lua
Queue:getTimeString(): string
```
Get a formatted string for the current time. Formatted (`HH:MM:SS.mmmm`)

#### Returns
- `time: string`

---

### `debug`
```lua
Queue:debug(message: string): nil
```
Logs a `DEBUG` message

#### Parameters
- `message: string` - Debug message

---

### `info`
```lua
Queue:info(message: string): nil
```
Logs a `INFO` message

#### Parameters
- `message: string` - Info message

---

### `warn`
```lua
Queue:warn(message: string): nil
```
Logs a `WARN` message

#### Parameters
- `message: string` - Warning message

---

### `error`
```lua
Queue:error(message: string): nil
```
Logs a `ERROR` message

#### Parameters
- `message: string` - Error message

---

### `fatal`
```lua
Queue:fatal(message: string): nil
```
Logs a `FATAL` message

#### Parameters
- `message: string` - Fatal error message

---

### `_writeError`
```lua
Queue:_writeError(str: string): nil
```
**PROTECTED**

Write a error line to the log file

#### Parameters
- `str: string` - Line to write, without trailing new line

---

## Enums

### `LoggerLevel`
```lua
_G.pos.LoggerLevel
```

Logging severity level

| Name | Value | Description |
|------|-------|-------------|
| `DEBUG` | `5` | Logs all messages |
| `INFO` | `4` | Logs all messages but debug |
| `WARN` | `3` | Logs all warning and error messages |
| `ERROR` | `2` | Logs error messages |
| `FATAL` | `1` | Logs only fatal error messages |
| `NONE` | `0` | Does not log messages |