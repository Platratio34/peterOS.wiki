**v1.8**

```lua
_G.net.certificate
```
# Overview

## Functions

| Signature | Return | Description |
| --- | --- | --- |
| [`init()`](#init) | `boolean` | Initialize the certificate module (ran in net init) |
| [`check(cert: net.Certificate)`](#check) | `boolean` | Check if a certificate is valid |
| [`getKey(msg: NetMessage)`](#getKey) | `byteArray?` | Get public encryption key for origin from certificate, cache, or header. |
| [`copy(cert: net.Certificate)`](#copy) | `net.Certificate` | Copy a certificate |
| [`saveCache()`](#saveCache) | `boolean` | Save the certificate cache |
| [`addCert(msg: NetMessage)`](#addCert) | `NetMessage` | Add applicable self certificate to outgoing message |

## Variables

| Variable | Description |
| --- | --- |
| `available: boolean` | If the certificate module is available, `false` if CCA certificate could not be loaded |

## Classes

[`net.Certificate`](#netcertificate)

# Detail

## Functions

### `init`
```lua
net.certificate.init(): boolean
```
Initialize the certificate module (ran in net init)

#### Returns
- `available: boolean`

---

### `check`
```lua
net.certificate.check(cert: net.Certificate): boolean
```
Check if a certificate is valid

#### Parameters
- `cert: Net.Certificate`

#### Returns
- `valid: boolean`

---

### `getKey`
```lua
net.certificate.getKey(msg: NetMessage): byteArray?
```
Get public encryption key for origin from certificate, cache, or header.

#### Parameters
- `msg: NetMessage`

#### Returns
- `key: byteArray?` - Public encryption key **OR** `nil` if provided certificate could not be verified

---

### `copy`
```lua
net.certificate.copy(cert: net.Certificate): net.Certificate
```
Copy a certificate

#### Parameters
- `cert: net.Certificate`

#### Returns
- `copy: net.Certificate`

---

### `saveCache`
```lua
net.certificate.saveCache(): boolean
```
Save the certificate cache

#### Returns
- `saved: boolean`

---

### `addCert`
```lua
net.certificate.addCert(msg: NetMessage): NetMessage
```
Add applicable self certificate to outgoing message.

Attempts to renew certificate if near expiration

#### Parameters
- `msg: NetMessage`

#### Returns
- `msg: NetMessage`

---

## Classes

### `net.Certificate`

#### Fields
| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Node ID (domain if applicable) |
| `key` | `byteArray` | Node encryption public key |
| `canSign` | `boolean?` | If this node may sign for **ANY** others, if absent or false, may only sign for derivatives |
| `validUntil` | `number` | Certificate expiration time in UTC epoch milliseconds (check with `os.epoch('utc')`) |
| `issuer` | `string` | Issuer's Node ID |
| `signature` | `byteArray` | Signature with issuer's private key *(NOT SIGNED)* |
| `parent` | `net.Certificate?` | Issuer's certificate *(NOT SIGNED)* |