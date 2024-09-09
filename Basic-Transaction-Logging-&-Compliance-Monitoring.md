# Saga: Basic Transaction Logging & Compliance Monitoring

## Overview

The **Basic Transaction Logging & Compliance Monitoring** saga ensures that all transactions are recorded for auditing, monitors user behavior for suspicious activities, and notifies users of any regulatory updates. This saga is critical for maintaining compliance and protecting the platform against malicious activities.

## Actions

The following actions are part of this saga:

1. **Basic Transaction Logging:**
   - Record every transaction (buy, sell, deposit, withdrawal) to ensure that the platform is compliant with auditing standards and regulatory requirements.

2. **User Behavior Monitoring:**
   - Monitor user activities such as trading patterns, sudden changes in behavior, or unusual transaction volumes. Flag any suspicious activities for further review.

3. **Regulatory Notifications:**
   - Provide users with updates on new or updated compliance-related regulations, ensuring they are aware of important legal changes that could impact their activities on the platform.

## Domain Events

The following domain events will be published externally for other sagas or services to consume:

- **Transaction Logged:** Indicates that a transaction has been successfully recorded for auditing purposes.
- **Suspicious Activity Detected:** Triggers when unusual user behavior is identified.
- **Regulatory Update Issued:** Notification sent to users regarding a compliance-related update or new regulation.

## Internal Events

The following internal events will be triggered during the execution of the saga:

- **Transaction Recorded:** Confirms that a transaction has been successfully logged in the system.
- **Behavior Flagged:** Internal event that triggers when suspicious behavior is identified for a user.
- **Regulatory Notice Prepared:** Internal event that prepares the necessary information to notify users of regulatory changes.

## Proposed Database Architecture

The following database architecture supports the **Basic Transaction Logging & Compliance Monitoring** saga:

### Tables

1. **Transactions**
   - `Id`: Primary Key
   - `UserId`: Foreign Key to Users table
   - `TransactionType`: Type of transaction (buy, sell, deposit, withdrawal)
   - `Symbol`: Trading symbol (if applicable)
   - `Amount`: Amount of the transaction
   - `Timestamp`: When the transaction occurred
   - `IsFlagged`: Boolean indicating if the transaction is flagged for review
   - `ReviewedBy`: The admin who reviewed the transaction (if applicable)

2. **SuspiciousActivities**
   - `Id`: Primary Key
   - `UserId`: Foreign Key to Users table
   - `ActivityType`: Type of suspicious activity detected
   - `Details`: Description of the suspicious behavior
   - `FlaggedAt`: Timestamp when the activity was flagged
   - `Resolved`: Boolean indicating whether the suspicious activity has been resolved or investigated
   - `ReviewedBy`: The admin who reviewed the flagged activity

3. **RegulatoryUpdates**
   - `Id`: Primary Key
   - `Title`: Title of the regulatory update
   - `Content`: Detailed information about the regulatory change
   - `IssuedAt`: Timestamp when the notification was issued
   - `IsAcknowledged`: Boolean indicating whether the user has acknowledged the update

### Proposed Saga Flow

1. **Transaction Logging:**
   - Every time a transaction is performed (buy, sell, deposit, withdrawal), it is recorded in the `Transactions` table.
   - The **Transaction Recorded** internal event is triggered to confirm the log and trigger potential compliance checks.

2. **Monitoring User Behavior:**
   - The system continuously monitors user behavior and compares it to predefined thresholds for suspicious activities (e.g., large, rapid trades, unusual withdrawal amounts).
   - If an anomaly is detected, the **Behavior Flagged** internal event is triggered, and a record is added to the `SuspiciousActivities` table.

3. **Regulatory Notifications:**
   - Whenever there are new regulatory changes, the compliance team prepares an update.
   - The **Regulatory Notice Prepared** event is triggered, and users are notified through the interface.
   - The notification is logged in the `RegulatoryUpdates` table to ensure that users have acknowledged it.

## Conclusion

The **Basic Transaction Logging & Compliance Monitoring** saga ensures that the platform remains compliant with auditing standards, monitors suspicious activities, and keeps users informed of important regulatory changes. With a strong focus on security and compliance, this saga is critical for protecting both the platform and its users.
