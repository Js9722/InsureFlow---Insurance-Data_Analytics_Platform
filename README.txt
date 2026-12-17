INSUREFLOW PROJECT DOCUMENTATION PACK

Included:
01_InsureFlow_BRD.docx - business requirements, objectives, scope, stakeholders, KPIs, business rules, risks and acceptance.
02_InsureFlow_FRD.docx - functional modules, data model, validations, layer behaviour, interfaces, errors and functional tests.
03_InsureFlow_Technical_Stack.docx - technology choices, architecture, AWS/Fabric resources, security, reliability and cost controls.
04_InsureFlow_Project_Handbook.docx - project conditions, dataset semantics, KPI caveats, quality policy, release gates and open decisions.
Requirements_Traceability.csv - requirement-to-component verification mapping.

Baseline: standard 72,600 clean records, six entities, two-year historical window (17-Dec-2024 to 17-Dec-2026), target Parquet/Snappy, AWS + Fabric + Python + SQL + Power BI.

Important format note: the previously generated starter dataset package was prepared in an environment without a Parquet engine. Its current starter outputs are CSV staging files with a generator/conversion script. Install pyarrow and run the generator/converter to create genuine Parquet before uploading to S3.

This is a synthetic-data portfolio project, not a production insurance core system.
