# Altenswoop — nice!nano V2 et Cirque Pinnacle

La gauche est la centrale USB/Bluetooth ; la droite est le périphérique BLE.
Le Cirque GlidePoint TM023023 (23 mm, ASIC Pinnacle 1CA027) est raccordé à droite.
Cette configuration utilise le pilote natif de Zephyr, sans module Cirque externe.

## Migration Zephyr 4.1

ZMK et le workflow réutilisable sont fixés à
`603bc3c75759ae59ead26d7e772f91157833a2e8` (Zephyr 4.1.0).
Le nom de carte est désormais `nice_nano@2.0.0//zmk` ; l'overlay de carte
devient `boards/nice_nano_nrf52840_zmk.overlay`.
Les options supprimées `WS2812_STRIP`, `SSD1306_REVERSE_MODE` et `LV_Z_DPI`
ont été retirées ou remplacées (`LV_DPI_DEF`).
Les couches 0–3, les combos, macros, encodeurs, profils Bluetooth et le délai
de veille profonde de 900000 ms sont conservés.

## Câblage à droite

| Cirque | Altenswoop / nice!nano V2 |
| --- | --- |
| VCC | 3,3 V du connecteur OLED |
| GND | GND du connecteur OLED |
| SDA | SDA OLED, P0.17, Pro Micro D2 |
| SCL | SCL OLED, P0.20, Pro Micro D3 |
| DR | TRRS DATA, P0.08, Pro Micro D0 |

Le module doit être configuré matériellement en I2C, adresse 7 bits `0x2A`.
Vérifier les résistances de sélection de bus et les résistances de tirage SDA/SCL
de votre module/adaptateur ; le firmware ne peut pas convertir un module câblé en SPI.
Le bus fonctionne à 100 kHz et reprend le pinctrl normal/sommeil de la carte.
L'OLED reste explicitement désactivé lorsque le bus I2C est activé pour le Cirque.
L'UART droit est désactivé, y compris `CONFIG_SERIAL`, pour libérer P0.08.
TRRS DATA est réservé à DR ; les deux moitiés communiquent par BLE.

Le binding natif utilise `data-ready-gpios`, `data-mode = "relative"`,
`sensitivity` et `sleep-mode-enable`. Les anciennes propriétés `dr-gpios`,
`sleep` et `no-taps` ne sont pas utilisées. Les taps sont désactivés par défaut
(absence de `primary-tap-enable`) ; les clics restent disponibles sur les touches.

DR est configuré **actif haut** : la note constructeur
[GT-AN-090620, section 3.2.1](https://www.dropbox.com/scl/fi/lgtvo7q93zqnmjhnw6qxg/GT-AN-090620-InterfacingtoPinnacle_I2C-SPI.pdf?rlkey=1635h2e52uba1qh0jop6tybi7&dl=0)
indique que HW_DR reste haut tant qu'un paquet attend sa lecture.
Le binding Zephyr contient une phrase contradictoire recommandant actif bas ;
le pilote déclenche sur `GPIO_INT_EDGE_TO_ACTIVE`, donc un raccordement direct
au signal HW_DR doit utiliser `GPIO_ACTIVE_HIGH`.

## Utilisation

Par défaut, les mouvements du doigt produisent du défilement vertical et
horizontal. Les axes X/Y sont permutés avant la conversion en scroll.
Le facteur est `1/16`, avec accumulation des fractions pour conserver les
petits mouvements.
La droite transmet les deltas X/Y bruts par `zmk,input-split` (identifiant 0) ;
le listener gauche applique les processeurs selon la couche active.

Un appui court sur **G** saisit la lettre ; un maintien de **G** au-delà de
200 ms active la couche **POINTER**, index 4, qui passe le GlidePoint en
déplacement du curseur à vitesse `1/1`, avec X et Y permutés puis les sens
horizontal et vertical inversés pour correspondre au montage du GlidePoint.
Relâcher G restaure le scroll. L'ancienne touche d'activation
sur le pouce gauche extérieur (position logique 30) redevient inutilisée.
Sur cette couche, les quatre pouces intérieurs donnent MB2, MB1, MB4 et MB5.
Maintenir **F**, immédiatement à gauche de G, double la vitesse du curseur
(`2/1`) ; relâcher F rétablit la vitesse normale (`1/1`). Ce raccourci est
disponible uniquement sur la couche 4 : F conserve sa fonction habituelle
ailleurs. Relâcher G restaure le scroll même si F est encore maintenu.
Les deux couches internes ajoutées pour ce réglage sont transparentes, y
compris pour les clics ; les encodeurs restent ceux de la couche sous-jacente.
Les autres touches reprennent leurs actions de base.
Le mode FUNCTION existant conserve ses déplacements souris et ses clics.
Les facteurs se règlent dans `config/altenswoop.keymap`, sur `glidepoint_listener`.

La veille interne du Cirque est activée après inactivité. Elle est distincte
de la veille profonde ZMK après 15 minutes. Le réveil du clavier reste assuré
par la matrice (`wakeup-source`) ; DR n'est pas ajouté comme source de réveil
depuis la veille profonde. La consommation réelle et la reprise matérielle
doivent être mesurées sur le montage alimenté sur batterie.

## Compiler

Installer west et les dépendances Zephyr dans un environnement Python isolé.
La validation locale utilise CMake 3.31.10 et le SDK Zephyr **0.17.0** avec
la chaîne `arm-zephyr-eabi`. CMake 4.4 et le SDK 0.17.4 ont rencontré des
incompatibilités avec cette version de Zephyr.

Depuis un workspace west contenant ce dépôt sous `config-repo/` :

```sh
west init -l config-repo/config
west update
west zephyr-export
west build -p always -s zmk/app -d build/left -b nice_nano@2.0.0//zmk -- -DZMK_CONFIG="$PWD/config-repo/config" -DSHIELD=altenswoop_left
west build -p always -s zmk/app -d build/right -b nice_nano@2.0.0//zmk -- -DZMK_CONFIG="$PWD/config-repo/config" -DSHIELD=altenswoop_right
west build -p always -s zmk/app -d build/reset -b nice_nano@2.0.0//zmk -- -DSHIELD=settings_reset
```

GitHub Actions compile les deux moitiés et `settings_reset` selon `build.yaml`.
Les UF2 sont nommés `altenswoop_left`, `altenswoop_right` et `settings_reset`.
Flasher les deux moitiés avec la même version. Ne réinitialiser les associations
que si nécessaire ; le firmware `settings_reset` efface les paramètres enregistrés.

## Validation sur matériel avant fusion

Les compilations locales de la migration seule (gauche/droite), de
l'intégration Cirque (gauche/droite) et de `settings_reset` ont réussi.
Pour les firmwares Cirque : gauche 249420 octets de flash / 61108 octets de RAM ;
droite 198352 octets de flash / 38824 octets de RAM.
Les devicetrees générés ont été comparés : les bindings des couches 0–3
(sauf G et position 30 de Base), leurs encodeurs, la matrice, les combos et macros
restent identiques. Les options BLE, veille et input-split sont actives.
Le binding résolu est `cirque,pinnacle-i2c.yaml`, DR correspond à GPIO0.08
actif haut, et le listener est activé uniquement sur la centrale.

Les UF2, sommes SHA-256, logs et manifeste west résolu sont disponibles
localement dans `artifacts/` (ignoré par Git).
Le workflow GitHub Actions est adapté mais n'a pas été exécuté à distance.
Des avertissements de dépréciation demeurent pour `config/boards`, les anciens
`label`, `global-quick-tap` et KSCAN ; ils ne bloquent pas les compilations.
Les validations ci-dessus sont logicielles ; aucun essai sur le clavier réel
n'a été effectué.

Vérifier les touches, combos, encodeurs et profils Bluetooth, puis le scroll
par défaut sur les deux axes, G sur appui court et le curseur en maintenant G.
Tester aussi les clics et les boutons maintenus pendant un déplacement sur
la couche 4, puis le passage à la vitesse ×2 en maintenant F. Vérifier les
deux ordres de relâchement : F puis G (vitesse normale puis scroll), et G
puis F (retour immédiat au scroll, sans accélération du défilement).
Confirmer le retour au scroll au relâchement de G, les sens des axes, la reconnexion
BLE après redémarrage du périphérique, puis l'endormissement et le réveil par
une touche après 15 minutes. Ajuster orientation et sens de défilement selon
l'installation mécanique et les réglages du système hôte.

Références : [migration ZMK vers Zephyr 4.1](https://zmk.dev/blog/2025/12/09/zephyr-4-1),
[architecture input-split](https://zmk.dev/docs/hardware-integration/pointing),
[binding natif Pinnacle](https://github.com/zmkfirmware/zephyr/blob/v4.1.0%2Bzmk-fixes/dts/bindings/input/cirque%2Cpinnacle-common.yaml).
