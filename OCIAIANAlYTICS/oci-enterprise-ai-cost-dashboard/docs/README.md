# OCI Deployment Notes

## Object Storage
- Use `/Users/denn/Kaggle/OCIAIANAlYTICS/oci-enterprise-ai-cost-dashboard/deploy/oci_object_storage_upload.sh` as the starting template.
- Export `OCI_COMPARTMENT_ID`, `OCI_BUCKET_NAME`, and optionally `OCI_NAMESPACE` before running.

## Oracle Relational Layer
- Apply `/Users/denn/Kaggle/OCIAIANAlYTICS/oci-enterprise-ai-cost-dashboard/sql/oracle_star_schema.sql` in Oracle Database / ADW.
- Load the generated CSVs from `/Users/denn/Kaggle/OCIAIANAlYTICS/oci-enterprise-ai-cost-dashboard/data/curated/` into matching dimension and fact tables.

## Oracle Analytics / Low-cost OCI-first profile
- Full Oracle Analytics profile:
  - import curated tables into Oracle Analytics datasets or Oracle DB-backed semantic models
  - rebuild workbook pages to match the local static dashboard
- Low-cost OCI-first profile:
  - keep the relational and Object Storage layers in OCI
  - use the local static dashboard until Oracle Analytics Cloud is available
