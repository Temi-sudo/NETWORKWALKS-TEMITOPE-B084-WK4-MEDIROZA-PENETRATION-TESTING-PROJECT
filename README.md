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

 ## 5. Risk Analysis / Impact
  <table>
      <tr>	
        <th>#</th>
        <th>Technical Finding</th>
        <th>Evidence / Observation</th>
        <th>Potential Impact</th>   
          <th>Severity</th>     
      </tr>
      <tr>
        <td>1</td>
        <td><b>Web technology information exposed</b></td>
        <td>WhatWeb identified WordPress <code>7.1.5</code> & WP Download Manager <code>.3.80</code>;<br> DNSRecon exposed <code>BIND 9.16.50-RH</code></td>
        <td>Attackers can exploit exposed technology and version information to discover software <br>that requires security evaluation, allowing them to compare specific software versions <br>to public CVE exploit databases.</td>  
      <td>🟠 Medium</td>   
      </tr>
      <tr>
        <td>2</td>
        <td><b>Server IP address identifiable</b></td> 			
        <td>Nslookup resolved the domain to 192.232.216.135</td>
        <td>Provides information about the network location of the web service</td>    
            <td>🟡 Low</td>   
      </tr>
        <tr>
        <td>3</td>
        <td><b>HTTP technical information exposed</b></td>
        <td>Curl returned HTTP response headers and exposed /wp-json/</td>
        <td>May assist technology fingerprinting and further enumeration</td>      
              <td>🟡 Low</td>   
      </tr>
        <tr>
        <td>4</td>
        <td><b>WAF technology identifiable</b></td> 			
        <td>Wafw00f identified ModSecurity (SpiderLabs)</td>
        <td>Reveals information about the web application’s security architecture</td>
              <td>🟡 Low</td>   
      </tr>
        <tr>
        <td>5</td>
        <td><b>DNS infrastructure information exposed</b></td> 
        <td>DNSRecon identified DNS, mail, and service-related records</td>
        <td>DNS information can help build a broader infrastructure profile</td>
              <td>🟠 Medium</td>   
      </tr>
        <tr>
      <td>6</td>
        <td><b>Multiple live hosts visible on local network</b></td> 	
        <td>Zenmap identified four live hosts in the example network, <br>discovered 3 live nodes on 192.168.43.0/24 and open ports 135, 139, 445/tcp</td>
        <td>Unknown or unauthorized devices may potentially be present on a network</td>
              <td>🟠 Medium</td>   
      </tr>
  </table>

  Risk Level Key: 🔴 Critical | 🟠 Medium | 🟡 Low<br>
  <p>The dangers listed above are observations based on footprinting and scanning efforts, not known vulnerabilities.</p>
