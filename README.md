# 🔐 BloodHound API Authentication Test

**Quick test script to verify API authentication is working correctly**

### **Method 1: Auto-Detection (Recommended | SharpHound Service Present)**
### **Method 2: Manual Mode (Testing Credentials | Needed: Tenant URL/Key & ID)**
---

## 📋 **Overview**

This standalone script tests **ONLY** the BloodHound API authentication functionality using HMAC signatures. 
It helps verify that your API credentials are configured correctly and can successfully authenticate to your BH tenant.

### **What It Does**

1. ✅ Auto-detects SharpHound service and configuration files
2. ✅ Reads tenant URL from `settings.json`
3. ✅ Reads API credentials from `auth.json`
4. ✅ Generates HMAC signature for authentication
5. ✅ Tests `/api/v2/self` endpoint with authentication
6. ✅ Reports success or provides detailed troubleshooting info

---

## ⚙️ **Requirements**

### **Server Requirements**

This script **MUST be run on a server with:**

- ✅ **SharpHound Service installed** (SHDelegator, SharpHound, or BloodHoundEnterprise)
- ✅ **settings.json configured** (contains BHE tenant URL)
- ✅ **auth.json configured** (contains API token ID and key)
- ✅ **PowerShell 5.1+**
- ✅ **Network connectivity** to your BHE tenant (port 443)

### **Standard File Locations**

The script auto-detects configuration files in these locations:

**For service account** (preferred):
```
C:\Users\<ServiceAccount>\AppData\Roaming\BloodHoundEnterprise\
  ├── settings.json
  └── auth.json
```

**Common alternative locations:**
```
C:\ProgramData\BloodHoundEnterprise\
$env:APPDATA\BloodHoundEnterprise\
$env:USERPROFILE\AppData\Roaming\BloodHoundEnterprise\
```

---

## 🚀 **Usage**

### **Method 1: Auto-Detection (Recommended)**

Run the script with no parameters - it will automatically find the service and configuration files:

```powershell
.\API_Authentication_Test.ps1
```

**What happens:**
1. Auto-detects SharpHound service (SHDelegator, SharpHound, etc.)
2. Identifies service account
3. Searches for `settings.json` and `auth.json` in service account profile
4. Reads credentials and tests API authentication

---

### **Method 2: Manual Mode (Testing Credentials)**

Use `-Manual` to test arbitrary credentials without needing configuration files:

```powershell
.\API_Authentication_Test.ps1 -Manual
```

**You'll be prompted for:**
- **Tenant URL**: `https://company.bloodhoundenterprise.io`
- **Token ID**: `your-token-id`
- **Token Key**: `your-token-key` (input hidden)

**Use cases:**
- ✅ Testing new API credentials before deployment
- ✅ Verifying credentials for a different tenant
- ✅ Troubleshooting without modifying production config files
- ✅ Testing from a machine without SharpHound installed

---

### **Method 3: Custom Paths**

Specify custom paths to configuration files:

```powershell
# Custom paths
.\API_Authentication_Test.ps1 -SettingsPath "C:\Custom\Path\settings.json" -AuthPath "C:\Custom\Path\auth.json"

# Custom service account
.\API_Authentication_Test.ps1 -ServiceAccount "DOMAIN\gMSA_Account$"

# Combine options
.\API_Authentication_Test.ps1 -SettingsPath "D:\Config\settings.json" -ServiceAccount "CONTOSO\SHCollector$"
```

---

## 📊 **Example Output**

### **Successful Authentication**

```
========================================
 API Authentication Fix - Test
========================================

[AUTO-DETECT] Found service: SHDelegator
[AUTO-DETECT] Service account: NT SERVICE\t0_gMSA_SHSA$
[AUTO-DETECT] Found settings.json: C:\Users\t0_gMSA_SHSA$\AppData\Roaming\BloodHoundEnterprise\settings.json
[AUTO-DETECT] Found auth.json: C:\Users\t0_gMSA_SHSA$\AppData\Roaming\BloodHoundEnterprise\auth.json

STEP 1: Reading settings.json
  Path: C:\Users\t0_gMSA_SHSA$\AppData\Roaming\BloodHoundEnterprise\settings.json
  [PASS] Valid JSON
  [PASS] RestEndpoint found: https://company.bloodhoundenterprise.io

STEP 2: Reading auth.json
  Path: C:\Users\t0_gMSA_SHSA$\AppData\Roaming\BloodHoundEnterprise\auth.json
  [PASS] Valid JSON
  [PASS] TokenID found (property: 'TokenID'): abc12345...
  [PASS] Token found (property: 'Token'): ***hidden***

STEP 3: Normalizing URL
  Original: https://company.bloodhoundenterprise.io
  Normalized: https://company.bloodhoundenterprise.io

STEP 4: Testing /api/v2/self (with HMAC auth)
  URL: https://company.bloodhoundenterprise.io/api/v2/self
  Generating HMAC signature...
  Signature: hGx5r2KpN7qM8wQ3...
  Sending authenticated request...

  SUCCESS!

  Authenticated as: user@company.com

  API authentication is working correctly!

========================================
 Test Complete
========================================
```

### **Failed Authentication (401)**

```
STEP 4: Testing /api/v2/self (with HMAC auth)
  URL: https://company.bloodhoundenterprise.io/api/v2/self
  Generating HMAC signature...
  Signature: xYz9a3BcD4eF5...
  Sending authenticated request...

  FAILED!

  Error: The remote server returned an error: (401) Unauthorized.

  401 Unauthorized - Possible causes:
    1. Invalid Token ID or Token Key
    2. Token has expired or been revoked
    3. Time synchronization issue

  Troubleshooting:
    - Check time sync: w32tm /query /status
    - Resync time: w32tm /resync /rediscover
    - Verify Token and TokenID in auth.json
    - Generate new API token in BHE console
```

---

## 🛠️ **Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `-Manual` | Switch | **NEW!** Run in manual mode - prompts for tenant URL, token ID, and token key |
| `-SettingsPath` | String | Custom path to `settings.json` file |
| `-AuthPath` | String | Custom path to `auth.json` file |
| `-ServiceAccount` | String | Manually specify service account (e.g., `"DOMAIN\gMSA$"`) |

---

## 🔍 **Troubleshooting**

### **Error: "Could not find settings.json"**

**Cause:** Configuration files not in expected locations

**Solution:**
```powershell
# Check if service is running
Get-Service *Sharp* | Select Name, Status, StartName

# Find service account profile
$account = (Get-WmiObject Win32_Service -Filter "Name='SHDelegator'").StartName
Write-Host "Service Account: $account"

# Manually specify path
.\API_Authentication_Test.ps1 -SettingsPath "C:\Actual\Path\settings.json"
```

---

### **Error: "401 Unauthorized"**

**Possible Causes:**
1. Invalid or expired API token
2. Time synchronization issue
3. Incorrect token ID or key

**Solutions:**

**Check time synchronization:**
```powershell
# Check current time sync status
w32tm /query /status

# Force time resync
w32tm /resync /rediscover
```

**Verify auth.json contents:**
```powershell
# Check auth.json exists and is readable
Get-Content "C:\Users\<ServiceAccount>\AppData\Roaming\BloodHoundEnterprise\auth.json" | ConvertFrom-Json
```

**Generate new API token:**
1. Log into BloodHound Enterprise console
2. Go to **Administration** → **API Keys**
3. Create new token
4. Update `auth.json` with new credentials

---

### **Error: "403 Forbidden"**

**Cause:** Valid credentials but insufficient API permissions

**Solution:**
- Verify the API token has appropriate permissions in BHE
- Check token is not restricted to specific IP addresses
- Verify token is not read-only if write access needed

---

### **Error: "Connection timeout" or "Unable to connect"**

**Possible Causes:**
1. Network connectivity issue
2. Firewall blocking port 443
3. Proxy configuration required
4. Incorrect tenant URL

**Solutions:**

**Test network connectivity:**
```powershell
# Test HTTPS connectivity
Test-NetConnection -ComputerName company.bloodhoundenterprise.io -Port 443

# Test DNS resolution
Resolve-DnsName company.bloodhoundenterprise.io
```

**Check proxy settings:**
```powershell
# Check system proxy
netsh winhttp show proxy

# Test with manual mode (bypasses config files)
.\API_Authentication_Test.ps1 -Manual
```

---

## 📝 **Configuration File Examples**

### **settings.json**

```json
{
  "RestEndpoint": "https://company.bloodhoundenterprise.io",
  "Domains": [
    {
      "name": "CONTOSO.LOCAL",
      "collectedOU": []
    }
  ],
  "IntervalSeconds": 21600
}
```

**Required property:** `RestEndpoint` (capitalized)

---

### **auth.json**

```json
{
  "TokenID": "abc123def456ghi789",
  "Token": "your-secret-token-key-here"
}
```

**Required properties:**
- `TokenID` or `id` (capitalized preferred)
- `Token` or `key` (capitalized preferred)

**Note:** Script checks capitalized properties first, then falls back to lowercase

---

## 🎯 **Use Cases**

### **1. Verify New Installation**
```powershell
# After installing SharpHound, verify API auth works
.\API_Authentication_Test.ps1
```

### **2. Test New Credentials**
```powershell
# Test new API token before deploying to production
.\API_Authentication_Test.ps1 -Manual
```

### **3. Troubleshoot Collection Failures**
```powershell
# Isolate whether API auth is the issue
.\API_Authentication_Test.ps1
```

### **4. Validate Configuration After Migration**
```powershell
# After migrating to new tenant
.\API_Authentication_Test.ps1 -SettingsPath "C:\Migration\settings.json"
```

### **5. Test from Different Server**
```powershell
# Test credentials without installing SharpHound
.\API_Authentication_Test.ps1 -Manual
```

---

## 🔐 **Security Notes**

### **Manual Mode Security**

When using `-Manual` mode:
- ✅ Token key input is **hidden** (uses `Read-Host -AsSecureString`)
- ✅ Token key is **zeroed** from memory after use
- ✅ Only first 8 characters of Token ID shown in output
- ✅ Token key never displayed in output (`***hidden***`)

### **File Permissions**

Ensure configuration files have appropriate permissions:
```powershell
# Check file permissions
Get-Acl "C:\Users\<ServiceAccount>\AppData\Roaming\BloodHoundEnterprise\auth.json" | Format-List

# auth.json should only be readable by:
# - Service account
# - Administrators
# - SYSTEM
```

---

## ⚠️ **Important Notes**

1. **Run on SharpHound Server**: This script is designed to run on the server where SharpHound/SHDelegator is installed

2. **Service Account Profile**: Configuration files are typically in the service account's profile, not the logged-in user's profile

3. **Time Synchronization**: HMAC authentication requires accurate time synchronization (within ~5 minutes)

4. **HTTPS Required**: BHE API requires HTTPS connection (port 443)

5. **Network Access**: Ensure the server can reach your BHE tenant URL

---

## 📚 **Related Documentation**

- BloodHound Enterprise API Documentation: https://support.bloodhoundenterprise.io/
- HMAC Authentication: https://en.wikipedia.org/wiki/HMAC
- BloodHound Configuration Guide: https://bloodhound.specterops.io/

---

## 🆘 **Getting Help**

**If this test fails:**

1. ✅ Check time synchronization
2. ✅ Verify network connectivity to BHE tenant
3. ✅ Regenerate API token in BHE console
4. ✅ Check `auth.json` and `settings.json` format
5. ✅ Review firewall/proxy settings
6. ✅ Try `-Manual` mode to isolate configuration file issues

**Still having issues?**
- Contact SpecterOps Support: support@specterops.io
- Check BloodHound documentation: https://support.bloodhoundenterprise.io/

---

**Version:** 1.0  
**Last Updated:** February 2026  
**Author:** SpecterOps BloodHound Team
