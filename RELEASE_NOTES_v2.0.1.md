## CW Terminal 2.0.1

**Correction : du bruit n'est plus pris pour un correspondant.** Avec « Auto », la 2.0.0 prenait tout mot ressemblant à un
indicatif (R1HH, 5TN, K5KEI…), le mettait comme correspondant et l'envoyait en spot au Tracker F4LPS du PC.

Un indicatif reçu devient maintenant le correspondant seulement s'il est confirmé :

- il suit DE, CQ, TEST ou TU, ou précède 5NN, 599 ou TEST ;
- ou il est lu deux fois ;
- ou il arrive dans les 10 secondes après ton émission (réponse à ton appel).

Un indicatif isolé reste affiché en rouge dans le texte : un clic suffit pour le prendre. Le décodage n'a pas changé.

**Windows** (10 ou 11, 64 bits) : `CW_Terminal_Setup_2.0.1.exe`. Ferme CW Terminal, lance l'installateur : il met à jour sur
place et garde tes réglages. **Linux et Mac** : pas encore de version 2, la
[1.9.19](https://github.com/F4LPS/CW-Terminal/releases/tag/v1.9.19) reste disponible.

73 de F4LPS
