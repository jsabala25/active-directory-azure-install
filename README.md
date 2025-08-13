<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

  <h1>Active Directory Lab — Azure VM &amp; User Provisioning</h1>
      <p><strong>Summary:</strong> Provision an Azure Windows Server VM, install Active Directory Domain Services (AD DS), promote the VM to a Domain Controller (DC), create an Organizational Unit (OU), and provision a domain user.</p>
    </header>

  <nav aria-label="Table of contents">
      <strong>Table of contents</strong>
      <ul>
        <li><objective>Objective</li>
        <li><prerequisites>Prerequisites</li>
        <li><architecture>High-level architecture</li>
        <li><steps>Step-by-step</li>
        <li><powershell>PowerShell examples</li>
        <li><checklist>Verification checklist</li>
        <li><troubleshooting>Troubleshooting</li>
        <li><security>Security considerations</li>
        <li><learned>What I learned / Next steps</li>
        <li><commit>Suggested commit / PR</li>
      </ul>
    </nav>

   <section id="objective">
      <h2>Objective</h2>
      <p>Deploy an Azure Windows Server VM to run AD DS, configure a static private IP for DNS stability, promote the server to a Domain Controller (new forest for lab), create an OU, and add a user account — demonstrating the typical user provisioning workflow for your GitHub portfolio.</p>
    </section>

  <section id="prerequisites">
      <h2>Prerequisites</h2>
      <ul>
        <li>Azure subscription with permissions to create Resource Groups, Virtual Networks, NICs, and VMs.</li>
        <li>Familiarity with RDP and Windows Server administration.</li>
        <li>Basic PowerShell knowledge (recommended for automation).</li>
        <li>Secure password storage (do <strong>not</strong> commit secrets to the repo).</li>
      </ul>
    </section>

  <section id="architecture">
      <h2>High-level architecture</h2>
      <ul>
        <li><strong>Resource Group</strong> — groups lab resources.</li>
        <li><strong>Virtual Network (VNet) + Subnet</strong> — isolates lab network.</li>
        <li><strong>Network Interface (NIC)</strong> with a <strong>static private IP</strong> — required for AD/DNS stability.</li>
        <li><strong>Windows Server VM</strong> — runs AD DS and AD-integrated DNS.</li>
      </ul>
    </section>

  <section id="steps">
      <h2>Step-by-step (recommended workflow)</h2>
      <p><em>Use Azure Portal, Azure CLI, or PowerShell. This is an actionable, reproducible flow.</em></p>

  <h3>1. Create Azure infrastructure</h3>
      <ol>
        <li>Create a Resource Group (example: <code>rg-ad-lab</code>).</li>
        <img width="1583" height="770" alt="image" src="https://github.com/user-attachments/assets/35b60147-8c6a-4cd6-b14c-fd7537e0cecc" />
        <li>Create a Virtual Network and subnet for domain hosts.</li>
        <img width="1600" height="720" alt="image" src="https://github.com/user-attachments/assets/62f14d88-4272-41f7-82fb-592bb354b4e2" />
        <li>Create a Windows Server VM in that subnet; attach a NIC.</li>
        <img width="1600" height="459" alt="image" src="https://github.com/user-attachments/assets/90aace49-c11e-44cc-a068-f2906ba5c428" />
        <li>Configure NSG rules to allow RDP (TCP 3389) only from your admin IP (restrict access).</li>
        <img width="1166" height="312" alt="image" src="https://github.com/user-attachments/assets/d364355a-f0e0-4ce5-ad14-aa60e13948f4" />
      </ol>

   <h3>2. Assign a static private IP to the NIC</h3>
      <p>In Azure Portal: <strong>VM → Networking → Network interface → IP configurations → Private IP assignment → Static</strong>. Pick an IP in your subnet range. A static private IP keeps DNS pointing to the correct server and avoids AD issues.</p>
<img width="574" height="234" alt="image" src="https://github.com/user-attachments/assets/eaf0f79a-e374-4321-8558-93ecea9d3204" />
   <h3>3. Connect to the VM</h3>
      <p>RDP into the VM using the admin account created during provisioning.</p>

  <h3>4. Install Active Directory Domain Services (AD DS)</h3>
      <p>Via Server Manager: <em>Add roles and features → Active Directory Domain Services</em> (+ Management Tools). Or use the PowerShell example below.</p>
<img width="1183" height="476" alt="image" src="https://github.com/user-attachments/assets/f7acb193-add3-41f3-b526-4c020569d6d6" />
<img width="1127" height="701" alt="image" src="https://github.com/user-attachments/assets/05c1bd46-d231-4c7f-9418-5e967750153a" />

   <h3>5. Promote to Domain Controller</h3>
      <ol>
        <li>From Server Manager post-install tasks: <em>Promote this server to a domain controller</em>.</li>
        <img width="436" height="158" alt="image" src="https://github.com/user-attachments/assets/417f1b0e-fbaf-45a2-8c81-36885a90fd0b" />
        <li>Create a new forest for a lab (e.g., <code>corp.local</code>).</li>
        <img width="802" height="610" alt="image" src="https://github.com/user-attachments/assets/89c42419-8115-4126-98b6-10eaa575523c" />
        <li>Set a secure DSRM (Directory Services Restore Mode) password and store it safely.</li>
        <li>Install DNS if prompted; finish the wizard and reboot when required.</li>
      </ol>

  <h3>6. Verify AD and DNS</h3>
      <p>After reboot, open <strong>Active Directory Users and Computers (ADUC)</strong> and <strong>DNS Manager</strong> to confirm default containers and DC DNS records exist.</p>

  <h3>7. Create an OU</h3>
      <p>In ADUC: right-click the domain → <strong>New → Organizational Unit</strong>. Example name: <code>Staff</code> or <code>IT</code>.</p>
      <img width="1112" height="681" alt="image" src="https://github.com/user-attachments/assets/d8491d63-fcc8-4594-8103-d10ddc2b14d5" />
  <h3>8. Create a user account</h3>
      <p>In ADUC (inside the OU): right-click → <strong>New → User</strong>. Fill required attributes, set a temporary password, and enable <em>User must change password at next logon</em>.</p>
<img width="548" height="478" alt="image" src="https://github.com/user-attachments/assets/dd8eca9c-b3ee-44b2-9895-17eb1c326f8b" />

   <section id="powershell">
      <h2>PowerShell quick commands (examples)</h2>
     <img width="1012" height="219" alt="image" src="https://github.com/user-attachments/assets/9d5bc6e3-e353-43a9-b72d-ac6f786c1e53" />
      <p>Run these on the target server (as Administrator) or from a management host with RSAT installed.</p>

  <h4>Install AD DS role</h4>
      <pre><code>Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools</code></pre>

   <h4>Create an Organizational Unit</h4>
      <pre><code>New-ADOrganizationalUnit -Name "Staff" -Path "DC=corp,DC=local"</code></pre>

   <h4>Create a new user and require password change at next logon</h4>
      <pre><code>$pwd = ConvertTo-SecureString "P@ssw0rd!" -AsPlainText -Force

New-ADUser -Name "John Doe" -GivenName "John" -Surname "Doe" -SamAccountName "jdoe" -UserPrincipalName "jdoe@corp.local" `
  -Path "OU=Staff,DC=corp,DC=local" -AccountPassword $pwd -Enabled $true

Set-ADUser -Identity "jdoe" -ChangePasswordAtLogon $true</code></pre>

  <p class="muted"><strong>Important:</strong> Replace domain names and passwords. Never store plaintext credentials in source control.</p>
    </section>

   <section id="checklist">
      <h2>Verification checklist</h2>
      <ul class="checklist">
        <li>Resource Group created.</li>
        <li>VNet and subnet created.</li>
        <li>VM provisioned and reachable via RDP.</li>
        <li>NIC configured with static private IP.</li>
        <li>AD DS role installed.</li>
        <li>Server promoted to Domain Controller and DNS installed.</li>
        <li>DSRM password stored securely.</li>
        <li>OU created.</li>
        <li>Test user account created.</li>
      </ul>
    </section>

   <section id="troubleshooting">
      <h2>Troubleshooting &amp; notes</h2>
      <ul>
        <li><strong>RDP unreachable:</strong> check NSG inbound rules, Azure routes, and local Windows Firewall; ensure RDP service is running.</li>
        <li><strong>Promotion to DC fails:</strong> ensure server has a stable static IP and can resolve itself; check Event Viewer → Directory Service/DNS logs.</li>
        <li><strong>DNS problems:</strong> AD depends on DNS—confirm the DC's IP is the VM NIC primary DNS and SRV/A records exist.</li>
        <li><strong>Replication issues (multi-DC):</strong> run <code>repadmin /replsummary</code> and verify site/subnet configuration.</li>
        <li><strong>PowerShell errors:</strong> run as Administrator and import the <code>ActiveDirectory</code> module; install RSAT on management hosts if needed.</li>
      </ul>
    </section>

   <section id="security">
      <h2>Security considerations</h2>
      <ul>
        <li>Restrict RDP to admin IP ranges or use Azure Bastion / VPN for access.</li>
        <li>Use strong DSRM/admin passwords and store them in a secure vault (Azure Key Vault, password manager).</li>
        <li>For production, deploy multiple DCs across availability zones and configure backups.</li>
      </ul>
    </section>

   <section id="learned">
      <h2>What I learned — Challenges — Next steps</h2>
      <h3>What I learned</h3>
      <ul>
        <li>Provisioning Azure networking and VMs for identity services.</li>
        <li>Importance of static private IPs for DC and DNS stability.</li>
        <li>AD DS installation, DC promotion, and user provisioning basics.</li>
      </ul>
</body>
</html>
