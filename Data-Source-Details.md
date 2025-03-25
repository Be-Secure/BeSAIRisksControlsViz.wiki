# Data Source Details

## Source Data.xlsx

* **File Location:** Root of the repository.
* **Sheet Name:** "Mapping"

## Column Headers (Case-Sensitive)

* **Domain:** The high-level AI governance domain.
* **Master:** Unique identifier for the master control.
* **Topic:** Specific topic within the domain.
* **Control Statement:** Description of the control.
* **ISO42001, ISO27001, ISO27701, EU AI ACT, NIST RMF, SOC2:** Columns representing governance standards.
    * Values in these columns indicate the presence of a mapping.
    * Empty cells indicate no mapping.

## Data Relationships

* Each row represents a mapping between a Master Control and governance standards.
* Filtering options are generated from the unique values in the Domain, Topic, and Standards columns.