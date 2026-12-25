# CW Terminal

Terminal CW pour radioamateurs, sous Windows : **décodage du Morse en temps réel** sur cinq signaux à la fois, envoi de la CW
par le manipulateur du poste, commande du poste, macros, contest, SPLIT et SCAN, journal des QSO et carte des contacts
(Tracker F4LPS).

Développé par **F4LPS** (developpement@lesf4.fr) — *Ham Spirit*.

![CW Terminal 2](capture_V2.0.png)

## Installation

1. Va sur la page [**Releases**](../../releases/latest) et télécharge `CW_Terminal_Setup_X.Y.Z.exe`.
2. Ferme CW Terminal s'il est ouvert, puis lance l'installateur (Windows 10 ou 11, 64 bits). Il remplace la version 1.9 au
   même endroit et reprend tes réglages.
3. Le programme n'est pas signé : si Windows affiche « Windows a protégé votre ordinateur », clique sur *Informations
   complémentaires*, puis *Exécuter quand même*.

**Linux et Mac** : pas encore de version 2. La [version 1.9.19](../../releases/tag/v1.9.19) reste disponible (Mac en essai),
avec son [guide de mise en route](MISE_EN_ROUTE.md).

## Mise en route

1. **Ma station** : indicatif, prénom, QTH et locator. Ils remplissent les macros.
2. **Radio & audio** : choisis la liaison au poste, son modèle et son port, puis les cartes son.
3. **Terminal CW** : démarre la réception et clique sur un signal de la cascade. Le texte s'affiche.

Décoder ne demande aucune liaison CAT : le son du récepteur suffit. La notice complète, en français et en anglais, est
installée avec le programme (menu Démarrer, ou bouton *Notice*).

> ⚠️ Premiers essais d'émission : charge fictive, la main près du bouton STOP. ENVOYER, une réponse, une macro ou TUNE
> peuvent faire émettre le poste.

## Liaisons au poste

Icom CI-V, Yaesu, Kenwood / Elecraft en CAT direct, FlexRadio, TCI, SDRconnect, OmniRig, Ham Radio Deluxe, Hamlib et FLRig,
ou aucune.

## Décodeurs

- **Décodeur 2.0** (par défaut) : pour les signaux faibles, le QSB et la manipulation irrégulière.
- **Fit** et **V1.8** : ceux de la 1.9.19, sans changement.

## Mises à jour et compteur de téléchargements

Au démarrage, le programme regarde s'il existe une version plus récente sur cette page et te la propose. Rien n'est
téléchargé sans ton clic. Il affiche aussi le nombre de téléchargements compté par GitHub : ce sont des téléchargements, pas
des utilisateurs.

## Contact

F4LPS — developpement@lesf4.fr

---

*Logiciel pour radioamateurs, usage libre — voir [LICENSE](LICENSE). Aucune garantie n'est fournie ; utilise-le sous ta
propre responsabilité et dans le respect de la réglementation applicable à ta licence radioamateur.*
