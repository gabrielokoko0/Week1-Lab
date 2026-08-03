# Container Security Assessment: `node:18-alpine`

This repository documents the container vulnerability assessment and remediation workflow for the **e-commerce backend** deployment environment. Scans were executed using **[Trivy](https://github.com/aquasecurity/trivy)** by Aqua Security.

---

## 📌 Executive Summary

* **Target Image:** `node:18-alpine` (Alpine Linux 3.21.3)
* **Scan Date:** August 3, 2026
* **Assessment Result:** 🚨 **Action Required**
* **Total OS Vulnerabilities Found:** 50
* **Key Application Package Risks:** `tar` (12 vulnerabilities), `brace-expansion` (4), `minimatch` (3)

---

## 🚨 Top Vulnerabilities & Threat Analysis

The following two vulnerabilities pose the highest risk to our production backend services:

### 1. `tar` Package — Symlink Path Traversal (CVE-2026-24842)
* **Target:** `usr/local/lib/node_modules/npm/node_modules/tar/package.json`
* **Type:** Path Traversal / Arbitrary File Overwrite
* **Threat Vector:**  
  Our e-commerce backend processes archive uploads (e.g., bulk product imports, merchant image archives, or invoice exports). An attacker could upload a specially crafted `.tar` file containing symlinks or relative directory paths (e.g., `../../app/server.js`). Due to path sanitization flaws in the `tar` package, extracting the archive overwrites critical application files outside the target directory, potentially leading to **Remote Code Execution (RCE)**.

---

### 2. Alpine System Libraries — OpenSSL Heap Overflow (CVE-2026-31789)
* **Target:** `node:18-alpine` (`libcrypto3` / `libssl3`)
* **Type:** Memory Corruption / Heap Buffer Overflow
* **Threat Vector:**  
  The base image relies on Alpine's `libcrypto3` and `libssl3` for TLS/SSL handshakes and cryptographic functions. An attacker could send an engineered X.509 security certificate or oversized TLS handshake payload during an API request. This triggers a memory buffer overflow in OpenSSL, allowing the attacker to remotely **crash the backend container (Denial of Service)** or compromise memory integrity.

---

## 📊 Scan Findings Breakdown

| Target Component | Target Type | Vulnerabilities Found | Critical Severity | Primary Action |
| :--- | :--- | :---: | :---: | :--- |
| **`node:18-alpine`** | `alpine` (OS) | **50** | Yes | Update OS packages (`apk upgrade`) |
| **`tar`** | `node-pkg` | **12** | Yes | Upgrade `npm` / Base image |
| **`brace-expansion`** | `node-pkg` | **4** | Medium | Patch package dependencies |
| **`minimatch`** | `node-pkg` | **3** | Medium | Patch package dependencies |

---

## 🛠️ Remediation Plan

To secure the container prior to production deployment, apply the following steps in your `Dockerfile`:

### Step 1: Upgrade Node Base Image
Node 18 is approaching/past end-of-life status. Upgrade the base image to an active LTS version:

```dockerfile
# Upgrade base image from node:18-alpine
FROM node:22-alpine
Step 2: Patch Base Image OS Libraries
Ensure system packages receive the latest security updates during the Docker build process:

Dockerfile
# Patch Alpine OS vulnerabilities (e.g., libcrypto3, libssl3)
RUN apk update && apk upgrade --no-cache
Step 3: Update Bundled Node Packages
Upgrade global packages inside the container:

Dockerfile
# Update npm to replace vulnerable bundled dependencies like 'tar'
RUN npm install -g npm@latest