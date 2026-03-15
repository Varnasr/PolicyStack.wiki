# Methodology

## Data Collection

1. **Identify schemes** from Union Budget documents and ministry websites
2. **Extract metadata** -- name, ministry, sector, launch year, target beneficiaries
3. **Collect budget data** -- allocation and expenditure from budget documents
4. **Track implementation** -- coverage and outcome indicators from ministry dashboards

## Data Schema

Each scheme record includes:
- Scheme name and unique identifier
- Parent ministry and department
- Sector tags (health, education, rural development, etc.)
- Budget allocation by fiscal year
- Expenditure by fiscal year (where available)
- Beneficiary counts (where available)
- Source URLs for verification

## Quality Standards

- All data points must have a source URL
- Budget figures are in INR crores unless otherwise noted
- Fiscal years follow Indian convention (April-March)
- Data is reviewed against at least two sources where possible
