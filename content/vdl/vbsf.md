+++
title = "Veeam Backup for Salesforce (VBSF)"
description = "Direct download links for Veeam Backup for Salesforce (VBSF)"
date = 2026-12-18
lastmod = 2026-12-18
draft = false
layout = "simple"
noindex = true
outputs = ["HTML"]
showDate = false
showDateUpdated = false
showReadingTime = false
showWordCount = false
showAuthor = false
showTaxonomies = false
showPagination = false
showRelatedContent = false
showTableOfContents = false
sharingLinks = false
[build]
  list = "never"
[sitemap]
  disable = true
+++

<style>
.vdl-wrap { overflow-x: auto; }
.vdl-table { width: 100%; font-size: 0.9rem; border-collapse: collapse; margin: 0; }
.vdl-table th, .vdl-table td { padding: 0.45rem 0.6rem; vertical-align: top; text-align: left; white-space: nowrap; }
.vdl-table th { font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.03em; opacity: 0.75; }
.vdl-table td.vdl-file { white-space: normal; word-break: break-all; min-width: 18rem; }
.vdl-note { display: block; font-size: 0.78rem; opacity: 0.8; word-break: normal; }
.vdl-hash { font-size: 0.75rem; margin-top: 0.2rem; }
.vdl-hash summary { cursor: pointer; opacity: 0.7; list-style: none; }
.vdl-hash summary::-webkit-details-marker { display: none; }
.vdl-hash code { display: block; word-break: break-all; white-space: normal; font-size: 0.72rem; }
.vdl-hash code::before, .vdl-hash code::after { content: none; }
</style>

Updated 2026-12-18. [All products](/vdl/)

## Install from Veeam's package repository

Veeam Backup for Salesforce installs with your distribution's package manager. Every release (1.0 to current) is in Veeam's repositories, and upgrades come through normal updates. Veeam's own `veeam-repo` setup package does the same thing, but fetches its key over plain HTTP and trusts it for every repository on the system; the steps below scope the key to Veeam's repo only.

**Ubuntu 22.04 / 24.04**

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://repository.veeam.com/apt/public.key | sudo gpg --dearmor -o /etc/apt/keyrings/veeam.gpg
gpg --show-keys /etc/apt/keyrings/veeam.gpg   # expect EFAF F6B4 4E68 80EA DDD2  17E4 7AFD EEB8 FBF8 A590
echo "deb [signed-by=/etc/apt/keyrings/veeam.gpg] https://repository.veeam.com/apt/ stable/amd64/" | sudo tee /etc/apt/sources.list.d/veeam.list
sudo apt update
sudo apt install vbsf                 # or a specific release: sudo apt install vbsf=3.2.1-4038
```

**RHEL / Oracle Linux / AlmaLinux / Rocky Linux 8 and 9** (use `el/8` on version 8)

```bash
sudo tee /etc/yum.repos.d/veeam.repo > /dev/null <<'EOF'
[veeam]
name=Veeam
baseurl=https://repository.veeam.com/yum/el/9/x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://repository.veeam.com/yum/el/9/x86_64/repodata/repomd.xml.key
EOF
sudo dnf install vbsf                 # dnf shows the key fingerprint to accept: 036D 1D59 DD53 6600 697B 0D62 7639 B31C E6FB D664
```

List the versions available with `apt list -a vbsf` or `dnf --showduplicates list vbsf`.

## Standalone downloads

<div class="vdl-wrap"><table class="vdl-table"><thead><tr><th>Build</th><th>Type</th><th>Released</th><th>Size</th><th>KB</th><th>Download</th></tr></thead><tbody><tr><td>3.2.1.4038</td><td>Ubuntu (DEB)</td><td>2026-07-29</td><td>960 B</td><td><a href="https://www.veeam.com/kb4372">KB4372</a></td><td class="vdl-file"><a href="https://download2.veeam.com/VBSF/v2/veeam-repo_1.0.0-13_amd64.deb">veeam-repo_1.0.0-13_amd64.deb</a><details class="vdl-hash"><summary>SHA-256</summary><code>c8193bd070746be3e2f5ef300ed2e98d8b18cfc75d99c57f29c2ac7fbff24d1d</code></details></td></tr><tr><td>3.2.1.4038</td><td>RHEL/Oracle/AlmaLinux/RockyLinux (RPM)</td><td>2026-07-29</td><td>2.6 KB</td><td><a href="https://www.veeam.com/kb4372">KB4372</a></td><td class="vdl-file"><a href="https://download2.veeam.com/VBSF/v1/veeam-repo-1.0.1-6.x86_64.rpm">veeam-repo-1.0.1-6.x86_64.rpm</a><details class="vdl-hash"><summary>SHA-256</summary><code>8d88f76e3b88a9969a6e689bd32d92f715206ad8ecbba30a6d1696c097254223</code></details></td></tr><tr><td>3.0.0.1769</td><td>ZIP</td><td>2024-11-22</td><td>750.2 MB</td><td><a href="https://www.veeam.com/kb4372">KB4372</a></td><td class="vdl-file"><a href="https://download2.veeam.com/VBSF/v3/VeeamBackupSalesforce_3.0.0.1769.zip">VeeamBackupSalesforce_3.0.0.1769.zip</a></td></tr><tr><td>2.1.1.4793</td><td>ZIP</td><td>2025-02-11</td><td>655.1 MB</td><td><a href="https://www.veeam.com/kb4372">KB4372</a></td><td class="vdl-file"><a href="https://download2.veeam.com/VBSF/v2/VeeamBackupSalesforce_2.1.1.4793.zip">VeeamBackupSalesforce_2.1.1.4793.zip</a></td></tr><tr><td>2.1.0.4675</td><td>ZIP</td><td>2024-08-19</td><td>652.6 MB</td><td><a href="https://www.veeam.com/kb4372">KB4372</a></td><td class="vdl-file"><a href="https://download2.veeam.com/VBSF/v2/VeeamBackupSalesforce_2.1.0.4675.zip">VeeamBackupSalesforce_2.1.0.4675.zip</a></td></tr><tr><td>2.0.0.3955</td><td>ZIP</td><td>2024-08-19</td><td>651.8 MB</td><td><a href="https://www.veeam.com/kb4372">KB4372</a></td><td class="vdl-file"><a href="https://download2.veeam.com/VBSF/v2/VeeamBackupSalesforce_2.0.0.3955.zip">VeeamBackupSalesforce_2.0.0.3955.zip</a></td></tr></tbody></table></div>

## Listed by Veeam, no direct link yet

<div class="vdl-wrap"><table class="vdl-table"><thead><tr><th>Build</th><th>Released</th><th>KB</th><th>Veeam index entry</th></tr></thead><tbody><tr><td>3.2.2.4215</td><td>2026-12-28</td><td><a href="https://www.veeam.com/kb4372">KB4372</a></td><td class="vdl-file">Veeam Backup for Salesforce 3.2</td></tr></tbody></table></div>
