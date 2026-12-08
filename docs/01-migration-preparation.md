# NetBackup Primary Server Migration – Preparation

## 1. Introduction

Migrating a NetBackup Primary Server from a Virtual Appliance to a RHEL-based server requires careful preparation before the actual migration begins.

The preparation phase focuses on reviewing the existing environment, preparing the target server, checking migration prerequisites, and ensuring that a catalog backup is available.

The migration process in this project used **NBServerMigrator 2.6**.

## 2. Source Environment Review

The existing environment consisted of a NetBackup Virtual Appliance running:

- **NetBackup Version:** 10.5.0.1
- **Server Role:** Primary Server
- **Source Platform:** NetBackup Virtual Appliance

Reviewing the source environment is important to understand the existing NetBackup configuration and identify the information required for migration.

## 3. Target Server Preparation

The target environment was prepared using Red Hat Enterprise Linux (RHEL).

The preparation activities included:

- Configuring the target hostname.
- Setting up DNS configuration.
- Configuring the target IP address.
- Installing the NetBackup Primary Server software.

The target server must be prepared in accordance with the migration requirements before the migration process begins.

## 4. NBServerMigrator Prerequisite Checks

NBServerMigrator 2.6 was used to perform prerequisite checks before proceeding with the migration.

The checks included:

### 4.1 Hostname Matching

The hostname configuration of the source and target environments was checked to ensure that it met the migration requirements.

### 4.2 Version Compatibility

The NetBackup versions were checked to confirm compatibility with the migration process.

### 4.3 EMM and SERVER Configuration

The Enterprise Media Manager (EMM) configuration and NetBackup SERVER configuration were verified.

These checks help identify configuration issues that could affect the migration.

## 5. Pre-Migration Catalog Backup

A NetBackup catalog backup was performed before the migration.

The NetBackup catalog contains important information used to manage and track the backup environment. Protecting this information before migration is an important preparation step.

Having a pre-migration catalog backup provides a recovery reference if problems occur during the migration process.

## 6. Key Learning Areas

This preparation phase provided exposure to:

- Differences between Virtual Appliance and RHEL-based NetBackup deployments.
- Preparing a target server for migration.
- Hostname and DNS requirements.
- NetBackup version compatibility.
- The role of EMM and SERVER configuration.
- The importance of protecting the NetBackup catalog before migration.

## 7. Summary

Successful Primary Server migration depends on proper preparation. Reviewing the source environment, preparing the target RHEL server, validating prerequisites using NBServerMigrator, and performing a catalog backup help establish the foundation for the migration process.
