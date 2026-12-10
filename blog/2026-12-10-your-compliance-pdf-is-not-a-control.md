---
slug: your-compliance-pdf-is-not-a-control
title: "Your compliance PDF is not a control"
authors: Abdulmalik
date: 2026-12-10
image: /bgimg/your-compliance-pdf-is-not-a-control-cover.webp
tags: [devsecops, compliance, cinc-auditor, inspec, pci-dss, owasp-asvs, kyc, aml, github-actions, security, cicd]
keywords: [compliance as code, Cinc Auditor, PCI DSS, OWASP ASVS, KYC, AML, GitHub Actions]
description: "Compliance was never easy to automate. Put a real control in CI with Cinc Auditor, fail the PR on exit 100, then add evidence age checks for the reviews a scanner cannot invent."
faq:
  - question: "What is Cinc Auditor?"
    answer: >-
      Cinc Auditor is a free Apache-2.0 redistribution of Chef InSpec. Profiles
      stay compatible. An inspec wrapper redirects to cinc-auditor.
  - question: "Does this make my organization PCI DSS compliant?"
    answer: >-
      No. These jobs prove selected technical controls and required evidence
      freshness. A QSA or assessor still judges scope and residual risk.
  - question: "How do I fail GitHub Actions on a failed scan?"
    answer: >-
      Run cinc-auditor exec (or cincproject/auditor). Exit code 100 means at
      least one test failed. Upload JSON and JUnit with --reporter even when
      the job fails.
---

import Giscus from "@giscus/react";
import Figure from '../src/components/Figure';

Compliance was never easy to automate. The rule lived in a PDF. The evidence lived in a ticket. The next audit started from zero again.

<!--truncate-->

Here is how you put the control in CI and run the same path. Host facts go through Cinc Auditor. Exit `100` fails the pull request. After that path is green, you can add HTTP checks, MFA jobs, and an evidence age gate for reviews a scanner cannot invent.

I used this shape as compliance as a service: teams pointed a host inventory and a profile at a shared scan job, then consumed pass, fail, and waiver output. [FILL: which org shape ran that service, who consumed the reports, how often scans ran, and how results entered tickets or a CI gate].

I already wrote about CI supply-chain hardening, SBOM gates, and Kubernetes runtime: [GitHub Actions supply-chain hardening](/github-actions-supply-chain-hardening/), [SBOM beyond generation](/sbom-supply-chain-beyond-generation/), [Kubernetes runtime security](/kubernetes-runtime-security/).

<Figure>
<picture>
  <source type="image/webp" srcSet="/bgimg/your-compliance-pdf-is-not-a-control-diagram.webp" />
  <source type="image/png" srcSet="/bgimg/your-compliance-pdf-is-not-a-control-diagram.png" />
  <img src="/bgimg/your-compliance-pdf-is-not-a-control-diagram.png" alt="Two-column diagram. Left: PDF to ticket to next audit that starts from zero in a loop. Right: profile in git to Cinc Auditor exec to exit 100 fail PR." />
</picture>
<p>Left is the PDF and ticket loop. Right is a profile in git, Cinc Auditor, and a PR that fails on exit <code>100</code>.</p>
</Figure>

## Install Cinc Auditor

Cinc Auditor is the scanner for the host profile below ([Auditor docs](https://cinc.sh/docs/auditor/)). It speaks the same profile language as Chef InSpec.

```bash
curl -L https://omnitruck.cinc.sh/install.sh | sudo bash -s -- -P cinc-auditor -v 7
cinc-auditor version
```

Piping an install script into `sudo bash` still trusts that URL as root. Prefer a pinned package from [downloads.cinc.sh/files/stable/cinc-auditor/](https://downloads.cinc.sh/files/stable/cinc-auditor/) when you can. In GitHub Actions, skip the host install and use `cincproject/auditor:7` ([container docs](https://cinc.sh/docs/containers/)).

People still land on Chef InSpec via `curl https://omnitruck.chef.io/install.sh | sudo bash -s -- -P inspec`. Use the Cinc path above instead.

Start with one profile in git:

```text
compliance/
  profiles/pci-host/
  waivers/pci-host.yml
  .github/workflows/compliance.yml
```

## One PCI host profile that can fail CI

Sources: PCI DSS v4.0.1 ([PCI SSC document library](https://www.pcisecuritystandards.org/document_library/), published text such as [this v4.0.1 PDF](https://commerce.uwo.ca/pdf/PCI-DSS-v4_0_1-2.pdf)).

Selected slices on a Linux host:

- 2.2.7: SSH rejects password auth and root login. Port 23 is not listening.
- 2.2.4: telnet is not installed or not running.
- 4.2.1: HTTPS listener rejects SSL and TLS 1.0.
- 10.2.1: `auditd` is installed, enabled, and running.

`compliance/profiles/pci-host/inspec.yml`:

```yaml
name: pci-host
title: PCI DSS technical host slice
maintainer: platform-security
license: Apache-2.0
summary: Selected PCI DSS v4.0.1 host configuration controls for CI
version: 0.1.0
supports:
  - platform-family: linux
```

`compliance/profiles/pci-host/controls/pci_host.rb`:

```ruby
control 'pci-2.2.7-admin-ssh-crypto' do
  impact 'critical'
  title 'Non-console admin access uses encrypted SSH settings'
  desc 'PCI DSS 2.2.7 slice: disable password SSH and root login.'
  tag 'pci-dss': '2.2.7'

  describe sshd_config do
    its('PasswordAuthentication') { should cmp 'no' }
    its('PermitRootLogin') { should cmp 'no' }
  end

  describe port(23) do
    it { should_not be_listening }
  end
end

control 'pci-2.2.4-no-telnet' do
  impact 'high'
  title 'Unnecessary telnet service is not enabled'
  desc 'PCI DSS 2.2.4 slice: telnet as cleartext remote access.'
  tag 'pci-dss': '2.2.4'

  describe.one do
    describe package('telnetd') do
      it { should_not be_installed }
    end
    describe service('telnet') do
      it { should_not be_enabled }
      it { should_not be_running }
    end
  end
end

control 'pci-4.2.1-tls-min' do
  impact 'critical'
  title 'TLS listener rejects SSL and TLS 1.0'
  desc 'PCI DSS 4.2.1 slice for a local HTTPS port.'
  tag 'pci-dss': '4.2.1'
  only_if('HTTPS port is listening') { port(443).listening? }

  describe ssl(port: 443).protocols('ssl2') do
    it { should_not be_enabled }
  end
  describe ssl(port: 443).protocols('ssl3') do
    it { should_not be_enabled }
  end
  describe ssl(port: 443).protocols('tls1.0') do
    it { should_not be_enabled }
  end
end

control 'pci-10.2.1-auditd' do
  impact 'high'
  title 'Audit logging service is enabled'
  desc 'PCI DSS 10.2.1 slice: auditd present and enabled.'
  tag 'pci-dss': '10.2.1'

  describe package('auditd') do
    it { should be_installed }
  end
  describe service('auditd') do
    it { should be_enabled }
    it { should be_running }
  end
end
```

Make sure that the profile is sound, then run it:

```bash
cinc-auditor check compliance/profiles/pci-host
cinc-auditor exec compliance/profiles/pci-host \
  --reporter cli json:./out/pci-host.json junit2:./out/pci-host.junit.xml
echo $?
```

Exit `0` passes. Exit `100` means at least one test failed ([InSpec CLI exit codes](https://docs.chef.io/inspec/7.3/reference/cli/)). That exit code is the gate.

Against a remote host:

```bash
cinc-auditor exec compliance/profiles/pci-host \
  -t ssh://deploy@bastion.example.com \
  -i ~/.ssh/id_ed25519 \
  --sudo \
  --reporter cli json:./out/pci-host.json
```

`sshd_config` reads one file. Many distros include drop-in files under `/etc/ssh/sshd_config.d/`, so the file you parse can look fine while the running daemon still allows passwords. When that mismatch matters, add a control that parses `sshd -T` and keep `--sudo` on the exec.

## Fail the PR on exit 100

```yaml
name: compliance
on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: "0 6 * * 1"
  workflow_dispatch:

permissions:
  contents: read

jobs:
  pci-host:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run PCI host profile over SSH
        env:
          SSH_HOST: ${{ secrets.COMPLIANCE_SSH_HOST }}
          SSH_USER: ${{ secrets.COMPLIANCE_SSH_USER }}
          SSH_KEY: ${{ secrets.COMPLIANCE_SSH_KEY }}
        run: |
          mkdir -p out .ssh
          printf '%s\n' "$SSH_KEY" > .ssh/compliance_key
          chmod 600 .ssh/compliance_key
          docker run --rm \
            -v "$PWD/compliance/profiles/pci-host:/profile:ro" \
            -v "$PWD/compliance/waivers:/waivers:ro" \
            -v "$PWD/out:/out" \
            -v "$PWD/.ssh/compliance_key:/key:ro" \
            cincproject/auditor:7 \
            exec /profile \
            -t "ssh://${SSH_USER}@${SSH_HOST}" \
            -i /key \
            --sudo \
            --waiver-file /waivers/pci-host.yml \
            --reporter cli json:/out/pci-host.json junit2:/out/pci-host.junit.xml
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: pci-host-report
          path: out/pci-host.*
```

Store the SSH values as secrets. Make this job required on the branch. If pull requests cannot reach production SSH, keep `pci-host` on `schedule` and `workflow_dispatch`, and point a staging host at the same profile. [FILL: how your past service handed JSON into tickets, dashboards, or account owners].

Waiver when you accept a temporary miss ([waivers](https://docs.chef.io/inspec/7.3/configure/waivers/)):

```yaml
# compliance/waivers/pci-host.yml
pci-2.2.4-no-telnet:
  justification: "CHG-4821 temporary lab image still ships telnet package metadata."
  expiration_date: 2027-06-30
  run: false
```

Put a change ID in `justification`. Put a real date in `expiration_date`. Keep control IDs stable. A renamed ID silently stops matching the waiver, or waives the wrong control.

## Same pattern for ASVS and KYC after the gate works

Once `pci-host` fails a bad host and passes a good one, copy the pattern.

For OWASP ASVS 5.0 HTTP slices ([ASVS 5.0 CSV](https://github.com/OWASP/ASVS/blob/master/5.0/docs_en/OWASP_Application_Security_Verification_Standard_5.0.0_en.csv)), use the [`http`](https://docs.chef.io/inspec/7.3/resources/core/http/) resource against staging:

- V3.4.1: HSTS with max-age of at least one year.
- V14.3.2: a sensitive path returns `Cache-Control: no-store`.
- V12.2.1: the URL is `https://` and certificate verification succeeds.

```bash
cinc-auditor exec compliance/profiles/asvs-http \
  --input target_url=https://staging.example.com \
  --input sensitive_path=/account \
  --reporter cli json:./out/asvs-http.json
```

MFA (ASVS V6.3.3) is not an SSH fact. Assert IdP policy for the app client, or run a login test that expects a second-factor challenge before a session cookie appears. Cookie `Secure` and `HttpOnly` flags are the same idea: a small job that fails the PR when the header is wrong.

For KYC and AML, FATF Recommendation 11 wants records kept for at least five years ([FATF Recommendations](https://www.fatf-gafi.org/content/dam/fatf-gafi/recommendations/Feburary%202025%20FATF%20Recommendations.pdf)). Auditor can assert a retention API field, a decision log path that is not world-writable, and a maker-checker flag. It cannot invent identity truth. Keep sample CDD reviews and STR peer reviews as evidence files.

## Optional: evidence that must age out

After the probe jobs work, gate the human proof the same way you gate SSH.

```json
{
  "control_id": "pci-qsa-assessment-letter",
  "artifact": "compliance/evidence/assessment/qsa-roc-2026.pdf",
  "produced_at": "2026-02-15T00:00:00Z",
  "max_age_days": 400,
  "assessor_id": "QSA-ORG-12345",
  "owner": "compliance",
  "signature_file": "compliance/evidence/assessment/qsa-roc-2026.pdf.sig"
}
```

A short CI step reads metadata for every `evidence` or `assessment` row, then fails when the artifact, signature, or age is wrong. The assessor still writes the letter. You stop shipping when nobody filed it, or when the letter is older than your policy window. Same shape works for a KYC sample attestation and a yearly cold-storage hash manifest.

```yaml
  evidence-gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install pyyaml && python compliance/scripts/gate_evidence.py
```

Wire production deploy to need `pci-host` first. Add `evidence-gate` when the metadata files exist. Do not build a catalog spreadsheet before one profile can turn the job red.

The move is simple. The control fails the PR before the audit finds the miss. Watch two traps: a green `sshd_config` check while Include files still allow passwords, and a green job that never points at the host or URL you care about. Fix those, then grow the profile set.

<Giscus
id="comments"
repo="saintmalik/blog.saintmalik.me"
repoId="MDEwOlJlcG9zaXRvcnkzOTE0MzQyOTI="
category="General"
categoryId="DIC_kwDOF1TQNM4CQ8lN"
mapping="title"
term="Comments"
reactionsEnabled="1"
emitMetadata="0"
inputPosition="top"
theme="preferred_color_scheme"
lang="en"
loading="lazy"
crossorigin="anonymous"
/>
