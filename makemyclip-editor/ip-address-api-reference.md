# ip-address — API reference

API reference for the `ip-address` copy installed at `~/workspace/custom-skills/makemyclip-editor/app/node_modules/ip-address/` (version 10.7.8, per its `package.json`, verified 2026-12-24). That package's README keeps install, examples, features, terminology, and the security guidance. This file keeps the rules that change how you should call the API; exact signatures, ranges, and per-method definitions are in the detail files at the end. Source links there point at upstream `main` and may drift from 10.7.8 line numbers.

## Classes

- `new Address4(address: string)` — an IPv4 address, optionally with a CIDR suffix.
- `new Address6(address: string, optionalGroups?: number)` — an IPv6 address, optionally with a CIDR suffix and zone identifier.
- `new AddressError(message: string, parseMessage?: string)` — thrown for invalid addresses and invalid arguments such as masks, numeric ranges, byte arrays, and ports. `parseMessage`, when present, is an HTML fragment marking the unparsable substring with `<span class="parse-error">`; the address content is escaped, but treat it as markup and use `message` for plain text.

The `Address4` and `Address6` constructors parse automatically; calling `parse()` directly is rarely needed. Both expose `address`, `addressMinusSuffix`, `groups`, `parsedAddress`, `parsedSubnet`, `subnet`, `subnetMask`, `v4`, `isCorrect()`, `isInSubnet(other)`, and `isHostInSubnet(other)`. `Address6` adds `address4`, `parsedAddress4`, `elidedGroups`, `elisionBegin`, `elisionEnd`, and `zone`.

## Validation and subnet membership

- `Address4.isValid()` / `Address6.isValid()` allow host bits in the subnet portion: `192.168.1.5/24` and `2001:db8::1/32` are valid. For strict network-address validation compare `correctForm()` with `startAddress().correctForm()`, or use `networkForm()`.
- Prefer `isHostInSubnet(subnet)` over `isInSubnet(subnet)` when classifying a single address. It ignores the address's own mask, so the answer does not change with the CIDR suffix the caller happened to write — the safer choice for untrusted input backing a trust-boundary decision.
- Cross-family membership is always false: an `Address6` is never in an `Address4` subnet and vice versa. Convert first with `Address6.fromAddress4()` or `Address6#to4()`.
- `networkForm()` always prints a prefix: `/32` for a bare IPv4 address, `/128` for a bare IPv6 address.
- `subnetMaskAddress()` and `wildcardMask()` return address objects, not strings; call `.correctForm()` on the result. The wildcard mask is the bitwise inverse of the subnet mask.
- `offset(n)` keeps the subnet mask and throws `AddressError` for a non-integer `n` or a result outside the address space. `nextNetwork()` throws on the last network.
- Exclusive bounds differ by family. IPv4 `startAddressExclusive()` / `endAddressExclusive()` skip the network and broadcast addresses. IPv6 has no broadcast: `endAddress()` is an ordinary assignable address (inside the RFC 2526 subnet-anycast block in a /64), and `endAddressExclusive()` merely drops that one address without modelling the 128 reserved anycast identifiers.

## Trust-boundary classification

- `isGlobal()` is the single predicate to use where a request must not reach an internal or special-purpose destination. On both families it covers everything the individual classifiers name (private, loopback, link-local, CGNAT, unspecified, broadcast, documentation, benchmarking, reserved/ULA, multicast) and blocks they do not, such as IPv4 `0.0.0.0/8` and `192.0.0.0/24` protocol assignments, and IPv6 discard-only `100::/64`, `2001::/23`, deprecated `fec0::/10` and `::/96`, unallocated space, and Teredo `2001::/32` / 6to4 `2002::/16` (relay-dependent, so not global). A native IPv6 address must also be inside `2000::/3`; an IPv4-mapped or NAT64 well-known address instead answers for its embedded IPv4 address (next bullet).
- IPv6 special-property checks (`isLoopback`, `isLinkLocal`, `isMulticast`, `isUnspecified`, `isPrivate`, `isCGNAT`, `isBroadcast`, `isDocumentation`, `isBenchmarking`, `isGlobal`) delegate to `embeddedIPv4()` when the address is IPv4-mapped (`::ffff:0:0/96`) or in the NAT64 well-known prefix (`64:ff9b::/96`). So `::ffff:127.0.0.1`, `::ffff:169.254.169.254`, and `64:ff9b::7f00:1` classify by what they reach, not by their IPv6 wrapper — without this, SSRF filters would read them as non-internal.
- `is4()` is notation only (written as dotted-quad, e.g. `::ffff:127.0.0.1`); `isMapped4()` checks the bits, so `::ffff:7f00:1` is mapped too. `getType()` still reports such addresses as IPv4-mapped.
- `Address6#isPrivate()` is broader than `isULA()` (`fc00::/7`): it also covers mapped/NAT64 RFC 1918 addresses and the whole NAT64 local-use range `64:ff9b:1::/48`. That range is private as a whole because deployments carve different RFC 6052 prefix lengths from it, so no single embedded-IPv4 decoding is correct; decode with `toAddress4Nat64(deploymentPrefix)`.
- There is no native IPv6 CGNAT or broadcast: `Address6#isCGNAT()` and `#isBroadcast()` only return true for an embedded IPv4 address.

## Construction and conversion traps

- Mask constructors throw `AddressError` on non-contiguous masks: `fromAddressAndMask()` (dotted-decimal for v4, hex for v6, as from Node's `os.networkInterfaces()`) and `fromAddressAndWildcardMask()` (Cisco style, e.g. `0.0.0.255` for a v4 `/24`, `::ffff:ffff:ffff:ffff` for a v6 `/64`).
- `fromWildcard()` accepts only trailing whole-unit wildcards: each `*` is 8 bits in v4 (`192.168.*.*`) and 16 bits in v6. Partial or interior wildcards throw. In v6, `::` expands to zero groups, not wildcards, before trailing wildcards are counted.
- Byte arrays are asymmetric. `Address4.fromByteArray()` requires exactly 4 integers 0–255 and rejects signed bytes; `Address6.fromByteArray()` requires exactly 16 integers −128–255 and folds signed values to unsigned. The contracts converge on the stricter form in the next major version. `fromUnsignedByteArray()` is strict 0–255 on both (exactly 4 bytes for v4, 16 for v6). Spread a Node `Buffer` to pass it in (`[...buf]`); wrap `toArray()` / `toByteArray()` / `toUnsignedByteArray()` in `Buffer.from(...)` to get one back.
- Integer ranges: `Address4.fromInteger()` / `fromBigInt()` take `[0, 2**32 - 1]` (the former also requires a non-negative safe integer); `Address6.fromBigInt()` takes `[0, 2**128 - 1]`. Out of range throws `AddressError`.
- `Address4.fromHex()` takes 8 hex digits with optional `:` separators. `Address6.fromURL()` returns `{address, port}` or `{error, address: null, port: null}` rather than throwing; port is `null` when absent or out of range.
- NAT64 embedding (`fromAddress4Nat64` / `toAddress4Nat64`) defaults to `64:ff9b::/96`; prefix length must be 32, 40, 48, 56, 64, or 96, and below /64 the IPv4 octets split around reserved bits 64–71. `toAddress4Nat64()` returns `null` outside the given prefix. `Address6#to4()` inherits a v4 prefix (`subnetMask - 96`) only when the v6 prefix covers the trailing 32 bits, else `/32`.
- Teredo (`inspectTeredo`, meaningful only in `2001::/32`) and 6to4 (`inspect6to4` / `to6to4`, only `2002::/16`) decode embedded IPv4 fields; see the detail file for the returned fields.

## Forms and HTML helpers

- `correctForm()` is the display form: v4 octets with leading zeros stripped; v6 per RFC 5952 (zeros stripped, longest zero run collapsed to `::`, lowercase hex). `Address6#canonicalForm()` is the fully expanded 8-group form for sorting and byte-exact comparison; `isCanonical()` tests for it.
- `reverseForm()` / `fromArpa()` round-trip on both families. V4 accepts the reversed octets with or without `.in-addr.arpa`, root dot, any case. V6 accepts a full 32-nibble `ip6.arpa` name (/128) or a shorter delegated-zone name, whose mask is four bits per nibble.
- `Address4.groupForV6()`, `Address6.group()`, and `Address6.link()` return HTML fragments for an address-inspector UI. The address content is HTML-escaped; anything concatenated around it is the caller's responsibility. `Address6.href(port?)` returns a bracketed `http://[...]/` URL and throws unless the port is an integer 0–65535 or an ASCII-digit string in that range.
- Remaining helpers, defined exactly in the detail files: v4 `toHex`, `toGroup6`, `bigInt`, `mask`, `getBitsBase2`, `binaryZeroPad`, and the individual classifiers (`isMulticast`, `isPrivate`, `isLoopback`, `isLinkLocal`, `isUnspecified`, `isBroadcast`, `isCGNAT`, `isDocumentation`, `isBenchmarking`, `isReserved`); v6 `microsoftTranscription`, `mask`, `possibleSubnets`, `getScope`, `getType`, `getBits`, `getBitsBase2`, `getBitsBase16`, `getBitsPastSubnet`, `binaryZeroPad`, `parse`, `parse4in6`, `decimal`, `bigInt`, `to4in6`, `regularExpressionString`, `regularExpression`, and the individual classifiers (`isCanonical`, `isLinkLocal`, `isMulticast`, `isTeredo`, `is6to4`, `isLoopback`, `isULA`, `isUnspecified`, `isDocumentation`, `isBenchmarking`).

## Detail Files

- `~/workspace/custom-skills/makemyclip-editor/ip-address-address4-reference.md` — every `Address4` constructor, static and instance method, classifier range with its RFC, and property. Open with `muse.read` for an exact IPv4 signature, range, or error rule.
- `~/workspace/custom-skills/makemyclip-editor/ip-address-address6-reference.md` — `Address6` construction, statics, subnet arithmetic, forms, and conversions (NAT64, Teredo, 6to4, byte arrays). Open with `muse.read` for an exact IPv6 signature or conversion rule.
- `~/workspace/custom-skills/makemyclip-editor/ip-address-address6-classifiers-reference.md` — `Address6` classifier definitions, `embeddedIPv4()` delegation, HTML/regex helpers, and properties. Open with `muse.read` before relying on an IPv6 predicate's exact range.
- `~/workspace/custom-skills/makemyclip-editor/ip-address-addresserror-reference.md` — `AddressError` constructor and the `parseMessage` HTML-fragment contract. Open with `muse.read` when handling parse errors for display.
