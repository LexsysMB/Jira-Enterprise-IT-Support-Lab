# Incident Report 02: Windows Account Lockout & Tier 2 Escalation

## Incident Overview

**Ticket:** IT-3  
**Organization:** Gray Sloan Medical Center (Fictional)  
**Department:** Finance  
**Category:** Account Access  
**Priority:** High  
**Status:** In Progress (Escalation Recommended)

## Issue Description

An employee in the Finance department reported being unable to access their Windows workstation following multiple unsuccessful login attempts.

The employee subsequently reported recurring account lockouts throughout the business day.

## Business Impact

The employee's inability to access their workstation disrupted time-sensitive financial responsibilities.

Repeated account lockouts indicated that additional investigation was necessary to identify the underlying authentication problem.

## Initial Troubleshooting

The following troubleshooting procedures were reviewed:

1. Verify the employee's identity using approved procedures.
2. Determine whether the account is managed through Active Directory.
3. Review the account's lockout status.
4. Investigate repeated authentication failures.
5. Determine whether outdated credentials are stored on another device or application.
6. Identify whether the issue requires additional administrative investigation.

## Potential Root Causes

Possible causes of recurring account lockouts include:

- Incorrect saved passwords
- Cached credentials on another device
- Applications repeatedly attempting authentication
- Scheduled tasks using outdated credentials
- Repeated unauthorized authentication attempts

These are potential causes, not confirmed findings.

## Tier 2 Escalation

**Escalation Reason:** Recurring account lockouts requiring additional authentication analysis.

**Recommended Escalation Team:** Tier 2 IT Support

### Recommended Tier 2 Investigation

1. Review relevant Windows Security authentication events.
2. Investigate account lockout events, including Windows Event ID 4740 where applicable.
3. Identify the source of repeated failed authentication attempts.
4. Review affected devices and applications.
5. Determine the underlying cause.
6. Apply an authorized corrective action.
7. Verify successful authentication and monitor for additional lockouts.

## Jira Service Management Implementation

- Created and managed a simulated account lockout ticket.
- Assigned the ticket to a technician.
- Documented the troubleshooting approach.
- Recorded the escalation recommendation.
- Created a custom queue named "Tier 2 - Escalated Incidents."

The queue currently filters unresolved, In Progress tickets and does not exclusively identify Tier 2 escalations.

## Resolution Status

**Pending simulated Tier 2 investigation.**

No production Active Directory accounts were accessed, unlocked, or modified.

## Technical Skills Demonstrated

- Jira Service Management
- Account Lockout Troubleshooting Concepts
- Active Directory Authentication Concepts
- Windows Security Event Analysis Concepts
- Incident Prioritization
- Tier 2 Escalation Documentation
- IT Service Management

## Lessons Learned

This scenario demonstrated why recurring account lockouts require investigation beyond repeatedly resetting passwords.

It reinforced the importance of identifying potential authentication failures, documenting troubleshooting findings, and escalating incidents when additional technical expertise is required.
