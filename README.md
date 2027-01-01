# Blink

Messagerie chiffrée, dans une page web. Deux modes :

- **Normal** : par internet. On cherche un pseudo ou on scanne un QR code, sans numéro ni compte.
- **Bluetooth** : sans réseau, avec quelqu’un de tout proche.
  Sur iPhone : Safari avec l’extension gratuite beacio, des deux côtés, et rien d’autre. Ailleurs : Chrome, Edge, Opera ou Samsung Internet, avec en face l’appli Blink ou un iPhone rendu visible. Pas Firefox.

Aussi : groupes, photos, vocaux, stories de 24 h, photo de profil, couleur au choix.

## Mettre en ligne

Settings > Pages > Source : « Deploy from a branch », branche `main`, dossier `/ (root)`, puis Save.
Le site arrive au bout d'une minute sur https://adaiross.github.io/Blink/

Ces fichiers sont fabriqués depuis le dépôt `portee` (`npm run site`). Le chiffrement repose sur TweetNaCl mais n'a pas eu d'audit.
