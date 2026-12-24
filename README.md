# Apply to maintain Lumora

Open an issue with the **Maintainer application** template.

1. **Application.** Device, sources and proof that your build boots.
2. **Review.** The Lumora team checks it and labels the issue `accepted` or
   `declined`.
3. **Details.** If accepted, you are asked to open a **Maintainer details**
   issue: the name to show in Settings, contacts, devices and your
   `platform.x509.pem` certificate.
4. **Certification.** Your record is signed into the
   [OTA repository](https://github.com/Lumora-Project/OTA). Set
   `LUMORA_MAINTAINER := <your name>` in your device tree and sign your
   builds with the same platform key; Settings shows them as official.

Never send a private key (`.pk8`, `.key`, `PRIVATE KEY`). Only the
certificate is needed, and anyone who has your private key can publish
"official" builds in your name.

Builds without certification are welcome too: they show your maintainer
name as a community build and do not receive Lumora OTA updates.
