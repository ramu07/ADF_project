# ADF Project – GitHub → ADLS Gen2 via Azure Data Factory

This project demonstrates moving files stored in GitHub (CSV/JSON/SQL) into Azure Data Lake Storage Gen2 using Azure Data Factory (ADF). It covers both public and private GitHub repos and uses Key Vault to secure secrets.

## Architecture
GitHub (raw file URLs or GitHub API) → ADF (Copy Activity, HTTP source) → ADLS Gen2 (Bronze)

## Tech
- Azure Data Factory
- ADLS Gen2 (Hierarchical namespaces)
- Azure Key Vault (secrets)
- (Optional) Service Principal for ADLS access


