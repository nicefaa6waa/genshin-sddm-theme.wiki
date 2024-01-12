Welcome to the genshin-sddm-theme wiki!
If you are stuck in the login screen or if videos won't play then go to another tty using ctrl + alt + f3 then login using your username and password.After that `sudo nano /usr/share/sddm/themes/genshin-sddm-theme/components/LoginPanel.qml` then edit 

```
	function checkAndLogin() {
    if (credentialsLoaded && checkCredentials(user, password)) {
        root.state = "door";
        videoPlayer2.play();
        videoPlayer2.onStopped.connect(function () {
            videoPlayer3.play();
            videoPlayer3.onStopped.connect(function () {
                sddm.login(user, password, session);
            });
        });
    } else {
        passwordField.text = "";
    }
}
```
as
```
	function checkAndLogin() {
    if (credentialsLoaded && checkCredentials(user, password)) {
        sddm.login(user, password, session);
        root.state = "door";
        videoPlayer2.play();
        videoPlayer2.onStopped.connect(function () {
            videoPlayer3.play();
            videoPlayer3.onStopped.connect(function () {
                sddm.login(user, password, session);
            });
        });
    } else {
        passwordField.text = "";
    }
}
```
then `sudo reboot` after logging in you can reset LoginPanel.qml from main repository again
