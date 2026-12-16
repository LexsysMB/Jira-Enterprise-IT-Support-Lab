# Incident Report 03: Network Connectivity & DNS Troubleshooting

## Incident Overview

**Organization:** Gray Sloan Medical Center (Fictional)  
**Department:** Administration  
**Category:** Network Connectivity  
**Priority:** Medium  
**Status:** In Progress (Training Simulation)  
**Platform:** Jira Service Management

## Issue Description

An employee reported being unable to access the organization's internal website while other websites appeared to function normally.

The issue prevented the employee from accessing internal resources needed to complete daily responsibilities.

## Business Impact

The employee experienced limited access to internal company resources, potentially affecting productivity and daily operations.

The reported symptoms suggested a possible issue with internal DNS resolution, network routing, VPN connectivity, or the website itself.

## Initial Troubleshooting

The following troubleshooting procedures were documented as part of the simulation.

### 1. Verify Network Connectivity

Confirm whether the workstation can access other internal and external network resources.

Review the workstation's network configuration using:

**Command:** `ipconfig /all`

**Purpose:** Identify the assigned IP address, subnet mask, default gateway, and DNS server configuration.

### 2. Test Network Communication

Use the Windows Command Prompt to test connectivity to an approved network destination.

**Command:** `ping 192.168.1.1`

**Purpose:** Determine whether the workstation receives ICMP responses from the specified address.

A failed ping does not necessarily indicate a network outage because some devices block ICMP traffic.

### 3. Investigate DNS Resolution

Use:

**Command:** `nslookup intranet.example.com`

**Purpose:** Determine whether the configured DNS server can resolve the internal website's hostname.

The hostname is illustrative and must be replaced with an authorized test hostname in a real environment.

### 4. Verify VPN Connectivity

Determine whether the internal website requires access through the organization's VPN.

If VPN access is required, verify that the employee is connected and using the correct network configuration.

### 5. Determine the Scope

Investigate whether:

- Only one employee is affected.
- Multiple employees experience the issue.
- The website is accessible from another authorized device.
- Internal DNS services are functioning.
- The website server is operational.

## Potential Root Causes

Possible causes include:

- Incorrect DNS server configuration
- Internal DNS resolution failure
- VPN connectivity issues
- Network routing problems
- Internal website service outage
- Browser or workstation configuration issues

These are possible causes and have not been confirmed through live diagnostics.

## Escalation Criteria

Escalate to Network Administration or the appropriate infrastructure support team if:

1. Multiple employees experience the same issue.
2. Internal DNS services appear unavailable.
3. Network routing problems require administrative investigation.
4. The internal website remains inaccessible after approved initial troubleshooting.

## Jira Service Management Documentation

The simulated support request was documented in Jira Service Management.

Activities included:

- Creating the support request
- Assigning ticket ownership
- Setting incident priority
- Updating the ticket status
- Documenting the troubleshooting approach

## Resolution Status

**Status:** Simulated investigation documented.

No production network configuration was modified, and no live connectivity tests were performed.

The underlying technical cause remains unverified.

## Technical Skills Demonstrated

- IT Incident Management
- TCP/IP Networking Concepts
- DNS Troubleshooting Procedures
- Network Connectivity Diagnostics
- Windows Command-Line Tools
- Incident Documentation
- Technical Escalation Procedures
- Jira Service Management

## Lessons Learned

This scenario reinforced the importance of systematically investigating network connectivity problems before identifying a root cause.

It demonstrated how IP configuration, DNS resolution, VPN connectivity, and incident scope can influence troubleshooting decisions.

The project also strengthened my ability to document technical investigations clearly using Jira Service Management.
