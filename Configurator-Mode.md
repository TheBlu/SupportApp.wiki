# Introduction
Starting with Support App 3.0, the easiest way to configure it is using its built-in Configurator Mode which allows you to visualize the app, quickly try different layouts, iterate on previous configurations and export the result to a property list of .mobileconfig file to directly upload into your Device Management Service.

# What is Configurator Mode
Configurator Mode is a special mode in Support App which puts the app in an edit mode where administrators can add/remove rows, add/edit/remove items or configure other settings. When enabled, it loads the current local configuration or managed configuration. It is designed to make configuring Support App as easy as possible and compatible with any Device Management Service.

# How to enable Configurator Mode
To enable Configurator Mode, right-click or option-click on the Support App menu bar icon and choose "Configurator Mode". Support App will open in Configurator Mode in editable state.

<img height="400" alt="enable_configurator_mode" src="https://github.com/user-attachments/assets/74055c97-dccd-4a93-aab4-510052a0e8a5" />
<img height="400" alt="configurator_mode_complete" src="https://github.com/user-attachments/assets/2f9e98ef-199b-43ee-92a2-dcff04d1e91c" />

# Where are settings saved
Configurator Mode is built on UserDefaults and saves the configuration to the user's preference: `/Users/USERNAME/Library/Containers/nl.root3.support/Data/Library/Preferences/nl.root3.support.plist`. When enabled, it loads the settings hierarchically from UserDefaults or combines these. If a setting is managed by a Configuration Profile, this takes precedence over a value set locally. When there are no managed settings at all, Support App only uses local settings.

# Item configuration
<img height="400" alt="configurator_mode_item" src="https://github.com/user-attachments/assets/08386071-7ee5-46df-a2ba-d53d991bf861" />

# Other settings
<img height="400" alt="configurator_mode_settings" src="https://github.com/user-attachments/assets/b19a249f-5a27-44f0-b7f1-653e600dfeeb" />

# Exporting configuration
There are two ways to export the configuration from Configurator Mode:
- Property List: an XML file which can be used in Device Management Services accepting property lists for configuring 3rd party applications. Often recognized when you also have to specify a preference domain. Use `nl.root3.support` as value.
- Configuration Profile: a file Configuration Profile or .mobileconfig which can often be uploaded directly into a Device Management Service without any further configuration.
<img height="400" alt="configurator_mode_export" src="https://github.com/user-attachments/assets/6b92bd24-7ee4-4556-969e-9001b6f0004a" />

# Limitations
- For security reasons, Privileged Scripts cannot run when configured locally. This is to prevent (standard) users from calling scripts with elevated privileges.