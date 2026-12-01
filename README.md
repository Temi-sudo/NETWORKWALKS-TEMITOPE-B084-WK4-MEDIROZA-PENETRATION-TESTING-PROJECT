# NETWORKWALKS-TEMITOPE-B084-WK4-MEDIROZA-PENETRATION-TESTING-PROJECT
  ## Website Penetration Test Report
  ## 🧩 OFFENSIVE SECURITY ASSESSMENT REPORT

## Footprinting &amp; Network Scanning
<table>
      <tr>
        <th>Field</th>
        <th>Description</th>
      </tr>
      <tr>
        <td><b>Pentester Name (Cybersecurity Expert)</b></td>
        <td><b>Temitope Adekunle Ogunji</b></td>
      </tr>
      <tr>
        <td><b>Program / Cohort	</b></td>
        <td>B084 — Networkwalks Cybersecurity & Ethical Hacking</td>
      </tr>
        <tr>
        <td><b>Date	</b></td>
        <td>27th November 2026</td>
      </tr>
        <tr>
        <td><b>Modules</b></td>
        <td><b>• Module:</b> W2-PM1: Multiple Kali Linux Tool <br>
            <b>• Module:</b> W2-PM5: Zenmap Local Subnet Scanning</td>
      </tr>
        <tr>
        <td><b>Authorized Target</b></td>
        <td>1. networkwalks.com & scanme.nmap.org (Authorized External Targets)<br>
            2. My Local Network</td>
      </tr>
        <tr>
      <td><b>Authorized ?</b></td>
        <td>Yes (Written)</td>
      </tr>
        <tr>
        <td><b>Phases covered</b></td>
        <td><b>Phase 1:</b> Reconnaissance & Footprinting<br><br>
            <b>Phase 2:</b> Scanning & Network Discovery<br><br>
            <b>Phase 3:</b> Risk Analysis & Report Writing<br>
      </tr>
  </table>  
## Executive Summary:
<p>In a five-day black-box penetration test of Mediroza Hospital's website, seven vulnerabilities were identified, including three critical ones.</p> 
<p>The most severe was a SQL injection flaw on the patient portal login page that allowed unauthorized access, exposing confidential patient lab reports and internal documents due to a publicly accessible backup folder. </p>
<p>Additional weaknesses included weak passwords for patient report PDFs and a username enumeration flaw. These issues could lead to a complete compromise of patient confidentiality and sensitive business data.</p> 
<p>Immediate recommendations include fixing the authentication bypass, securing the backup folder, and enhancing access control and encryption for patient records, with a follow-up test suggested after remediation.</p>
