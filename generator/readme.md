# Generator

A lightweight, zero-dependency random data generator for Node.js.  
Perfect for testing, seeding databases, generating mock data, creating tokens, secrets, usernames, and more.

Built only with Node.js built-in modules (`crypto` and `net`). No external dependencies.

---

## Features

- Zero dependencies
- Cryptographically secure where it matters (tokens, salts, UUIDs, random bytes)
- Consistent and simple API
- Fully synchronous (except `availablePort`)
- Ideal for tests, fixtures, seeding, and development tools

---

## Installation

```bash
# Inside the project-component repository
const gen = require('./generator/generator');

# Or copy the single file `generator.js` into your project
```

---

## Quick Start

```js
const gen = require('./generator/generator');

console.log(gen.uuid());
console.log(gen.username());
console.log(gen.email());
console.log(gen.password({ length: 20 }));
console.log(gen.apiKey());
console.log(gen.creditCard());
console.log(gen.ipv4());
```

---

## Full API Reference

### 1. UUID & IDs

#### `uuid()`
Generates a standard UUID v4 using Node.js `crypto.randomUUID()`.

```js
gen.uuid()
// → "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
```

#### `nanoid(length = 21)`
Generates a URL-safe unique ID similar to the popular `nanoid` library.  
Uses a custom alphabet (`A-Za-z0-9_-`).

```js
gen.nanoid()
// → "V1StGXR8_Z5jdHi6B-myT"

gen.nanoid(12)
// → "A1b2C3d4E5f6"
```

#### `shortId(length = 12)`
Shorter version of `nanoid`. Good for short public IDs.

```js
gen.shortId()
// → "Xk9mP2qR4vL8"
```

#### `ulid()`
Generates a ULID-like string (timestamp + randomness).  
Sortable by time because the first part is based on `Date.now()`.

```js
gen.ulid()
// → "01ARZ3NDEKTSV4RRFFQ69G5FAV"
```

#### `objectId()`
Generates a MongoDB-style 24-character ObjectId.  
First 8 characters are a hex timestamp, the rest is random.

```js
gen.objectId()
// → "507f1f77bcf86cd799439011"
```

---

### 2. Tokens & Secrets

#### `token(length = 32, encoding = 'hex')`
Generates a cryptographically secure random token using `crypto.randomBytes`.

Supported encodings:
- `'hex'` (default)
- `'base64'`
- `'base64url'`

```js
gen.token()
// → "a1b2c3d4e5f67890..."

gen.token(24, 'base64')
// → "xK9mP2qR4vL8..."
```

#### `apiKey(prefix = 'sk', length = 32)`
Creates a prefixed API key (common pattern for secret keys).

```js
gen.apiKey()
// → "sk_a1b2c3d4e5f67890..."

gen.apiKey('pk', 24)
// → "pk_xK9mP2qR4vL8..."
```

#### `bytes(size = 16)`
Returns a raw `Buffer` of random bytes.

```js
gen.bytes(32)
// → <Buffer a1 b2 c3 ...>
```

#### `base64(length = 24)`
Shortcut for `token(length, 'base64')`.

#### `salt(bytes = 16)`
Generates a hex salt. Throws an error if `bytes < 8` (too weak).

```js
gen.salt()
// → "a1b2c3d4e5f67890..."
```

---

### 3. Ports

#### `port(min = 1024, max = 65535)`
Returns a random integer port number within the given range.

```js
gen.port()
// → 38472

gen.port(3000, 4000)
// → 3471
```

#### `availablePort(start = 3000, end = 65535)`
**Async** function.  
Tries ports starting from `start` until it finds one that is free (by temporarily binding a server).

```js
const freePort = await gen.availablePort(3000);
console.log(freePort); // e.g. 3007
```

---

### 4. Numbers

#### `int(min = 0, max = 100)`
Random integer between `min` and `max` (inclusive).

```js
gen.int(1, 10) // → 7
```

#### `float(min = 0, max = 1, decimals = 2)`
Random floating point number, rounded to the specified number of decimal places.

```js
gen.float(0, 100, 3) // → 42.157
```

#### `boolean(probability = 0.5)`
Returns `true` with the given probability.

```js
gen.boolean()      // 50% chance of true
gen.boolean(0.8)   // 80% chance of true
```

---

### 5. Strings

#### `string(length = 16, alphabet = ...)`
Core string generator. You can pass a custom alphabet.

```js
gen.string(10)
// → "aB3xK9mP2q"

gen.string(8, 'ABCDEF')
// → "CABFEDAC"
```

#### Convenience methods:

| Method | Alphabet | Default Length |
|--------|----------|----------------|
| `alphanumeric(length)` | `A-Za-z0-9` | 16 |
| `numeric(length)` | `0-9` | 6 |
| `hex(length)` | `0-9a-f` | 16 |
| `base58(length)` | Bitcoin-style (no 0, O, I, l) | 16 |

---

### 6. Password & OTP

#### `password(options = {})`
Generates a strong password.

**Options:**
```js
{
  length = 16,
  uppercase = true,
  lowercase = true,
  numbers = true,
  symbols = true
}
```

```js
gen.password()
// → "K9#mP2$vL8@qR4!"

gen.password({ length: 24, symbols: false })
// → "aB3xK9mP2qR4vL8nM7cD1eF"
```

#### `otp(length = 6)`
Generates a numeric one-time password.

```js
gen.otp()     // → "483920"
gen.otp(8)    // → "19483726"
```

---

### 7. Username & Slug

#### `username()`
Creates a readable username by combining a random adjective + noun + number.

```js
gen.username()
// → "swift-tiger42"
// → "cosmic-phoenix7"
```

#### `slug()`
Similar to username but uses hyphens (good for URLs or file names).

```js
gen.slug()
// → "brave-eagle-17"
```

---

### 8. Emoji

#### `emoji()`
Returns a single random emoji from a curated list.

#### `emojis(count = 3)`
Returns multiple emojis concatenated.

```js
gen.emoji()     // → "🚀"
gen.emojis(5)   // → "🔥✨🎉💡🌈"
```

---

### 9. Credit Card (Luhn Valid)

These generate **fake but valid-looking** credit card numbers (for testing only).

#### `creditCard()`
Generates a Luhn-valid Visa-like number (starts with 4) and formats it with spaces.

```js
gen.creditCard()
// → "4532 1488 0343 6467"
```

#### `cvv(length = 3)`
Random CVV.

#### `expiry()`
Random future expiry date (MM/YY format, years 2025–2032).

```js
gen.cvv()     // → "483"
gen.expiry()  // → "09/28"
```

---

### 10. Contact Information

#### `phone(countryCode = '+1')`
Generates a formatted phone number.

```js
gen.phone()
// → "+1 (415) 555-0192"

gen.phone('+234')
// → "+234 (803) 456-7890"
```

#### `email()`
Creates a realistic-looking email using a generated username + random domain.

```js
gen.email()
// → "swift-fox23@mail.com"
```

---

### 11. Domain & URL

#### `domain()`
Generates a random domain name.

```js
gen.domain()
// → "happytiger42.com"
```

#### `url()`
Full URL with random protocol, domain and path.

```js
gen.url()
// → "https://braveeagle17.io/cool-path"
```

---

### 12. Network

#### `ipv4()` / `ip()`
Random IPv4 address.

```js
gen.ipv4()
// → "192.168.1.42"
```

#### `ipv6()`
Random IPv6 address.

```js
gen.ipv6()
// → "2001:0db8:85a3:0000:0000:8a2e:0370:7334"
```

#### `mac()`
Random MAC address.

```js
gen.mac()
// → "a1:b2:c3:d4:e5:f6"
```

---

### 13. Geo Coordinates

```js
gen.lat()           // Latitude  (-90 to 90)
gen.lng()           // Longitude (-180 to 180)
gen.coordinates()   // { lat: ..., lng: ... }
```

---

### 14. Colors

```js
gen.hexColor()      // → "#a1b2c3"
gen.rgb()           // → { r: 120, g: 45, b: 200 }
gen.hsl()           // → { h: 210, s: 70, l: 45 }
gen.colorName()     // → "crimson"
```

---

### 15. Date

#### `date(start = new Date(2000, 0, 1), end = new Date())`
Returns a random `Date` object between `start` and `end`.

```js
gen.date()
// → 2017-04-12T08:23:11.000Z

gen.date(new Date('2020-01-01'), new Date('2024-12-31'))
```

---

### 16. File Helpers

#### `fileName(ext?)`
Generates a random file name. If no extension is provided, one is chosen randomly.

```js
gen.fileName()
// → "swift_tiger_42.png"

gen.fileName('pdf')
// → "cosmic_phoenix_7.pdf"
```

#### `mimeType()`
Returns a random common MIME type.

```js
gen.mimeType()
// → "image/png" | "application/json" | "video/mp4" | ...
```

---

### 17. Other Utilities

#### `userAgent()`
Returns a realistic browser User-Agent string (Chrome, Firefox, Safari, mobile, etc.).

#### `semver()`
Generates a random semantic version string.

```js
gen.semver()
// → "2.14.7"
```

---

### 18. Array Helpers

#### `pick(array)` / `choice(array)`
Returns a random element from the array.

```js
gen.pick(['red', 'green', 'blue'])
// → "green"
```

#### `sample(array, count = 1)`
Returns `count` unique random elements (without replacement).

```js
gen.sample(['a', 'b', 'c', 'd', 'e'], 3)
// → ['c', 'a', 'e']
```

#### `shuffle(array)`
Returns a new shuffled copy of the array (original is not modified).

```js
gen.shuffle([1, 2, 3, 4, 5])
// → [3, 1, 5, 2, 4]
```

---

## How It Works (Internal Overview)

- **Cryptographic randomness**: Uses `crypto.randomBytes` and `crypto.randomInt` for tokens, salts, UUIDs, and secure values.
- **Fast non-crypto randomness**: Uses `Math.random()` only for non-sensitive values (usernames, colors, dates, etc.).
- **Luhn algorithm**: Implemented for valid credit card numbers.
- **Port scanning**: Uses Node’s `net` module to check if a port is free.
- **Word lists**: Contains curated lists of adjectives, nouns, emojis, colors, MIME types, and file extensions.

---

## Important Notes

- Credit card numbers, phone numbers, emails, etc. are **fake** and intended only for testing and development.
- Do **not** use generated credit cards or personal data in production systems.
- `availablePort` is the only asynchronous function.
- All other functions are synchronous and very fast.

---

## License

MIT © 2026 amk2406