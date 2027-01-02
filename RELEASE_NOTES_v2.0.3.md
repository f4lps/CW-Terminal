## CW Terminal 2.0.3

**Correction de l'envoi CW par le port CI-V auxiliaire** (Icom avec HRD ou OmniRig) :

- L'envoi s'arrêtait après quelques messages avec « Pas de réponse CI-V ». Le port auxiliaire reste maintenant ouvert, et une
  réponse perdue n'arrête plus le message : le programme demande au poste s'il émet, renvoie le message ou rouvre le port.
- Le BK-IN pouvait s'afficher « OFF » à tort, car une réponse destinée à HRD était prise pour la sienne. Le message était alors
  coupé puis renvoyé, avec plusieurs secondes de retard.
- **SPLIT** : une réponse perdue du poste ne l'annule plus, un clic sur +1, +2… le met en marche, et l'autre VFO prend le même
  mode (resté en BLU, la CW ne partait pas). Il est aussi prévu avec OmniRig et l'IC-9700 (pas encore essayé sur un vrai
  poste). Par un port COM de MultiRemote, il faut MultiRemote 1.0.32 ou plus.
- **OmniRig** : le PTT passe bien le poste en émission.
- Le journal des échanges avec le poste est de retour : `%APPDATA%\CWTerminal\cw_terminal_civ.log`, à joindre si un envoi
  s'arrête ou part en retard.

Windows et Linux. Sur Mac, la [2.0.2](https://github.com/F4LPS/CW-Terminal/releases/tag/v2.0.2) reste la dernière version.

73 de F4LPS
