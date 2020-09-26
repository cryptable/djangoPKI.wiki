Welcome to the djangoPKI wiki!
==============================

Intoduction
-----------

While learning Django, I'll be creating a PKI system together with a certificate management system. It will exists out of different Django applications, such as:

- CA: Certification Authority
- RA: Registration Authority with workflow language, supporting multiple CA/PKI systems
- CM: Certificate Management System using plugs system:
  - Ansible
  - ACME
- CDV: Certificate Detection and Verification
- OCSP: Online Certificate Status Protocol server

All the modules will be optional to make it as small as possible