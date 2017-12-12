# Details: linuxmuster-client-profile

Das Paket ''linuxmuster-client-shares'' bringt die folgenden Dateien ins System:

#### /var/lib/linuxmuster-client-profile/functions.inc

Diese Datei enthält Hilfsfunktionen, die vonden Profilverwaltungsskripten im Verzeichnis ''/etc/linuxmuster-client/`<dir>`.d/'' eingebunden und aufgerufen werden können.

#### /etc/linuxmuster-client/pre-mount.d/000-copy-default-profile

Dieses Skript wird vor dem mounten des home-Shares aufgerufen und kopiert das Profil des Vorlagenbenutzers in das Home des neuen Benutzers.

#### /etc/linuxmuster-client/profile.conf

Konfigurationsdatei zur Steuerung des Verhaltens des Profilpakets

### Merkzettel: Lockdown 12.04

#### unity

Screen Lock verhindern: In einer Xsession 

    gsettings set org.gnome.desktop.lockdown disable-lock-screen 'true'
    
Wie geht das ohne X?

User Switching abschalten

    gsettings set org.gnome.desktop.lockdown disable-user-switching 'true'
    
TODO:
*  sshplus dokumentieren

