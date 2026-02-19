Real-Time Metals Market Data Automation and Analytics Platform
Enterprise Architecture and Implementation Documentation

Built on Microsoft Fabric and Power BI Direct Lake

1. Executive Summary

This document presents the design and implementation of a real-time commodity pricing analytics platform developed using Microsoft Fabric and Power BI Direct Lake architecture. The system automates the ingestion of live market data through REST APIs, performs structured warehouse storage, applies dynamic semantic transformations, and delivers continuously updating business intelligence insights through Power BI Service.

The platform eliminates traditional batch refresh dependencies by leveraging Direct Lake connectivity, thereby enabling near real-time analytical reporting with minimal latency.

2. Business Objective

The primary objective of this initiative was to architect a scalable and automated analytics solution capable of:

• Continuously ingesting live commodity price data
• Maintaining ingestion stability through schema optimization
• Normalizing time-based data dynamically
• Performing real-time variance and trend analytics
• Delivering interactive reporting without scheduled refresh cycles

This solution was designed to replicate enterprise-grade real-time financial analytics systems.

3. Data Source Selection and API Integration Strategy

Following evaluation of multiple commodity data providers, a REST API service was selected that exposes real-time pricing endpoints for individual commodity symbols. The API returns price values accompanied by ISO 8601 UTC timestamps.

Due to the API’s single-symbol endpoint structure, ingestion architecture was designed to process each commodity independently, including:

Gold (XAU)
Silver (XAG)
Platinum (XPT)
Copper (HG)

<img width="1447" height="329" alt="image" src="https://github.com/user-attachments/assets/094cd8ac-4998-4306-97c3-a826f586e694" />


This modular integration approach ensured execution stability, traceability, and scalability.

4. Microsoft Fabric Pipeline Architecture

Data ingestion was orchestrated through Microsoft Fabric Data Pipelines utilizing REST connectors. Individual pipeline activities were configured for each commodity endpoint, including authorization management and response handling.

<img width="1371" height="555" alt="image" src="https://github.com/user-attachments/assets/46dbd664-c77b-4290-881a-be83e273ae3c" />

Initial pagination enforcement constraints within Fabric were resolved through connector configuration optimization, enabling consistent single-response API execution.

The pipeline design prioritized reliability, operational transparency, and fault isolation.

<img width="1773" height="509" alt="image" src="https://github.com/user-attachments/assets/af25e161-8333-4299-8077-679b67a8243e" />


5. Warehouse Schema Design and Type Compatibility Engineering

Initial warehouse schema implementations utilized DECIMAL and DATETIME2 data types, resulting in ingestion failures caused by internal Parquet staging incompatibilities.

Microsoft Fabric stages REST data in Parquet format using:

• DOUBLE for numeric values
• UTF8 string encoding for timestamps

To align with staging requirements, the ingestion schema was re-engineered to utilize FLOAT and VARCHAR types.

<img width="1816" height="746" alt="image" src="https://github.com/user-attachments/assets/c7acadf4-9a5c-42ce-9b87-94463e23d690" />


This ingestion-first schema strategy eliminated type conversion errors and ensured uninterrupted pipeline execution.

6. Raw Data Preservation and Transformation Layer Strategy

Rather than performing transformations during ingestion, raw data was preserved within the warehouse landing table. This design decision reflects industry best practices wherein ingestion stability is prioritized and transformations are applied at the semantic layer.

This approach enables schema flexibility, transformation traceability, and operational robustness.

7. Time Standardization and Dynamic Normalization

API timestamps are delivered in ISO 8601 UTC format:

YYYY-MM-DDTHH:MM:SSZ

Semantic transformation logic was implemented to dynamically derive:

• Clean date values
• Clean time values
• Local IST time (UTC + 5:30)

<img width="566" height="397" alt="image" src="https://github.com/user-attachments/assets/31ba2e94-6af4-40ff-ac2e-d072f34fbfbc" />


These transformations were executed through DAX measures, ensuring automatic propagation to new data without batch updates or warehouse modifications.

8. Direct Lake Semantic Model Architecture

To eliminate traditional refresh bottlenecks, a Direct Lake semantic model was implemented directly over the Fabric Warehouse.

This architecture enables Power BI to query OneLake storage directly, providing:

• Near real-time data visibility
• No dataset import or refresh dependency
• High-performance query execution

<img width="1787" height="744" alt="image" src="https://github.com/user-attachments/assets/75379704-f1ee-4a27-b24c-a743426d4317" />


This model reflects Microsoft’s recommended real-time analytics architecture.

9. Real-Time Analytical Measure Engineering

Advanced DAX logic was implemented to derive:

• Latest market price per commodity
• Second most recent (previous tick) price

<img width="1723" height="613" alt="image" src="https://github.com/user-attachments/assets/de857e67-cd19-4d9a-89ca-7768d7ba18fd" />

A TOPN-based retrieval pattern was utilized to ensure precise time-ordered evaluation, accommodating string-based timestamp storage.

This methodology ensures consistent trend analysis accuracy.

<img width="1730" height="629" alt="image" src="https://github.com/user-attachments/assets/9e6ecb29-5375-4166-9be1-64f0ff7b94a1" />

10. Trend Detection and Visual Signaling

Variance detection logic was developed to compare current and previous pricing states. Directional trend indicators were implemented using symbolic notation and conditional formatting.

This enables immediate visual recognition of price movement dynamics within the reporting interface.

<img width="1278" height="653" alt="image" src="https://github.com/user-attachments/assets/d5ec8191-ea0e-4b69-9b68-da83d42ecbe7" />


11. Temporal Intelligence Modeling

Additional semantic measures were constructed to derive:

• Calendar year values
• Month short names
• Month full names

These were generated directly from normalized date values without modifying warehouse structures, preserving ingestion simplicity.

12. Power BI Service Reporting Architecture

The final analytical layer was implemented within Power BI Service using Direct Lake connectivity.

The reporting solution includes:

• Live KPI dashboards
• Time-series trend visualizations
• Comparative pie distributions
• Transaction-level data tables
• Conditional variance indicators
• Temporal slicing controls
• Bookmark-driven navigation for commodity segmentation

<img width="1236" height="729" alt="image" src="https://github.com/user-attachments/assets/84c04a0f-d08a-4a6a-bb0a-d05548a854b5" />
<img width="1244" height="709" alt="image" src="https://github.com/user-attachments/assets/48ca0962-47d7-486d-8b42-26f9bd131571" />
<img width="1296" height="719" alt="image" src="https://github.com/user-attachments/assets/2b840e54-0bf3-4fc3-b739-27e19f8e005c" />

This design provides both high-level insight and detailed analytical drill-down.

13. System Performance and Real-Time Validation

Pipeline execution intervals were configured at approximately five to ten minutes.

Empirical observation confirmed:

• Successful continuous ingestion
• Immediate warehouse updates
• Automatic semantic model reflection
• Live report visual refresh without user intervention

<img width="1129" height="727" alt="image" src="https://github.com/user-attachments/assets/a8ad5cde-1efe-40b8-8436-756a92dbf10c" />
<img width="725" height="96" alt="image" src="https://github.com/user-attachments/assets/d851646b-ed56-4e16-b30f-97e7b5a8458a" />

Latency was limited to pipeline execution duration and OneLake metadata propagation.

14. Technical Challenges and Resolution Summary

Key challenges addressed during implementation included:

• REST connector pagination enforcement
• Parquet-to-warehouse datatype mismatches
• Direct Lake view fallback behavior
• String timestamp ordering logic
• Conditional formatting integration

Each issue was resolved through architectural refactoring aligned with platform constraints.

15. Architectural Outcomes

The final solution delivers:

• Fully automated live data ingestion
• Ingestion-stable warehouse architecture
• Real-time semantic modeling
• Dynamic transformation logic
• Performance-optimized reporting
• Enterprise-grade analytics behavior

This platform mirrors modern real-time financial intelligence systems deployed in production environments.

16. Conclusion

This implementation successfully demonstrates the design of a scalable real-time analytics platform integrating Microsoft Fabric ingestion pipelines, optimized warehouse modeling, Direct Lake semantic architecture, and advanced Power BI analytical reporting.

The solution exemplifies enterprise-level data engineering and business intelligence practices.
