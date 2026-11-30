# Security Specification (Firestore Rules)

## 1. Data Invariants
1. Public schedule visibility (`/workers`, `/weeks`, `/appConfig/shifts`) contains zero PII (`phone` and `email` are strictly isolated in `/workerContacts` and `/userProfiles`).
2. All writes to schedule data (`/workers`, `/weeks`, `/workerContacts`, `/appConfig/shifts`) require an authenticated, email-verified user who is either the Admin or listed in `/editors/{uid}`.
3. Users cannot self-assign `admin` or `editor` privileges (`/admins` and `/editors` can only be modified by an existing verified Admin).
4. Every document ID must satisfy `^[a-zA-Z0-9_-]+$` (`<= 128` chars), and every string and list must enforce strict length/type/key bounds.
5. `updatedAt` and `createdAt` timestamps must match `request.time`, and `updatedByUid` must match `request.auth.uid`.

## 2. Adversarial Payloads Checked ("Dirty Dozen")
1. Unauthenticated write to `/workers/w1` -> `PERMISSION_DENIED`
2. Unverified email write to `/weeks/2026-W44` (`email_verified == false`) -> `PERMISSION_DENIED`
3. Signed-in non-editor user write to `/workers/w1` -> `PERMISSION_DENIED`
4. Non-admin trying to self-grant `/editors/{uid}` -> `PERMISSION_DENIED`
5. Non-admin trying to self-grant `/admins/{uid}` -> `PERMISSION_DENIED`
6. Unauthenticated read of `/workerContacts/w1` (PII leak test) -> `PERMISSION_DENIED`
7. Non-admin user reading another user's `/userProfiles/{otherUid}` -> `PERMISSION_DENIED`
8. Shadow field injection (`extraAdminField: true`) on `/workers/w1` -> `PERMISSION_DENIED`
9. Oversized ID (`1500` chars) or invalid characters (`../hack`) in `{workerId}` -> `PERMISSION_DENIED`
10. Spoofed `updatedByUid` (`"other_uid"`) on `/weeks/2026-W44` -> `PERMISSION_DENIED`
11. Client-spoofed `updatedAt` timestamp (`!= request.time`) -> `PERMISSION_DENIED`
12. Unbounded list (>30 entries) or invalid role (`"SUPERADMIN"`) on `/workers` or `/weeks` -> `PERMISSION_DENIED`
