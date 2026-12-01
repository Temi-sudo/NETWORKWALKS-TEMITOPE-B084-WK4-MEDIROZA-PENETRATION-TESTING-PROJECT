# NETWORKWALKS-TEMITOPE-B084-WK4-MEDIROZA-PENETRATION-TESTING-PROJECT
  ## Website Penetration Test Report
  ## 🧩 OFFENSIVE SECURITY ASSESSMENT REPORT
  ### 

## Project Scope:
<p>This was a five-day penetration test of the Mediroza Hospital website, authorized by the client.</p>
<table>
      <tr>
        <th>Item</th>
        <th>Detail</th>
      </tr>
      <tr>
        <td><b>Pentester Name</b></td>
        <td><b>Temitope Adekunle Ogunji</b></td>
      </tr>
      <tr>
        <td><b>Program / Cohort	</b></td>
        <td>B084 — Networkwalks Cybersecurity & Ethical Hacking</td>
      </tr>
        <tr>
        <td><b>Date	</b></td>
        <td>1st December 2026</td>
      </tr>
        <tr>
        <td><b>Authorized Target:</b></td>
        <td>https://medirozahospital.com</td>
      </tr>
        <tr>
        <td><b>Authorized by:</b></td>
        <td>Client (Mediroza General Hospital)</td>
      </tr>
        <tr>
      <td><b>Authorization Type</b></td>
        <td>Written</td>
      </tr>
        <tr>
        <td><b>Duration</b></td>
        <td>5 days</td>
      </tr>
      <tr>
        <td><b>In scope</b></td>
        <td>Penetration test: <br>identify vulnerabilities, <br>exploit them to demonstrate real impact, <br>and document all findings in a professional report.</td>
      </tr>
      <tr>
        <td><b>Out of scope</b></td>
        <td>Domain target only. <br>No social engineering. <br>No denial of service. <br>No testing outside the agreed scope.</td>
      </tr>
      <tr>
        <td><b>Test type</b></td>
        <td>Full black-box penetration test</td>
      </tr>
  </table>
  
## 01 Executive Summary:
<p>In a five-day black-box penetration test of Mediroza Hospital's website, seven vulnerabilities were identified, including three critical ones.</p> 
<p>The most severe was a SQL injection flaw on the patient portal login page that allowed unauthorized access, exposing confidential patient lab reports and internal documents due to a publicly accessible backup folder. </p>
<p>Additional weaknesses included weak passwords for patient report PDFs and a username enumeration flaw. These issues could lead to a complete compromise of patient confidentiality and sensitive business data.</p> 
<p>Immediate recommendations include fixing the authentication bypass, securing the backup folder, and enhancing access control and encryption for patient records, with a follow-up test suggested after remediation.</p>

## 02. Methodology
<p>This document describes a black-box penetration test following a standard methodology: reconnaissance, discovery, exploitation, and impact demonstration using tools from Kali Linux together with Networkwalks' own cracking utilities.</p>
Key activities included:<br>
<p><b>Reconnaissance:</b> Using <code>curl</code> to request <b>/robots.txt</b> on target revealed confidential patient lab reports not linked elsewhere.</p>
<p><b>File Retrieval and Decryption:</b> <b>PDF files</b> were retrieved, hashed, and their password extracted using <b>Networkwalks' tools. </b>The <code>qpdf</code> tool was used with the recovered passwords to decrypt each PDF into an unprotected copy.</p>
<p><b>Metadata and Content Analysis:</b> <code>exiftool</code> analyzed the decrypted files for sensitive metadata.</p>
<p><b>Authentication Testing:</b> <b>SQL injection</b> was tested on the patient portal login, by using a crafted username <code>admin'--</code> with an arbitrary password, which bypassed authentication entirely.</p>
<p><b>Post-exploitation Discovery:</b> Access to the server revealed a misconfigured resources, uncovering a backup directory <code>/old</code>  containing a full database backup in plain text.</p>
<p>All steps were executed manually and findings were confirmed before recording.</p>

## 03. Findings and Proof of Exploitation
### Finding 1: Sensitive files disclosed via robots.txt
* Description: robots.txt on the target domain publicly listed paths to confidential patient lab report PDFs, which were not otherwise linked or access-controlled.
* Steps to reproduce:
  <ol type="1">
  <li>Requested /robots.txt on the target domain using curl.</li>
  <li>Identified disallowed/listed paths pointing to patient lab report files.</li>
  <li>Retrieved the files directly from those paths.</li>
  </ol>  
* Proof of exploitation: 3 patient lab report PDFs retrieved. (Redact patient names, patient IDs and lab results before including file content or screenshots here — see note below.)
* Affected asset: Login portal / document storage path on medirozahospital.com (exact paths to be added)
### Finding 2: Weak PDF encryption, crackable password
* Description: The retrieved PDF files were encrypted, but the protection was crackable.
* Steps to reproduce:
  <ol type="1">
  <li> Computed the file hash with Networkwalks Hash Calculator.</li>
   <li> Cracked the password from the hash using Networkwalks Password Cracker.</li>
    <li>  Used qpdf with the recovered password to decrypt each PDF into a new, unprotected file.</li>
  </ol>
* Proof of exploitation: All 3 PDFs decrypted successfully. (Encryption type/version and cracked password strength to be added; do not include the actual recovered password or decrypted patient content in the report.)
### Finding 3: Sensitive metadata and internal data exposed
* Description: Metadata and/or content in the decrypted files exposed staff salary information and shareholder details, beyond what the patient lab reports should have contained.
* Steps to reproduce:
   <ol type="1">
  <li> Ran exiftool against the decrypted PDFs.</li>
   <li> Reviewed metadata and document content for sensitive fields.</li>
* Proof of exploitation: Staff salary and shareholder details found in file metadata/content. (Field names and structure can be shown; redact actual names and figures.)
### Finding 4: SQL injection authentication bypass on login
* Description: The patient portal login page did not sanitize input, allowing a classic SQL injection string to bypass authentication entirely.
* Steps to reproduce:
   <ol type="1">
  <li> Navigated to the patient portal login page.</li>
  <li>  Entered admin'-- as the username and an arbitrary password.</li>
  <li>  The trailing -- commented out the password check in the underlying SQL query, and the application granted access without valid credentials.</li>
* Proof of exploitation: Authenticated into the patient portal as admin with no valid password. Screenshot on file.
* Affected asset: patient/login.php
* Root cause: User input concatenated directly into a SQL query instead of using parameterized queries/prepared statements.
### Finding 5: Forgotten backup folder with directory listing exposing database backup
* Description: A backup folder (old/) was discoverable and had directory listing enabled, exposing a full database backup file in plain text.
* Steps to reproduce:
   <ol type="1">
  <li>   Located the old/ directory on the target domain.</li>
   <li>  Directory listing was enabled, showing all files inside, including mediroza_db_backup_2019.sql.</li>
  <li>  Downloaded and opened the SQL file, finding staff salary and shareholder data stored in plain text.</li>
* Proof of exploitation: Database backup downloaded directly; contents readable without any further exploitation. (Redact actual salary figures, names and shareholder details before including excerpts here.)
* Affected asset: old/mediroza_db_backup_2019.sql
 ## 04. Risk Analysis / Impact
  <table>
      <tr>	
        <th>#</th>
        <th>Vulnerability</th>
        <th>Location</th>
        <th>Outcome</th>   
          <th>Risk</th>     
      </tr>
      <tr>
        <td>1</td>
        <td><b>Username enumeration on login page</b></td> 			
        <td>patient/login.php</td>
        <td>Attacker can confirm valid usernames, narrowing the field for brute-force or credential-stuffing attacks</td>    
        <td>Medium</td>   
      </tr>
      <tr>
        <td>2</td>
        <td><b>SQL injection login bypass</b></td>
        <td>patient/login.php</td>
        <td>
Attacker bypasses authentication entirely and gains access to the patient portal without valid credentials</td>  
      <td>Critical</td>   
      </tr>
        <tr>
        <td>3</td>
        <td><b>Encrypted PDFs accessible after login bypass</b></td>
        <td>patient/reports/</td>
        <td>Confidential patient lab reports can be downloaded by an unauthenticated/unauthorized party once login is bypassed</td>      
              <td>High</td>   
      </tr>
        <tr>
        <td>4</td>
        <td><b>Weak PDF passwords crackable with a wordlist</b></td> 			
        <td>patient_report_*.pdf</td>
        <td>Encryption on patient reports is defeated quickly, exposing full report contents</td>
              <td>High</td>   
      </tr>
        <tr>
        <td>5</td>
        <td><b>Sensitive metadata left in patient PDF files</b></td> 
        <td>patient_report_3.pdf</td>
        <td>Document metadata reveals additional sensitive information beyond the report's intended content
        </td>
        <td>Medium</td>   
      </tr>
        <tr>
      <td>6</td>
        <td><b>Forgotten backup folder with directory listing enabled</b></td> 	
        <td>old/</td>
        <td>Entire directory of old backup files is browsable and downloadable by anyone</td>
              <td>Critical</td>   
      </tr>
    <tr>
      <td>6</td>
        <td><b>Confidential staff salaries and shareholder data in plain text</b></td> 	
        <td>old/mediroza_db_backup_2019.sql/</td>
        <td>Full database backup, including staff salary and shareholder data, is exposed in plain text to anyone who finds the folder</td>
    <td>Critical</td>   
      </tr>
  </table>

  Risk Level Key: 🔴 Critical | 🟠 High | 🟡 Medium<br>
  Basis for ratings<br>
<b>Critical:</b> leads directly to full authentication bypass, or exposes an entire dataset (database backup, directory of files) with no further exploitation needed.<br>
<b>High:</b> exposes specific confidential records (patient reports) once a prior step is completed, or defeats a control meant to protect them.<br>
<b>Medium:</b>  aids an attacker (enumeration, metadata) but requires further steps or doesn't by itself expose confidential data.<br>

## 05. Recommendations and Remediation
1.  Rebuild the login page to use parameterized queries or prepared statements, and show one generic error message for any failed login, so SQL injection and username enumeration are both closed off.<br>
2.  Disable directory listing on all web-accessible folders and remove the old/ backup folder from the web root entirely, moving database backups to encrypted, access-restricted storage instead.<br>
3.  Move patient report PDFs behind proper session-based access control outside the web root, and replace the weak, wordlist-crackable password scheme with strong, unique passwords or stronger document encryption.<br>
4.  Strip metadata from every patient PDF before it is distributed (for example, with exiftool -all=), and make this an automatic step in report generation rather than a manual one.<br>
5.  Re-test the login portal, PDF storage and backup folder after these fixes are applied to confirm all seven findings are fully resolved before the site is considered safe.<br>





Basis for ratings
• 
  <p>The dangers listed above are observations based on footprinting and scanning efforts, not known vulnerabilities.</p>
