# Diameter: New Generation AAA Protocol

*Diameter: New Generation AAA Protocol - Design, Practice, and Applications* is a Wiley book by Hannes Tschofenig, Sébastien Decugis, Jean Mahoney, and Jouni Korhonen (2019; ISBN 978-1-118-87588-9).

The book introduces Diameter and its role in Authentication, Authorization, and Accounting (AAA), then covers protocol concepts, peer communication and routing, security, applications, RADIUS/Diameter interworking, and extension development. It includes freeDiameter examples and exercises.

- [Book page at Wiley](https://www.wiley.com/en-us/shop/general-introductory-electrical-electronics-engineering/diameter-new-generation-aaa-protocol-design-practice-and-applications-p-9781118875889)
- [freeDiameter source repository](https://github.com/freeDiameter/freeDiameter)
- [Current documentation and getting-started guide](https://github.com/freeDiameter/freeDiameter/tree/master/doc)

## Companion virtual machine

The legacy project website offers the virtual machine image described in the book: [Download freeDiameter.ova](https://www.freediameter.net/freeDiameter.ova).

The legacy page lists this SHA-256 checksum:

`a533b311f73a900427e451b490742455d68d50859876dd3f828926d68f387159`

The VM is old and should be treated as a historical learning artifact, not as a current deployment or security baseline. For a current setup, build a newer environment from the [latest freeDiameter source](https://github.com/freeDiameter/freeDiameter) and follow the current documentation above. The source repository and its tests are the reference for current behavior; the book and its VM may describe older versions.