  I know most of you love this theme, and I truly appreciate your support! However, making it compatible with every setup is a challenging task. Currently, the theme is mostly compatible with Arch and Debian-based systems. This wiki page covers the most common issues and their fixes. In the future, I'll also migrate configuration settings from the README to this page for better accessibility.

Thank you for using my theme and motivating me to keep improving it! <3

# Slow Video Playback

If the door animation video and background video are playing slowly, this issue is likely caused by using an older version of Qt. To fix this:

## Update the Configuration File  
Add the following line to the end of your `/etc/sddm.conf` file:  
```ini
MinimumQtVersion=6.2.0
```
This ensures that SDDM will use a compatible version of Qt for better video playback.

## Check Your Qt Version
Run the following command to verify that you have Qt6 installed:
```ini
qmake6 --version
```
If the command fails or shows an older version, proceed to install Qt6 as described below.

## Installing Qt6 on Arch Linux
Arch Linux users can easily install Qt6 via the official repositories:

```ini
sudo pacman -Syu
sudo pacman -S qt6-base
qmake6 --version
```

## Installing Qt6 on Debian-Based Systems
For Debian or Ubuntu-based systems, you may need to add the appropriate repository and then install Qt6:
```ini
sudo apt update
sudo apt upgrade
sudo apt install qt6-base-dev
qmake6 --version
```
## Why is This a Compatibility Issue?
Older versions of Qt (pre-6.2) lack support for certain features and optimizations that modern SDDM themes utilize. These older versions can cause video playback to lag or stutter. By specifying ``MinimumQtVersion=6.2.0``, you are instructing SDDM to use a Qt version that includes the required enhancements for smooth video playback.

If you still encounter issues after updating Qt and the configuration file, ensure that your system's hardware acceleration is properly configured for Wayland or Xorg.

# Can't login
If you're unable to log in, there could be several reasons for the problem. Here's a breakdown of the most likely causes and solutions:
## Incorrect Username or Password
The most common reason for login issues is entering the wrong username or password. Double-check what you've entered.
## Coming from the KDE Store?
If you downloaded the theme from the KDE Store, first, thank you for reading the warning and visiting this page! As mentioned in the warning, you can log in using the default credentials provided below:
Default username:``churchy``
Default password:``123123``
These credentials are only for users who installed the theme via the KDE Store.
## Check or Change Credentials
For those who can't log in and want to verify or update their credentials, follow these steps:
```
/usr/share/sddm/themes/genshin-sddm-theme/components/credentials.txt
```
Add or update the username and password in this file.
Here’s an example of how the file looks:
```
username1:password1
username2:password2
```
## Security Note
I understand that storing credentials in plain text without encoding is neither safe nor ideal. Unfortunately, QML currently doesn't support encoding, but I'm working on a better solution to address this limitation.

For now:
- Credentials stored in ``credentials.txt`` are safe since they require sudo permissions to access or modify.
- Rest assured that I will release an update as soon as I find a more secure method for handling credentials.

I apologize for any inconvenience this may have caused. Thank you for your patience and understanding as I work to improve the theme! 😊

# Compatibility for Your Distribution
Unfortunately, this theme is mostly compatible with Arch and Debian-based systems.

You are free to manually install the dependencies for your distribution and try it out, but the installation script currently supports only these two families of Linux distributions.

I understand the importance of broader compatibility, and I plan to expand support for more distributions in the future. However, this may take some time as I’m working solo on this project while also managing my studies as a university student.

Thank you for your understanding and patience! 😊



