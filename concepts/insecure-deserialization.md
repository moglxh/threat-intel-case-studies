# Concept Note: Insecure Deserialization

## Definition
**Serialization** converts an object in memory into a storable or transmittable format (JSON, XML, binary bytes). **Deserialization** converts it back into an object. A deserialization flaw is **insecure** when an application rebuilds objects from untrusted data without restricting which types can be created or what values they carry.

## Why it is dangerous
Creating or populating an object can run code automatically (constructors, property setters, finalizers, "magic" methods). If an attacker controls the serialized data, they may be able to:

- **Tamper with data:** change values the application trusts (for example a role or price field stored in a serialized object).
- **Change application logic:** supply an object of an unexpected type that behaves differently.
- **Achieve remote code execution (RCE):** chain together existing classes in the application or its libraries so that normal object-building ends up running attacker-chosen actions. These chains are called **gadget chains**.

The key idea: the attacker is not injecting new code into the application. They are **reusing code that is already there**, steered by data.

## Where it shows up
| Ecosystem | Typical risk area |
|---|---|
| Java | Native binary serialization in web apps and middleware |
| PHP | `unserialize()` on user-controlled input (cookies, parameters) |
| Python | `pickle` and similar formats used on untrusted data |
| .NET | Serializers that honour type information inside the data, including some JSON ones |
| Ruby | Marshal and YAML loading on untrusted input |

_Note: exact details vary by library and version; check current documentation._

## How it is usually found
- **Black box:** spotting serialized data in requests (cookies, hidden fields, API bodies) and observing how the application reacts to modified values.
- **White box:** reviewing source code for deserialization calls that receive user-controlled input, and checking which libraries provide usable gadget classes.

## Defences
1. Avoid deserializing untrusted data at all. Prefer simple, data-only formats and explicit parsing into known types.
2. If unavoidable, **allow-list** the types that may be created, and never accept arbitrary type names from the data.
3. Verify integrity (for example a signature or HMAC) **before** deserializing.
4. Keep libraries patched; many gadget chains live in third-party dependencies.
5. Run the application with least privilege and restrict outbound network access to limit impact.
6. Log and alert on unusual process execution and outbound connections from application servers.

## Detection ideas (blue team)
- Application server process spawning a shell or scripting engine.
- Unexpected outbound connections from servers that rarely initiate them.
- Spikes of malformed or unusually large POST bodies to endpoints that accept structured data.

## Related case studies
- [Ivanti ITSM: exploitation attempt one day after a CVSS 10.0 patch](../case-studies/2026-12-ivanti-itsm-deserialization-rce/README.md)

## My learning notes
i learned that the traffic data contains the symbol dot . at the end, it's very likely that the data was sent in serialization. It will be only true if the data is not being encoded using Base64 or Hexadecimal schemas. If the data is being encoded, then it's best to check if the serialization is likely happening or not by looking at the starting characters of the parameter value. For example if data is Base64 encoded, then it will most likely start with gASV.

## References
- [PortSwigger Web Security Academy: Insecure deserialization](https://portswigger.net/web-security/deserialization)
- [OWASP: Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html)
