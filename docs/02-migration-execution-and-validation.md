# NetBackup Primary Server Migration – Execution and Validation

## 1. Introduction

After completing the preparation and prerequisite checks, the migration process proceeds with data transfer, cutover, and post-migration verification.

The migration was performed using NBServerMigrator 2.6, following a two-day workflow.

## 2. Day 1 – Migration Activities

The first day focused on preparing and transferring the required data from the source Virtual Appliance to the target RHEL server.

The activities included:

### 2.1 Deploying NBServerMigrator

The NBServerMigrator 2.6 tool was deployed to support the migration process.

### 2.2 Pre-Migration Report

A pre-migration report was generated to identify potential issues and verify the migration readiness of the environment.

Any reported issues were reviewed and addressed before proceeding.

### 2.3 Data Transfer

Once the pre-migration checks were completed, the data transfer from the source server to the target server was initiated.

### 2.4 Certificate Migration

Certificate migration was also performed using the `vxmigrate` utility.

Certificates are important for secure communication between NetBackup components. Their migration and subsequent verification are therefore important parts of the process.

### 2.5 Staging Complete

The first day's activities concluded after completing the required staging and data transfer operations.

## 3. Day 2 – Cutover

The second day involved the final migration activities during the planned downtime window.

The main activities included:

- Executing the overwrite phase.
- Transferring the NetBackup configuration database.
- Completing the Primary Server migration to the target RHEL environment.

The cutover phase is particularly important because it involves completing the transition from the original Virtual Appliance to the new server environment.

## 4. Post-Migration Activities

After completing the migration, several activities were required to prepare the new environment for normal operation.

### 4.1 Certificate Regeneration

Certificates were regenerated as part of the post-migration process to support secure communication within the migrated environment.

### 4.2 License Key Regeneration

License keys were regenerated following the migration.

### 4.3 Communication Verification

Communication between NetBackup components was checked, including:

- Primary Server communication.
- Media Server communication.
- Client communication.

This helps verify that the relevant components can communicate with the migrated Primary Server.

### 4.4 Policy and SLP Activation

Backup policies and Storage Lifecycle Policies (SLPs) were activated following migration.

These configurations are important for ensuring that the backup environment can resume its intended operations.

### 4.5 Post-Migration Report

A post-migration report was generated to review the migration result and identify any remaining issues requiring attention.

## 5. Migration Validation

The final stage involved checking the migrated environment to ensure that the required NetBackup components and configurations were functioning correctly.

The validation areas included:

| Area | What was verified |
|---|---|
| Certificates | Certificate status and secure communication |
| Policies | Availability and activation of backup policies |
| Storage | Availability of configured storage |
| Server communication | Communication between Primary Server and Media Servers |
| Client communication | Connectivity between NetBackup clients and the Primary Server |
| SLPs | Activation of Storage Lifecycle Policies |
| Migration report | Results of post-migration checks |

These checks help confirm that the migrated environment is ready for its intended backup operations.

## 6. Key Learning Outcomes

This migration provided practical exposure to several important NetBackup administration concepts:

- Using NBServerMigrator 2.6 for Primary Server migration.
- Understanding the difference between staging and cutover activities.
- Performing data and configuration database transfers.
- Understanding the role of `vxmigrate` in certificate migration.
- Regenerating certificates and license keys after migration.
- Verifying communication between NetBackup components.
- Checking policies, storage, and Storage Lifecycle Policies after migration.
- Understanding why post-migration validation is essential.

## 7. Summary

Migrating a NetBackup Primary Server from a Virtual Appliance to RHEL involves more than transferring data. It requires preparation, prerequisite validation, certificate handling, configuration migration, and careful post-migration checks.

This project helped develop an understanding of the migration lifecycle and the importance of validating the backup environment before considering the migration complete.
