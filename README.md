# NetBackup Primary Server Migration – Virtual Appliance to RHEL

## Project Overview

This repository documents the learning and technical concepts involved in migrating a Veritas NetBackup Primary Server from a Virtual Appliance (VA) to a Red Hat Enterprise Linux (RHEL) server.

The migration was undertaken during my internship at MillenniumIT ESP (MIT), involving the use of **NBServerMigrator 2.6**.

The process involved reviewing the existing environment, preparing the target server, performing prerequisite checks, transferring the required NetBackup data and configuration, and validating the environment after migration.

## Migration Overview

The migration involved the following major stages:

1. **Source Environment Review** – Reviewing the existing NetBackup Virtual Appliance running version 10.5.0.1.
2. **Target Server Preparation** – Preparing the RHEL server with the required hostname, DNS, IP configuration, and NetBackup installation.
3. **Prerequisite Checks** – Using NBServerMigrator 2.6 to validate hostname matching, version compatibility, and NetBackup configuration.
4. **Pre-Migration Backup** – Performing a backup of the NetBackup catalog before migration.
5. **Migration Execution** – Performing the initial data transfer and certificate migration.
6. **Cutover** – Executing the overwrite phase and transferring the NetBackup configuration database during the planned downtime window.
7. **Post-Migration Validation** – Checking certificates, licenses, policies, storage, and communication between NetBackup servers and clients.

## Migration Workflow

The following diagram illustrates the overall migration workflow.

![NetBackup Primary Server Migration Workflow](images/migration-flow.jpeg)

## Key Technologies and Concepts

- Veritas NetBackup 10.5.0.1
- NetBackup Virtual Appliance
- Red Hat Enterprise Linux (RHEL)
- NBServerMigrator 2.6
- NetBackup Enterprise Media Management (EMM)
- NetBackup certificates and certificate migration
- Backup policies
