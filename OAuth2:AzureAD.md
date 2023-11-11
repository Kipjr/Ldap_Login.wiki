
# Azure App Registration
Go to [Azure App Registration](https://entra.microsoft.com)
## Overview
- Contains info required later in the process. Click on **Endpoints** to get the endpoints for Azure
![image](https://github.com/Kipjr/Ldap_Login/assets/12066560/dc1adf82-9ec6-4605-9a1d-4d163dac695d)
## Authentication
- Set the redirect URL
  - `https://<piwigo_url>/admin.php?page=plugin&section=Ldap_Login/azure/callback.php`
![image](https://github.com/Kipjr/Ldap_Login/assets/12066560/baf7eef3-d9bb-4e44-be7e-482f08caef68)
## Certificate & Secrets
- Create a secret and enter the contents to the plugin configuration page
![image](https://github.com/Kipjr/Ldap_Login/assets/12066560/a8805b83-f2bf-49cd-ac54-71dda6261110)
## Token configuration
- Choose either **Security Groups** or **Groups assigned to application**
![image](https://github.com/Kipjr/Ldap_Login/assets/12066560/20cf8e9b-cfdb-4464-8b36-4d3a4dddba2a)
## API Permissions
- Set these permissions
![image](https://github.com/Kipjr/Ldap_Login/assets/12066560/11d4bdd0-79ae-4f2a-9ca5-26a13162152f)
## App Roles
- Only required if you've chosen **Groups assigned to application**
![image](https://github.com/Kipjr/Ldap_Login/assets/12066560/9a6e8924-8c11-4656-8bc9-bf55373062fa)

# Azure Enterprise App
Go to [Enterprise applications](https://entra.microsoft.com)
## Users & Groups
- If you're using **Groups assigned to application**, assign here the groups / users to the roles
![image](https://github.com/Kipjr/Ldap_Login/assets/12066560/fa10e486-f72a-40c6-933e-0fe266e062b8)


# Piwigo Configuration
Go to _https://piwigo_url/admin.php?page=plugin-Ldap_Login-configuration_ and set **Auth settings** to **Azure**
- Fill in the required fields
  - From **Overview**:
    - Tenant ID
    - Client ID
  - From **Overview/Endpoints**:
    - Authorization URL
    - Access Token URL
    - Resource URL (+[Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer))
      - Use _https://graph.microsoft.com/beta/me?$select=*_ to find all attributes
      - Limit the amount of attributes with https://graph.microsoft.com/v1/me?$select=<attribute1\>,\<attribute2\> (principle of least privilege)
    - JWKS URL (can be found when opening the **OpenID Connect metadata document**)
  - From **Authentication**:
    - Redirect URI
  - From **Certificates & Secrets**:
    - Client Secret (Caution: Can only be viewed once)
  - From **Token Configuration**:
    - Claim name
      - Can be **roles** or **groups**
  - From **API permissions**:
    - Scopes
  - From Resource URL above you can deduct/retrieve the required  **User identifier**
    - onPremisesSamAccountName
    - mail
  - If using **roles**, then from **App roles** add the values of each role
  - If using **groups**, then from **Token configuration** add the specific value for each group
![image](https://github.com/Kipjr/Ldap_Login/assets/12066560/f627a18a-02b5-42fc-9148-41088a69d403)
