# Third-Party Licenses

This Godot GDExtension includes and links against the following third-party open-source software components.

---

## open62541

- **Description:** Open-source C implementation of OPC UA (IEC 62541)
- **Website:** https://open62541.org
- **Repository:** https://github.com/open62541/open62541
- **Version Used:** v1.5.4 for automatically downloaded files; local copies may differ
- **License:** Mozilla Public License 2.0 (MPL-2.0)

### Source Code Availability (MPL-2.0 Notice)
The automatically downloaded amalgamation comes from the upstream release:

- https://github.com/open62541/open62541/releases/tag/v1.5.4

The build script modifies the downloaded header to select the target platform
automatically and disable mbedTLS. When distributing binaries, comply with
MPL-2.0, including making the corresponding source and modified header
available. The license text is at https://www.mozilla.org/MPL/2.0/.

---

## godot-cpp

- **Description:** Official C++ bindings for the Godot Engine GDExtension API
- **Repository:** https://github.com/godotengine/godot-cpp
- **Version Used:** godot-4.3-stable *(update if using a different release)*
- **License:** MIT License

```text
Copyright (c) 2017-present Godot Engine contributors (see AUTHORS.md).

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
