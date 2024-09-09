# Saga: Position Overview & Reporting

## Overview

The **Position Overview & Reporting** saga is responsible for providing detailed reports on current positions, historical trading performance, and notifications of key metrics. This saga also generates specific reports for agents and the central group, offering insights into both individual clients and aggregated data across agents.

## Actions

### 1. **Position Overview Report**
   - Generates a report summarizing all currently open positions and their statuses (e.g., active, pending closure).

### 2. **Trading History Report**
   - Provides a summary of all past trades, including profits, losses, and dates of each trade.

### 3. **Notification of Key Metrics**
   - Sends notifications to clients when key thresholds are met (e.g., low balance, significant profits, or account blocking).

### 4. **Agent's Customers Report**
   - Provides a detailed report for each agent, summarizing:
     - Total open positions per client.
     - Total gains and losses per client.
     - Number of blocked clients and active clients.
     - List of blocked clients.

### 5. **General Customers Report**
   - Generates a global report for the central group, summarizing per agent:
     - Total engaged positions.
     - Total gains and losses across all clients of each agent.
     - Total credit outstanding for each agent’s clients.
     - Number of blocked clients and active clients for each agent.
     - List of blocked clients per agent.

## Domain Events

The following domain events will be published externally:

- **Position Report Generated:** Indicates the successful generation of a position overview report.
- **Trading History Report Generated:** Notifies that a user’s trading history report has been created.
- **Key Metrics Notification Sent:** An alert that key trading metric notifications have been sent (e.g., balance alerts, block status).
- **Agent's Customers Report Generated:** An event signaling the generation of a report for an agent, detailing open positions, gains, losses, and client status.
- **General Customers Report Generated:** An event notifying that a global report for the central group has been generated, with aggregated data for each agent.

## Internal Events

The following internal events will trigger as part of the saga’s flow:

- **Open Positions Updated:** Updates the system when new open positions are detected or changes occur in existing positions.
- **Client Status Updated:** Indicates changes in client status (e.g., blocked or active).
- **Transaction History Updated:** Triggered when new trades are executed and logged into the system.

## Proposed BDD Architecture

This saga follows the **BDD (Behavior-Driven Development)** approach to define system behaviors through concrete examples and scenarios. The following architecture components are proposed:

- **Command Handlers:**
  - `GeneratePositionOverviewReportCommandHandler`: Responsible for generating the position overview report for users.
  - `GenerateAgentCustomersReportCommandHandler`: Handles the generation of reports for agents, detailing their clients' statuses and trading results.
  - `GenerateGeneralCustomersReportCommandHandler`: Generates a global report for the central group summarizing per-agent data.

- **Event Listeners:**
  - `OnPositionReportGeneratedListener`: Listens for events related to the generation of position reports.
  - `OnAgentReportGeneratedListener`: Listens for the completion of an agent’s customer report and triggers related workflows.
  - `OnGeneralReportGeneratedListener`: Monitors the completion of general customer reports and updates the central system accordingly.

## Key Metrics for Reports

The reports will track the following metrics:
- **Position Overview Report:** Open positions, status (active, closed), and P&L.
- **Agent's Customers Report:**
  - Open positions by client.
  - Total gains and losses per client.
  - Number of active and blocked clients.
  - List of blocked clients.
- **General Customers Report:**
  - Total engaged positions per agent.
  - Total gains and losses per agent’s clients.
  - Number of active and blocked clients per agent.
  - List of blocked clients by agent.
  - Total outstanding credit per agent.

---

This architecture enables comprehensive tracking and reporting of positions, trading performance, and client activity, supporting both agents and the central management team with detailed insights.
