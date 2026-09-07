# GCP Challenge Lab: Create a Secure Data Lake on Cloud Storage using Dataplex

A complete walkthrough, survival guide, and command-line reference for solving the Dataplex Challenge Lab without getting tripped up by deprecated Data Catalog APIs and UI migrations.

---

## 📊 Lab Sanity Scorecard: 5.5 / 10 ("Deprecated Trap")

| Category | Score | Notes |
|---|:---:|---|
| **Concept Relevance** | **8.5/10** | Enterprise data mesh, asset zoning, and governance tagging are foundational Cloud Data Engineer competencies. |
| **Instruction Accuracy** | **3.0/10** | Lab text demands `gcloud data-catalog` write operations, which GCP rejects with `INVALID_ARGUMENT: Project is not allowed to perform write operations due to Data Catalog deprecation`. |
| **Console/UI Stability** | **4.5/10** | Forced redirection to "Knowledge Catalog" and "Aspect Types" breaks the visual steps expected by the grading script. |
| **Timer Fairness** | **6.0/10** | Dataplex discovery crawls and asset indexing take several minutes to reflect in search filters, eating into a strict countdown. |

> **Verdict:** A classic challenge lab suffering from upstream GCP feature deprecation. Completing this lab requires bypassing the obsolete CLI commands and bridging the gap between legacy Data Catalog syntax and modern Dataplex commands.

---

## 🏗 High-Level Architecture

```text
+-------------------------------------------------------------------------------+
|                                Dataplex Mesh                                  |
|                                                                               |
|  Lake: customer-lake (us-west1)                                              |
|   └── Zone: public-zone (Raw Zone, Metadata Discovery Enabled)                |
|        └── Asset: customer-details-dataset                                    |
|             └── Attached GCS Bucket: gs://<PROJECT_ID>-bucket                |
+---------------------------------------+---------------------------------------+
                                        |
                                        v (Governance & Metadata)
+-------------------------------------------------------------------------------+
|                       Knowledge Catalog / Tag Templates                       |
|                                                                               |
|  Entry Group: custom-entry-group                                              |
|  Tag Template / Aspect: Customer Data Tag Template                            |
|   ├── Field: Data Owner (String) -> "Your Name"                               |
|   └── Field: PII Data (Enum)     -> "Yes"                                     |
+-------------------------------------------------------------------------------+

🛠 Step-by-Step Command Playbook
Step 0: Set Environment Variables
Bash
export PROJECT_ID=$(gcloud config get-value project)
export REGION="us-west1"
export ZONE="us-west1-b"
export BUCKET_NAME="${PROJECT_ID}-bucket"
export LAKE="customer-lake"
export DATAPLEX_ZONE="public-zone"
Task 1: Create the Cloud Storage Bucket & Link Asset
Bash
# 1. Create the regional storage bucket
gcloud storage buckets create gs://$BUCKET_NAME --location=$REGION

# 2. Attach the bucket as an asset to public-zone
gcloud dataplex assets create customer-details-dataset \
    --location=$REGION \
    --lake=$LAKE \
    --zone=$DATAPLEX_ZONE \
    --display-name="Customer Details Dataset" \
    --resource-type=STORAGE_BUCKET \
    --resource-name=projects/$PROJECT_ID/buckets/$BUCKET_NAME
Task 2: Create Lake and Zone (If Not Pre-provisioned)
If not completed via script or console:

Lake Display Name: Customer-Lake

Zone Display Name: Public-Zone (Type: Raw, Discovery: Enabled)

Labels: domain_type = source_data

Task 3: Create Entry Group (Dataplex CLI)
Using the legacy gcloud data-catalog command fails due to deprecation. Use gcloud dataplex:

Bash
gcloud dataplex entry-groups create custom-entry-group \
    --location=$REGION \
    --display-name="Custom entry group" \
    --description="Custom entry group for challenge lab"
Task 4: Create Tag Template & Attach Tag
1. Create the Tag Template / Aspect Type via UI
Because API write operations for Data Catalog are restricted:

Open Knowledge Catalog -> Metadata types (or Aspect types).

Click + Create:

Display Name: Customer Data Tag Template

ID: customer_data_tag_template

Location: us-west1

Add Fields:

data_owner | Display: Data Owner | Type: Text

pii_data | Display: PII Data | Type: Enum (Values: Yes, No)

Click Create.

2. Attach the Tag to the Storage Bucket Entry
In the console, go to Manage lakes -> Manage -> customer-lake -> public-zone.

Click on the asset customer-details-dataset -> open the external bucket link or search for it directly under Discover -> Search.

Click Add Aspect (or Attach Tag):

Template: Customer Data Tag Template

Data Owner: Your Name

PII Data: Yes

Click Save.

3. Search to Trigger Verification
Navigate to Search under Discover.

Filter by Aspect/Tag: Customer Data Tag Template.

Verify your bucket appears in the result list.
