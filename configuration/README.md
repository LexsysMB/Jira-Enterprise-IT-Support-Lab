# Jira Service Management Configuration

## Overview

This folder documents the configuration of a simulated enterprise IT service desk using Jira Service Management Cloud.

The environment was developed to demonstrate IT service management (ITSM), service request configuration, incident tracking, escalation procedures, and service-level agreement (SLA) administration.

## 1. Service Desk Configuration

**Platform:** Jira Service Management Cloud  
**Project:** IT Service Project  
**Project Key:** IT  
**Environment:** Educational IT Support Lab

Configured a service desk environment to manage simulated employee technical support requests.

## 2. Custom Request Type Configuration

**Request Type:** Account Access Support  
**Portal Group:** Logins and Accounts  
**Work Type:** Service Request

Created a custom request form for employees experiencing authentication and account access issues.

The form collects:
- Request summary
- Description of the account access problem
- Relevant error messages
- Information about the affected system

The form includes guidance discouraging users from submitting passwords or sensitive information.

## 3. Incident Lifecycle Management

Practiced the following ticket workflow:

1. Create a support request.
2. Review and categorize the reported issue.
3. Assign the ticket to a technician.
4. Determine incident priority.
5. Move the ticket to In Progress.
6. Document troubleshooting procedures.
7. Record resolution information.
8. Transition completed requests to Resolved.

## 4. Tier 2 Escalation Configuration

**Queue Name:** Tier 2 - Escalated Incidents

Created a custom queue to monitor unresolved tickets requiring further investigation.

The current queue uses unresolved and In Progress status filters. It does not yet distinguish Tier 2 escalations from other in-progress tickets.

Documented escalation recommendations for recurring Windows account lockouts and authentication failures.

## 5. SLA Configuration

Configured two SLA measurements:

### Time to First Response

Measures the time between request submission and the initial qualifying support response.

### Time to Resolution

Measures the time required to resolve a support request according to the configured SLA conditions.

Configured priority-based SLA targets for incidents and service requests using Jira's business-hours calendar.

## 6. Testing and Validation

Performed the following activities:

- Submitted simulated IT support requests.
- Tested the custom employee request form.
- Verified ticket creation.
- Practiced technician assignment.
- Updated ticket priorities and statuses.
- Documented troubleshooting procedures.
- Created and tested a custom ticket queue.
- Configured SLA response and resolution targets.

## 7. Technical Skills Demonstrated

- Jira Service Management Administration
- IT Service Management (ITSM)
- Service Request Configuration
- Ticket Lifecycle Management
- SLA Administration
- Queue Configuration
- Incident Prioritization
- Escalation Documentation
- Technical Support Documentation

## Disclaimer

This project uses fictional support scenarios for educational purposes. No production systems or employee accounts were modified.
