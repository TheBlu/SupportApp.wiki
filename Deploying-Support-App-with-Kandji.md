# Introduction
Follow this guide to learn how to configure and deploy Support App with Kandji.

# Configuration
- Prepare the Configuration Profile for Support App. Make sure it is a complete .mobileconfig file with the proper structure. You can use tools such as [iMazing Profile Editor](https://imazing.com/profile-editor) to create the profile from a GUI.
- Log into your Kandji tenant
- Go to **Library** > **Add Library Item** > **Custom Profile** > **Add and configure**
<img height="600" alt="Screenshot_2025-08-26_at_15_05_44" src="https://github.com/user-attachments/assets/894b25d0-12cd-48fc-af93-1ed8666588aa" />

- Set a title, such as: _Support App Configuration_
- Set **Install on** to **Mac** and remove the other platforms
- Assign to an Assignment Map
- Scroll down and upload your .mobileconfig file
- Click **Save**

# Managed Login Item
As Support App is automatically launching at login by default, a Managed Login Item is required to make sure users are presented with a better notification about apps running in the background make sure users cannot disable the LaunchAgent in System Settings.
- Go to **Library** > **Add Library Item** > **Login & Background Items** > **Add and configure**
<img height="600" alt="Screenshot_2025-08-26_at_15_37_16" src="https://github.com/user-attachments/assets/d2313e69-1878-4502-a285-2a22d4d43eb6" />

- Set a title, such as: _Support App - Managed Login Item_
- Assign to an Assignment Map
- Click **Add Background Item**
  - Identifier Type: **Team Identifier** (most secure and checks against Identified Developers, but does grant all Root3 software as a side effect)
  - Identifier: **98LJ4XBGYK**
  - Comment: **Root3**
<img height="600" alt="Screenshot_2025-08-26_at_15_39_34" src="https://github.com/user-attachments/assets/12763676-4e2e-4421-8688-2b12d7f0e51a" />

- Click **Save**

# PPPC (Privileged Scripts and App Catalog only)
If you are planning to use Privileged Scripts which might access certain file locations or are you using the App Catalog integration, you must also apply a PPPC profile to grant permissions:
- Go to **Library** > **Add Library Item** > **Login & Background Items** > **Add and configure**
<img height="600" alt="Screenshot_2025-08-26_at_15_44_56" src="https://github.com/user-attachments/assets/b6fe3cbe-026e-429f-8561-2fbc56a9aacf" />

- Set a title, such as: _Support App - Privacy_
- Assign to an Assignment Map
- Click **Add app access**
  - Identifier type: **BundleID**
  - Identifier: `nl.root3.support`
  - Code requirement: `anchor apple generic and identifier "nl.root3.support" and (certificate leaf[field.1.2.840.113635.100.6.1.9] /* exists */ or certificate 1[field.1.2.840.113635.100.6.2.6] /* exists */ and certificate leaf[field.1.2.840.113635.100.6.1.13] /* exists */ and certificate leaf[subject.OU] = "98LJ4XBGYK")`
  - App or service: **SystemPolicyAllFiles** set to **Allow**
- Click **Add app access**
  - Identifier type: **Path**
  - Identifier: `/Library/PrivilegedHelperTools/nl.root3.support.helper`
  - Code requirement: `anchor apple generic and identifier "nl.root3.support.helper" and (certificate leaf[field.1.2.840.113635.100.6.1.9] /* exists */ or certificate 1[field.1.2.840.113635.100.6.2.6] /* exists */ and certificate leaf[field.1.2.840.113635.100.6.1.13] /* exists */ and certificate leaf[subject.OU] = "98LJ4XBGYK")`
  - App or service: **SystemPolicyAllFiles** set to **Allow**
<img height="600" alt="Screenshot_2025-08-26_at_15_49_59" src="https://github.com/user-attachments/assets/29b0edf8-31f5-4775-907a-f352f2ca520f" />

- Click **Save**

# App deployment
- Download the latest PKG release at https://github.com/root3nl/SupportApp/releases
- Go to **Library** > **Add Library Item** > **Custom Apps** > **Add and configure**
<img height="600" alt="Screenshot_2025-08-26_at_15_02_09" src="https://github.com/user-attachments/assets/81cac0a0-455b-44ed-b704-69444a758e63" />

- Set a title, such as: _Root3 Support App_. And add the icon if you want to also show the app in places such as Liftoff or Self Service
- Assign to an Assignment Map
- Choose the desired Installation setting, for example **Install once per device** or **Audit and enforce**. If using **Audit and enforce**, you can use the Audit script further down as an example
<img height="600" alt="Screenshot_2025-08-26_at_15_23_11" src="https://github.com/user-attachments/assets/91a4196b-c91f-4a36-b06b-20a75bc435b7" />

- Choose **Installer Package** and add the downloaded PKG
<img height="600" alt="Screenshot_2025-08-26_at_15_27_03" src="https://github.com/user-attachments/assets/cd281f92-98a8-4269-8b35-ff1f56afc2ae" />

- Leave all other settings as default and click **Save**

# Audit script
An sample Audit script when deploying Support App using the **Audit and enforce** method:

```
#!/bin/zsh --no-rcs

# Kandji - Support App - Audit and enforce
#
#
# Copyright 2025 Root3 B.V. All rights reserved.
#
# This script can be used in Kandji when deploying Support App and setting the
# Installation method to 'Audit and enforce'. It detects if Support App is still
# installed and tells Kandji to reinstall when it's not.
#
# REQUIREMENTS: -
#
# THE SOFTWARE IS PROVIDED BY ROOT3 B.V. "AS IS", WITHOUT WARRANTY OF ANY KIND,
# EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
# MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO
# EVENT SHALL ROOT3 B.V. BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
# WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR
# IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

# ------------------    edit the variables below this line    ------------------

# Enable debugging
#set -x

# Exit on error
#set -e

# Path to Support App
path_to_support_app="/Applications/Support.app"

# ---------------------    do not edit below this line    ----------------------

# Check if Support App is installed
if [[ -e "${path_to_support_app}" ]]; then
echo "Support App is installed"
  exit 0
else
echo "Support App is NOT installed"
  exit 1
fi
```