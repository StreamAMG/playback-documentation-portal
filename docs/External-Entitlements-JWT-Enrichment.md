# External Entitlements via JWT Enrichment (Fusion)

The Playback Service can connect with **Fusion** login using JSON Web Tokens (JWT).  
This allows you to tell StreamAMG who a viewer is *and* what they’re entitled to watch — directly within the Fusion token.

There are two types of integrations:

- **Full External Entitlement Management** → You handle all JWT and key management with JWKS.
- **Fusion with JWT Enrichment** → Viewers sign in with Fusion, and entitlement data is included in the Fusion token.

This guide explains **Fusion with JWT Enrichment**.

---

## What “Fusion with JWT Enrichment” Means

In this mode, viewers **sign in with Fusion** and the Fusion token includes extra fields (called *claims*) that show what each user can access.

StreamAMG then checks these claims to decide if a viewer is entitled to play a piece of content.

**You manage authentication — we handle entitlement validation.**

---

## 1. Extend Your Playback Service Configuration

We’ll configure your Playback Service to look inside your JWTs for entitlement data.  
You can customise which claim names are used — so it fits your own system.

**Example configuration:**
```json
"entitlements": {
  "defaultEntryEntitlement": ["*"],
  "jwtClaims": ["roles", "scope", "permissions", "entitlements"]
}
```

**How it works:**
- The `jwtClaims` list tells Playback which JWT fields to check for entitlements.  
- Example: If your JWT includes `"roles": ["premium"]`, Playback can allow premium content.  
- The `defaultEntryEntitlement` defines what happens if no specific claim is found.

**Tip:** Use clear claim names like `roles`, `permissions`, or `entitlements` — whatever fits your system best.

---

## 2. Include Entitlement Claims in Your JWT

Fusion should issue JWTs that include entitlement fields.  
Here’s an example of what that might look like:

```json
{
  "iss": "https://your-auth-server/",
  "sub": "user_id",
  "aud": "streamamg",
  "iat": 1729508820,
  "exp": 1729514220,
  "roles": ["premium", "subscriber"]
}
```

**Explanation:**
- The standard JWT fields (`iss`, `sub`, `aud`, `exp`) identify the user and token validity.  
- The `roles` claim lists what the user has access to — in this example, both “premium” and “subscriber” content.

Think of `roles` or `entitlements` as digital “access passes” included in the user’s login token.

---

## 3. How Playback Validates Entitlements

- When a JWT is received, Playback looks for the configured `jwtClaims` fields.  
- If a match is found (e.g., the user’s `role` matches the required content level), playback is allowed.  
- If no valid entitlements are found in the configured claims, Playback **falls back** to Fusion entitlements.

---

## FAQs

### 🔸 What’s the difference between JWKS and Fusion with JWT enrichment?

| Mode | Who manages what | Pros | Considerations |
|------|------------------|------|----------------|
| **Full** | You issue tokens and manage signing keys | Complete control and flexibility | Requires full key management setup |
| **Fusion with JWT enrichment** | Fusion issues the token and entitlement claims are added to it | Easier setup and integration | Limited to claims within the Fusion JWT |

---

### 🔸 Can I use both JWKS and Fusion with JWT enrichment at the same time?
No — these are two separate approaches. Choose one based on your security and integration needs.

---

### 🔸 How do I decide which claims to use for entitlement checks?
For Fusion with JWT enrichment, configure `jwtClaims` to match your JWT field names (e.g., `roles`, `entitlements`, `permissions`).  
This tells Playback exactly where to look for access information.

---

## Summary

| You Do | StreamAMG Does |
|---------|----------------|
| Add entitlement data to your JWTs | Read and validate the claims you specify |
| Manage Fusion login and user sessions | Enforce access rules during playback |
| Define which roles/permissions grant access | Fall back to Fusion entitlements if no claim entitlements are found |

---

**Outcome:**  
Once configured, users can log in through Fusion, and Playback automatically knows what they’re allowed to watch.
