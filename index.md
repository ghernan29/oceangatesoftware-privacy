Privacy Policy — OceanGateSoft
Effective date: May 5, 2026 Last updated: May 5, 2026

OceanGate Software ("we", "us", "our") operates the OceanGateSoft mobile application (the "App"), a logistics and shipping management tool used by authorized cargo company employees. This Privacy Policy explains what information we collect, how we use it, and the rights you have over that information.

By using the App you agree to the practices described in this policy.

1. Who this policy covers
The App is provided to authorized employees of cargo companies that license OceanGateSoft as their internal logistics platform. It is not a consumer-facing product. References to "you" in this policy mean an authenticated employee user of the App (e.g., a driver, dispatcher, or administrator).

End customers of cargo companies (senders, recipients) do not directly use this App. Their information is stored on behalf of our cargo company customers and is governed by those companies' own privacy policies and the contractual data-processing terms we have with them.

2. Information we collect
We collect the following categories of information:

Information you provide directly
Account credentials — email address, name, role (driver / admin / super-admin), and login session tokens
Customer and recipient records — names, addresses, phone numbers, government ID numbers (e.g. cédula, passport), and ID document photos that you enter or import into the App on behalf of your cargo company
Shipment data — invoice numbers, item descriptions, quantities, prices, payment records, pickup/delivery confirmation notes
Captured signatures — digital signature images stored as part of pickup, delivery, and invoice records
Photos — package photos, ID document scans, expense receipts that you choose to upload
Free-text notes — notes added to customer, pickup, delivery, expense, or claim records
Information collected automatically
Device location (GPS) — collected only when you explicitly tap a Navigate button or capture a customer's location during pickup. Location is not tracked in the background and is not collected continuously
Device information — operating system version, app version, screen size, and crash diagnostics necessary for support and bug fixes
Usage logs — basic action logs (e.g., "user X created invoice Y at time Z") used for audit, sync conflict resolution, and tenant-level billing
IP address — captured by our backend when the App syncs with our servers; used for security monitoring and rate limiting
Information we do NOT collect
We do not collect background location
We do not collect contacts, calendar, microphone audio, or messages from your device
We do not use third-party advertising SDKs or trackers
We do not sell your information
3. How we use information
We use the information we collect to:

Provide the service — render the App, store and sync your records across devices, deliver push notifications about assigned pickups
Authenticate you — log you in, keep you logged in across sessions, and enforce role-based access (e.g., drivers see only their own pickups by default)
Sync data across devices — replicate records between your phone, the web admin, and our cloud backend so multiple devices stay consistent
Provide navigation — when you tap a Navigate button, we hand off the destination address and (if available) GPS coordinates to your chosen mapping app (Google Maps, Waze, Apple Maps, or Magic Earth). We do not see what route you take or whether you arrive
Respond to support requests — diagnose issues you report, restore accidentally-deleted records, and assist with onboarding
Comply with legal obligations — respond to lawful requests, enforce our terms of service, and prevent fraud
We do not use your information for advertising, marketing to third parties, or any purpose unrelated to operating the cargo logistics service.

4. How we store and protect information
All cloud data is stored on Supabase (Postgres database hosted on AWS infrastructure) in the United States
Data is encrypted in transit (TLS) and at rest
Each cargo company is a separate tenant — Row-Level Security (RLS) policies prevent any user of one tenant from reading or modifying data belonging to another tenant
Local copies of data are stored on your device (IndexedDB) so the App works offline; this local copy is removed when you uninstall the App or clear app storage
Production access to the database is restricted to authorized OceanGate Software engineers under a confidentiality agreement
Backups are encrypted and retained for up to 30 days
No system is perfectly secure. While we apply industry-standard safeguards, we cannot guarantee absolute security.

5. Sharing of information
We share information only in the following limited circumstances:

Within your tenant — by design, an admin in your cargo company can see records created by drivers in the same company. This is the basic operating model of the App
With service providers — Supabase (database & auth), Google Cloud (push notifications via FCM if enabled), and the mapping app you choose to launch. These providers are bound by their own privacy and security commitments
With law enforcement — if compelled by a valid subpoena, court order, or other binding legal process
In a business transfer — if OceanGate Software is acquired or merges with another company, your information may transfer to the successor entity, which would remain bound by the terms of this policy
We do not sell, rent, or trade information to third parties.

6. Your rights
Depending on your jurisdiction, you may have the right to:

Access — request a copy of the information we hold about you
Correction — ask us to update inaccurate information
Deletion — ask us to delete your information (subject to retention requirements imposed on our cargo company customers, e.g., tax/audit law)
Withdraw consent — for any processing based on consent
Object — to processing of your information for legitimate-interest grounds
To exercise these rights, email us at the address below. We respond within 30 days.

If you are an end customer of one of our cargo company tenants (a sender or recipient whose data was entered by a driver or admin), please direct deletion or correction requests to the cargo company you shipped with in the first instance — we are a data processor for them and act on their authorized instructions.

7. Data retention
Active records — retained for as long as your tenant maintains an active account
Soft-deleted records — when you delete a record, it is marked as deleted in our database but retained for up to 90 days to allow recovery from accidental deletion and to propagate the deletion across all sync devices. After that period, it may be physically purged
Backups — encrypted backups are retained for up to 30 days
Audit logs — retained for up to 2 years for security investigations and compliance
Account deletion — when a tenant terminates service, all active records are exported (on request) and then physically deleted from our production systems within 60 days
8. Children
The App is not directed to children under 13 (or under 16 in jurisdictions where that is the applicable age) and we do not knowingly collect their information. If you believe a child has provided information through the App, contact us and we will delete it.

9. International transfers
We are based in the United States and store data on US infrastructure. If you access the App from outside the US, your information will be transferred to and processed in the US, which may have data-protection laws different from those in your country. By using the App you consent to this transfer.

10. Changes to this policy
We may update this policy from time to time. Material changes will be communicated to you within the App and/or via email. The "Last updated" date at the top reflects the most recent revision. Continued use of the App after a change means you accept the updated policy.

11. Contact
For privacy questions or to exercise your rights, contact:

OceanGate Software Email: info@luminexlines.com Mailing address: Bronx, New York, United States

This policy is provided in English. A Spanish translation is available on request.
