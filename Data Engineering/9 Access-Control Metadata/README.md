# Access-Control Metadata

### What is it?
Access-control metadata describes which users, groups, or organizations are permitted to access a document.

### Human analogy
In a company:

- HR employees can access approved employee records.
- Finance employees can access authorized financial reports.
- Employees can access public company policies.
- Customers can access their own authorized records.

An AI assistant must respect the same permissions.

### Example 1 — Role-based access control
The notebook stores allowed roles for each document and filters the documents visible to a user's role.

### Example 2 — Tenant-based filtering
The notebook associates documents with tenants and returns only documents belonging to the current tenant.

### Example 3 — Combine tenant and role permissions
The notebook requires both matching tenant membership and an overlapping permitted role before a document is authorized.

### Production RAG architecture

![Production RAG architecture](./Production%20RAG%20Architecture.png)

### Important engineering principles

- Obtain identity from trusted authentication infrastructure.
- Apply permissions during retrieval.
- Propagate document permissions to chunks.
- Update permissions when access changes.
- Keep caches scoped to authorized users.
- Deny access when required permission data is missing.

**Remember:** The model should receive only the information that the requesting user is authorized to access.