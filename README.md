# NovaShyld Task 1 — Reconnaissance & Security Assessment

## Overview

This repository contains my submission for Task 1 of the NovaShyld Bug Bounty Internship Program.

The objective of this task was to perform passive reconnaissance and web application security assessment activities against assets that were publicly listed within the scope of a Vulnerability Disclosure Program (VDP).

---

# Scope Overview

The assessment focused on:

* Web application reconnaissance
* Technology fingerprinting
* Infrastructure discovery
* Security header analysis
* Application mapping

---

# Methodology

The following techniques were used during the assessment:

* Passive subdomain enumeration
* HTTP response header analysis
* Technology fingerprinting using Wappalyzer
* Burp Suite Site Map analysis
* JavaScript and endpoint reconnaissance
* GraphQL endpoint discovery

---

# Key Findings

## Infrastructure Discovery

Multiple subdomains related to authentication services, APIs, backend systems, and partner infrastructure were identified during reconnaissance activities.

## Technology Stack Identification

The target application utilized modern frontend technologies and third-party integrations including:

* Vue.js
* Google Analytics
* Google Tag Manager
* Cloudflare CDN/WAF infrastructure

## Security Controls Observed

The assessment identified the implementation of several security mechanisms including:

* HTTP Strict Transport Security (HSTS)
* Clickjacking protection
* Cloudflare bot mitigation
* Secure cookie handling

---

# Tools Used

* Burp Suite Community Edition
* Wappalyzer
* curl
* subfinder
* Browser Developer Tools
* Kali Linux

---

# Repository Structure

* screenshots/ → Reconnaissance screenshots
* recon_notes/ → Reconnaissance findings and observations


---

# Disclaimer

All reconnaissance activities were passive in nature and conducted only against publicly accessible assets within the authorized VDP scope.

No exploitation attempts or disruptive testing activities were performed.

---



Cybersecurity Enthusiast | Bug Bounty Hunter | Web Application Security Learner
