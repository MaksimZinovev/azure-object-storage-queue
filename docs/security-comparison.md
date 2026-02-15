# Security comparison (Blob vs Cosmos)

## The question your architect will ask
“Can we lock it down and audit it properly?”

Answer: **Yes** for both. The difference is how much configuration complexity you take on.

## Shared capabilities
Both can support:
- Entra ID (Azure AD) authentication
- Role-based access control
- Encryption at rest + in transit
- Private endpoints / network isolation
- Audit logging patterns in Azure

## Blob: recommended security posture for this mock

### Strong defaults
- Disable public container access
- Use Managed Identity from the mock service
- RBAC: service can write; humans can read (or read-only)
- Private endpoint/firewall rules if your org requires “no public network”
- Enable soft delete + versioning for investigations + accidental deletions

### Human access patterns
- Prefer Storage Explorer with Entra auth (no sharing tokens)
- If sharing is needed: use short-lived, least-privilege **user delegation SAS**

### Risks to manage
- Don’t use long-lived SAS
- Avoid account keys in code

## Cosmos: recommended security posture (if you choose it)
- Prefer Entra ID auth where possible; minimize key use
- Private endpoints
- CMK if compliance requires it
- Carefully choose partition key and indexing to avoid surprises

## Verdict for your use case
Blob is usually **easier to secure correctly** because your access model is naturally “files in a vault”:
- service writes
- humans occasionally read
- history is a prefix list
