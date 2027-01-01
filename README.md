# Blink

Messagerie chiffrée, dans une page web. Deux modes :

- **Normal** : par internet. On échange un code ami, sans numéro ni compte.
- **Bluetooth** : sans réseau, avec quelqu'un de proche qui a l'appli Blink installée et ouverte.
  Il faut Chrome, Edge, Opera ou Samsung Internet. Safari et Firefox n'ont pas le Bluetooth.

Aussi : groupes, photos, vocaux, stories de 24 h, photo de profil, couleur au choix.

## Mettre en ligne

Settings > Pages > Source : « Deploy from a branch », branche `main`, dossier `/ (root)`, puis Save.
Le site arrive au bout d'une minute sur https://adaiross.github.io/Blink/

Ces fichiers sont fabriqués depuis le dépôt `portee` (`npm run site`). Le chiffrement repose sur TweetNaCl mais n'a pas eu d'audit.
