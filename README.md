# Integrate cryptographic and visual signatures to PDFs

This issue follows up on a need raised during the hackathon co-organised by DINUM and École 42 in September 2026: Drive users cannot sign PDF documents directly in Drive.

Public agents regularly need to sign documents such as contracts, agreements and certificates. Today, they have to download the PDF, sign it with another tool, and upload it again. This breaks the workflow and gives no guarantee about the signature's validity.

This issue proposes a solution to sign PDFs from Drive in two complementary ways:
- **visually**: each signer places their handwritten signature (PNG image) and their name on the document;
- **cryptographically**: the server signs the PDF in the PAdES-B-T format, one of the electronic signature formats recognised by the European eIDAS regulation, with a trusted time-stamp.

## I. Cryptographic signature

In 2016, ETSI, the European standards body for telecommunications, published a set of standards for electronic signatures, electronic seals, time-stamps and the companies that provide these services. These standards put into practice the requirements of eIDAS, the EU regulation on electronic signatures.

For PDF files, ETSI defines a signature format called PAdES. It comes in four levels, each one adding something to the previous one:

- **B-B**: the basic signature;
- **B-T**: the signature plus a trusted time-stamp;
- **B-LT**: adds the data needed to check the signature later;
- **B-LTA**: adds regular time-stamps so the signature can be checked for many years.

In this issue, we only offer PAdES-B-T signatures. What makes them special is the time-stamp: an independent organisation certifies the exact date and time the document was signed. This date can be trusted, unlike the date set on the signer's own computer.

A PAdES-B-T signature needs two things:

- a digital certificate (X.509 format) issued by a Certification Authority (CA), which confirms who the signer is;
- a Time-Stamping Authority (TSA), which provides the trusted date and time.

### How does it work?

Once the signer has obtained their digital certificate and opened an account with a TSA, they can sign PDFs with their private key:

<img width="700" alt="pades-bt-keys-certificate-timestamp" src="https://github.com/user-attachments/assets/be54e723-d51a-40f5-b662-b1f53460ffab" />

> [!NOTE]
> **PAdES signature validators:** [Adobe Acrobat Reader](https://get.adobe.com/reader/) (signature panel), the European Commission's [DSS demo validator](https://ec.europa.eu/digital-building-blocks/DSS/webapp-demo/validation), and [VerifierSignature.fr](https://verifiersignature.fr/) (private service). Online validators require uploading the document: do not use them with confidential files.
>
> **La Suite numérique's Drive** is a self-hosted tool, run by a dedicated public team (comparable to a small company) and provided to public agents. Each administrative service will purchase its own certificate from a trusted Certification Authority (CA) and its own TSA account. Agents will then sign documents on behalf of their service: the certificate is issued by the CA to the service, not to individual agents. In eIDAS terms, this is an **electronic seal**: it guarantees that the document comes from the service and has not been modified since. To know which agent applied the seal, the application will restrict who can seal documents (access control) and keep a log of every signature.

> [!WARNING]
> During development, we will use free public TSAs and a self-signed X.509 certificate, so validators will report test signatures as untrusted. The server application will nevertheless fully comply with the PAdES-B-T format, so that signatures become valid in production, once a certificate issued by a trusted CA and a production TSA are in place.

### Why choose pyHanko as a server-side signing tool?

pyHanko is an open-source Python library (MIT licence) for signing and validating PDFs.

- **PAdES-B-T signatures**: given a certificate issued by a CA and a TSA URL, it signs the PDF with the service's private key and embeds the time-stamp.
- **Flexible key storage**: the key can be a file, a hardware security module (HSM) or a remote signing service.
- **Visible signatures**: it can add a signature box (image and text) at a chosen position, protected by the signature.
- **Incremental signing (several signatures)**: new data is appended to the file, so existing signatures stay valid. Document locking (DocMDP) is also supported.
- **Django-friendly**: it is pure Python, so it fits into a dedicated Django app, and its asynchronous API works well in background tasks such as Celery.

#### Known pyHanko issues

The [known issues](https://docs.pyhanko.eu/en/latest/known-issues.html) concern validating PDFs with comments added after signing (we only sign), basic signature appearances (we draw the signature box ourselves), some command-line features (we use the Python API), and PDF/A and PDF/UA files (not required for our documents).

## II. Incremental signing (several signatures)

A PAdES signature protects the exact bytes of the document at the time of signing.

- **Rewriting the file breaks the signature.** This happens when an editor re-saves the whole PDF, even with no visible change.
- **Appending changes keeps it intact.** Changes added as an incremental update (new data added at the end of the file) leave existing signatures cryptographically intact. Validators still inspect what was added, and accept or reject it **according to the permissions set by the first signer**.

These permissions are set by a certification signature (DocMDP), which must be the first signature of the document. There are three levels ([ISO 32000-1, §12.8.2.2](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/PDF32000_2008.pdf)):

| Level | Changes allowed after certification |
|---|---|
| **P=1** | None |
| **P=2** | Filling in forms and adding signatures |
| **P=3** | Same as P=2, plus annotations (comments, stamps, etc.) |

> [!WARNING]
> P=3 is risky: [research by PDF Insecurity](https://pdf-insecurity.org/signature/certification.html) shows that annotations can be used to change what a certified document displays without invalidating the certification. This is the *Evil Annotation Attack*. P=3 should therefore not be used for contracts.

### Our approach for documents with several signatures:

#### Option A : the number and order of signers is known in advance:

1. The **first and intermediate signatures** are regular approval signatures.
2. The **last signature** locks the document (**P=1**), so that no further changes are allowed.
(Each signature has been preceeded by a graphical modification of the PDF)

#### Option B : the number and order of signers is unknown:

1. Once all the graphical signatures are applied to the PDF (also with pyHanko).
2. The **first signature** has **P=2** permission: only further signatures are allowed (no graphical modification).
3. The **intermediate signatures** are regular approval signatures.
4. The **last signature** locks the document (**P=1**), so that no further changes are allowed.

> [!NOTE]
> Before asking several users to sign a document, the application must know the list and order of signatories, so that only the last signature applies the P=1 lock. If there is a single signatory, their signature can certify the document directly with P=1 (option A).
>
> If the number of signatories is not known in advance (option B), the document can be locked afterwards by a final seal applied by the service once all signatures are collected.

## III. Combining visual and cryptographic signatures

To combine a visual signature with a PAdES-B-T signature, the two steps are handled separately.

**Visual signature (by each signatory, in the browser).** Each signatory places their visual signature from their personal space in La Suite numérique's Drive:

1. They open the document in the built-in PDF viewer (react-pdf).
2. Using additional JavaScript libraries, they choose where to place their signature on the page.
3. The signature box contains their handwritten signature as a PNG image, which they can resize by hand.
4. The name shown in the box (full name or initials) is controlled by the server: signatories can only use the first and last name(s) linked to their user account. They cannot type a different name.

**Cryptographic signature (by the server).** The PAdES-B-T signature is then applied by the server (after recieving signature position inside the PDF, its content, size, etc.), as described in the two workflows below: each cryptographic signature will contain its signer's information.

> [!WARNING]
> **Rotated pages.** The signature box must be drawn upright as the signer sees it, which requires handling two cases:
> - **Rotation in the viewer** (react-pdf `rotate` prop): reset the rotation to 0 and hide the rotate buttons while the signer places their signature. Otherwise, the box is converted to PDF coordinates with swapped width and height, and its content no longer matches the preview.
> - **Rotation in the PDF itself** (`/Rotate` entry of the page, common with scanned documents): pyHanko draws the signature appearance in the unrotated page space, so the signature would appear sideways. The server must read the page's `/Rotate` value (0, 90, 180 or 270) and draw the signature box rotated accordingly before signing.
>
> **Mobile devices.** Signature placement must be tested on phones and tablets:
> - dragging and resizing the box with touch gestures;
> - small screens and pinch-to-zoom, which change the display scale used to convert the box position to PDF coordinates;
> - adding the PNG signature from a mobile device;
> - performance with long or heavy PDFs.

### Two options to combine visual and cryptographic signatures

As explained above, only permissions P=1 and P=2 are acceptable for contracts. pyHanko writes them into the PDF to prevent/limit further changes. It can also sign without setting any permission, which is less restrictive for the following signatures.

We must however distinguish two main cases (discussed above):

1. **Option A: the number of signers is known in advance**. Each signer adds their visual signature to the PDF, which the server then signs with PAdES-B-T. In this case, no P=2 certification is used, because once a document is certified with P=2, adding a new visual signature field counts as a forbidden change, and the certification signature is reported as invalid. Instead, each signature is a regular approval signature, and only the last signature locks the document with P=1:
<img width="1800" height="1400" alt="workflow1-option-a-sealed-visual-signatures" src="https://github.com/user-attachments/assets/6bc5d728-59b5-4b23-8b8b-fe7e8f2e6aaf" />
<br>

2. **Option B: the number of signers is not known in advance**. Each signer places their visual signature in the browser; it is stored in the database, with its position, size, PNG, name and date, and displayed as an overlay on top of the original PDF, which is never modified. When the document is printed, downloaded or finalised, the browser sends the ordered list of visual signatures to the server. The server makes a copy of the PDF, creates one signature field per signer, draws all visual signatures into it, and then seals it in signing order: the first signature certifies the document with P=2, the intermediate ones are approval signatures, and the last one locks it with P=1. Because all signature fields are created together with the P=2 certification, the following signatures only fill in existing fields, which P=2 allows. The drawback concerns dates: only the browser dates show when each signer actually placed their signature, while all PAdES-B-T time-stamps are set at finalisation time. Here, the time-stamp means "the date on which the service certifies that it has checked all signatures":
<img width="1800" height="1600" alt="Workflo2-optionB-all-signatures-at-once" src="https://github.com/user-attachments/assets/da2f72e5-e3fb-482f-acfa-8f0b942465c7" />
<br>

> [!NOTE]
> | | Option A: sign as you go | Option B: collect, then seal |
> |---|---|---|
> | **Pros** | Each PAdES-B-T time-stamp shows when that person signed.<br>The signed PDF is the only file: no copy to manage. | Any number of signers, not known in advance.<br>Full P=2 protection during sealing. |
> | **Cons** | No P=2 protection between signatures: changes are only reported, not forbidden.<br>The last signer must be known to apply the P=1 lock. | All time-stamps share the finalisation date; signing dates are only declared by the application.<br>A copy of the PDF must be kept alongside the original. |

> [!WARNING]
> We need to decide now how the visual signatures are stored and linked to their PDF. Option B depends on it entirely, and option A needs it for the signature log. Relational tables in Django's database seem the natural choice, for example:
> - **SignatureRequest**: the document (and its exact version, identified by its SHA-256), the initiator, the status (in progress, finalised) and the finalised PDF.
> - **Signer**: one row per signer, with their user account, their position in the signing order and their status (pending, signed, declined).
> - **VisualSignature**: page, position, size, name format, PNG reference, date, and the eIDAS level of the login.
>
> The PNG images themselves should be kept in the same file storage as the documents, with only their reference stored in the database.

## IV. eIDAS levels and e-mail notifications

Two additional features can be added. The first one is restrictive: it strengthens the control over who can sign. The second one adds convenience: it notifies each signer by e-mail when a document is waiting for their signature.

**eIDAS level of assurance.** The level at which the user logged in is provided in the `acr` claim of the ID token returned by ProConnect (for example `eidas1` for a password-only login, or `eidas2` / `-mfa` values when multi-factor authentication was used). The application can read this value from the user's session and refuse to let users sign if their login does not meet the required level.

> [!NOTE]
> For more security, signing can be restricted to users who logged in with multi-factor authentication. The authentication level can also be recorded in the signature log, next to the agent's name.

> [!WARNING]
> E-mail notifications and the eIDAS level check must be planned during development, so that they are ready for production.

## V. Tracking the signature workflow

The owner of a document should be able to follow the signatures they requested. By opening the document, they see the list of requested signers and, for each one:
- whether they have signed, are still pending, or have declined;
- the date of their signature;
- the eIDAS level of their login when they signed (if several levels are allowed).

Each signer should also be able to see all the documents they have signed, in a "Documents I signed" list. This gives them their own record, which they can use to check what was signed on their behalf.

> [!WARNING]
> We must decide which version of the document appears in the "Documents I signed" list of a first or intermediate signer:
> - **the version they signed**: exactly the document as it was when they signed, but without the signatures added after them;
> - **the latest version**: the document with all the signatures collected so far, including the final one once the workflow is complete.
>
> Both can be offered: the version they signed, with a link to the latest version.

## VI. Step-by-step implementation in Drive

### 1. pyHanko as a Django app

- Add a Django app that wraps pyHanko. The service's certificate and private key are stored on the server, outside the code repository (file path and password passed as environment variables); in production, they should be kept differently. The TSA URL is part of the app settings.
- Add a "Sign" action on PDF files: the owner chooses the signers and their order, and only these signers can sign.
- Implement option A or option B first (see above).
- Check each signed PDF automatically with pyHanko's validation in the test suite, or manually with the validators listed above.

### 2. Visual signature overlay

- Add JavaScript / React libraries to place and resize each signer's visual signature on top of the document in the PDF viewer.
- Store each visual signature in the database, linked to its PDF (ref. the data model above).
- Check that the signature box is correctly sent to the server and drawn into the PDF by pyHanko, including on mobile devices and with rotated pages.
- Test with several signers.

### 3. Workflow features

- Data model: signature requests, signers and visual signatures.
- E-mail notifications to signers.
- Tracking of the signature workflow for owners and signers.
- eIDAS level check at signing time.

> [!IMPORTANT]
> - Should we submit Figma mockups for the new screens ("Signature tracking" and "Documents I signed") before implementing them, or should we implement them first then wait to be labelled with "need-design"?
>
> - **How can we prepare for e-mail notifications during development phase?**

### 4. Administrator's form for certificates and TSA uploading

An administrator configures, for each administrative service:
- the service's X.509 certificate (and its CA chain);
- the matching private key, or, in production, a reference to the key stored in an HSM or a remote signing service?
- the TSA URL and its credentials.

Users never see or download these elements: the server uses them each time a user of the service signs a document.

> [!IMPORTANT]
> The private key is the most sensitive element of the platform. If it is uploaded through this form, it must be stored encrypted, be accessible only to administrators, never be displayed again after upload, and every change must be logged.
>
> **How can we prepare for this during development phase?**

### 5. Translation of then newly added text

 **Crowdin**


