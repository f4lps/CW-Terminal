## CW Terminal 2.0.2

**CW Terminal 2 arrive sur Linux et sur Mac**, avec le même décodage, la même chute d'eau et le même Tracker F4LPS que sous
Windows.

**Correction Windows** : les versions 2.0.0 et 2.0.1 demandaient un composant de Microsoft (`VCRUNTIME140.dll`), absent de
certains PC : le programme ne démarrait pas. Il est maintenant inclus. Si la 2.0.0 ou la 2.0.1 ne s'ouvrait pas chez toi,
installe celle-ci.

### Quel fichier prendre

- **Windows** 10 ou 11, 64 bits : `CW_Terminal_Setup_2.0.2.exe`. Il met à jour sur place et garde tes réglages.
- **Linux** 64 bits, Ubuntu 22.04 / Debian 12 ou plus récent : `cw-terminal_2.0.2_amd64.deb` (il remplace la 1.9), ou
  `CW_Terminal-2.0.2-x86_64.AppImage` pour les autres distributions, à rendre exécutable. Pour les ports série :
  `sudo usermod -aG dialout $USER`, puis ferme et rouvre ta session.
- **Mac** (macOS 11 ou plus récent) : `CW_Terminal-2.0.2-mac-arm64.dmg` (Apple Silicon, M1 et suivants) ou
  `CW_Terminal-2.0.2-mac-x86_64.dmg` (Intel). Le programme n'est pas signé par Apple : si macOS refuse de l'ouvrir, clic
  droit puis Ouvrir, ou Réglages Système → Confidentialité et sécurité. Accepte l'accès au micro : c'est l'entrée son du
  poste.

**Linux et Mac sont EN ESSAI** : le programme y démarre et ses tests passent, mais il n'a pas encore été essayé avec une
vraie radio. Premiers essais d'émission sur charge fictive. OmniRig et la dictée n'existent que sous Windows.

Rappel de la 2.0.1 : du bruit n'est plus pris pour un correspondant avec « Auto ».

73 de F4LPS
