# Penetration Testing Workflow Lab

A controlled lab connecting reconnaissance, service enumeration and exploitation with the defensive controls that would break the same attack path.

> **Status:** Public rebuild planned. Commands and evidence will be added only after reproduction in an isolated lab.

## Objective

Understand how exposed services and weak configurations become an attack path, then translate each successful step into concrete defensive recommendations.

## Environment

| Component | Purpose |
|---|---|
| Kali Linux | Assessment workstation |
| Deliberately vulnerable VM | Authorised target |
| VirtualBox host-only network | Isolation from third-party systems |
| Nmap | Host and service enumeration |
| Metasploit Framework | Controlled exploitation |

## Method

### 1. Reconnaissance

Identify the authorised target and collect only the information required to plan the next stage.

### 2. Service enumeration

Record open ports, service versions and likely exposure points. Avoid selecting an exploit before understanding the target.

### 3. Controlled exploitation

Select a relevant module, verify target and payload settings, and execute only against the authorised lab machine.

### 4. Defensive review

Map the attack path to patching, service removal, hardening, network segmentation and monitoring recommendations.

## Reporting model

For every reproduced step, the repository will record:

- evidence observed;
- why the step was possible;
- access or impact achieved;
- defensive control that would prevent or detect it; and
- any limitation or uncertainty.

## What I can explain in an interview

- Why enumeration quality determines whether testing is focused or noisy.
- How module selection depends on observed service information.
- Why successful exploitation is not the end of an assessment.
- How scope and authorisation control every stage of security testing.

## Responsible use

This repository applies only to deliberately vulnerable systems inside an isolated environment. Never test a system without explicit written authorisation.

