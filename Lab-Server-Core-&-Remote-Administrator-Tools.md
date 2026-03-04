
Gpo drive mapping summary · MD
Copy

# Mapping Network Drives with Group Policy

**Source:** [Active Directory Pro](https://activedirectorypro.com/map-network-drives-with-group-policy/) by Robert Allen

---

## Steps

1. Open **Group Policy Management Console** (GPMC)
2. Right-click your users OU → **Create a GPO in this domain, and Link it here**
3. Name the GPO (e.g., "Mapping Drive")
4. Right-click the GPO → **Edit**
5. Go to **User Configuration → Preferences → Windows Settings → Drive Maps**
6. Right-click → **New → Mapped Drive**

### General Tab

- **Action:** Update
- **Location:** `\\FS01-yourname\Sales`
- **Drive Letter:** S:
- **Reconnect:** Checked
- **Label as:** Sales

### Common Tab

- Check **Run in logged-on user's security context**
- Check **Item-level targeting**
- Click **Targeting** → **New Item** → **Security Group** → look for **Sales-Users**

### Apply Policy

- Run `gpupdate /force` on the client
- **Log off and log back on**
- Verify with `gpresult /r`