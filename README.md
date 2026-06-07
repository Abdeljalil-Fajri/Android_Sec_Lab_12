# LAB 12 — Bypass de la Détection de Root Android avec Medusa

**Cours : Sécurité des applications mobiles**
**Niveau : Débutant**

---

## Avertissement éthique

Les techniques présentées dans ce laboratoire sont réservées à un usage strictement pédagogique sur des applications et des appareils pour lesquels une autorisation explicite a été obtenue. Ce guide ne doit en aucun cas être appliqué à des applications tierces sans le consentement de leur propriétaire.

---

## Objectifs du laboratoire

À l'issue de cette séance, l'étudiant sera capable de :

- Préparer un environnement Android émulé avec Frida opérationnel.
- Installer et configurer Medusa, un framework d'instrumentation mobile basé sur Frida.
- Comprendre, à un niveau accessible, comment une application Android détecte la présence d'un environnement rooté.
- Activer le module de bypass root de Medusa et vérifier son efficacité.
- Reproduire le même bypass avec les scripts Frida fournis (`bypass_root.js` et `bypass_native.js`) en cas d'indisponibilité de Medusa.

---

## Prérequis

- Python 3.8 ou supérieur installé sur la machine hôte.
- Frida 17.x installé (`frida --version` retourne une valeur cohérente avec le serveur).
- Android Emulator fonctionnel, reconnu par ADB (`adb devices` retourne `emulator-5554 device`).
- `frida-server` transféré dans `/data/local/tmp/` sur l'émulateur, à la même version que le client hôte.
- Application cible installée sur l'émulateur.
- Les fichiers `bypass_root.js` et `bypass_native.js` disponibles localement (plan B).

---

## Étape 1 — Préparer l'environnement Android et Frida

Cette étape est identique à celle du LAB 11. Si l'environnement est déjà configuré, passer directement à l'étape 2.

**Vérifier qu'ADB reconnaît l'émulateur :**

```powershell
.\adb.exe devices
```

Résultat attendu :
```
List of devices attached
emulator-5554    device
```

**Transférer et démarrer frida-server :**

```powershell
.\adb.exe push frida-server /data/local/tmp/
.\adb.exe shell chmod 755 /data/local/tmp/frida-server
.\adb.exe root
.\adb.exe shell "/data/local/tmp/frida-server &"
```

**Vérifier que Frida voit l'émulateur :**

```powershell
frida-ps -Uai
```

Une liste d'applications apparaît avec leurs PIDs et identifiants de package. Si la liste est vide ou ne contient que trois entrées (Clock, Phone, Settings), l'émulateur est en veille — ouvrir une application quelconque pour l'activer.

**Vérifier la cohérence des versions :**

```powershell
frida --version
python -c "import frida; print(frida.__version__)"
```

Les deux commandes doivent retourner la même version. Une divergence est la première cause d'échec silencieux.

---

## Étape 2 — Installer Medusa

Medusa est un framework d'analyse et d'instrumentation d'applications mobiles construit au-dessus de Frida. Il expose un ensemble de modules préconstruits couvrant des cas d'usage courants en sécurité mobile, dont le bypass de détection de root, sans avoir à écrire de scripts Frida manuellement.

**Installation via pip :**

```powershell
pip install medusa-framework
```

**Vérification de l'installation :**

```powershell
medusa --version
medusa --help
```

**Si l'installation pip échoue** (environnement restreint, absence de droits) :

```powershell
# Installation depuis les sources
git clone https://github.com/Ch0pin/medusa.git
cd medusa
pip install -r requirements.txt
python medusa.py --help
```

**Structure de Medusa à connaître :**

Medusa s'articule autour de trois concepts principaux. Les **modules** sont des scripts préconstruits couvrant un cas d'usage précis (bypass SSL, bypass root, interception réseau, etc.). Le **compilateur** assemble les modules sélectionnés en un script Frida unique prêt à l'injection. La **session** est l'environnement interactif dans lequel l'analyste sélectionne ses modules et les déploie sur le device.

---

## Étape 3 — Comprendre la détection de root (niveau débutant)

Avant d'activer un bypass, il est important de comprendre ce que l'on contourne et pourquoi.

### Pourquoi une application détecte-t-elle le root ?

Un appareil rooté donne à l'utilisateur (et à n'importe quelle application malveillante) un accès total au système. Du point de vue d'un développeur d'application bancaire ou de jeu compétitif, un appareil rooté est un environnement non fiable : il peut être utilisé pour lire la mémoire du processus, modifier les réponses réseau, ou contourner les protections de licence.

La détection de root est donc une mesure défensive. Dans ce laboratoire, on apprend à la contourner pour comprendre ses limites — une compétence indispensable pour conseiller les équipes de développement sur la robustesse de leurs protections.

### Ce qu'une application vérifie concrètement

**Au niveau Java**, l'application peut inspecter le champ `Build.TAGS` (qui contient `test-keys` sur un build rooté), tester si le binaire `su` est accessible dans le système de fichiers via `File.exists()`, tenter d'exécuter `su` via `Runtime.exec()`, ou interroger le `PackageManager` pour détecter des applications de gestion du root comme Magisk.

**Au niveau natif**, du code C/C++ embarqué dans une librairie `.so` peut appeler directement les fonctions système `open()`, `access()` ou `stat()` pour vérifier l'existence des mêmes fichiers, en contournant les abstractions Java et rendant le hook Java inopérant.

**Via des bibliothèques tierces**, certaines applications s'appuient sur RootBeer (`com.scottyab.rootbeer`), une librairie Android populaire qui agrège plusieurs techniques de détection en une seule API.

### Ce que fait un bypass

Un bypass ne supprime pas le root — il ment à l'application. Chaque vérification est interceptée au moment où elle s'exécute, et le résultat est remplacé par une valeur indiquant un environnement sain. L'application reçoit `release-keys` au lieu de `test-keys`, `false` à la place de `true` pour l'existence de `/system/xbin/su`, et ainsi de suite.

---

## Étape 4 — Lancer l'application avec Medusa et activer le module de bypass root

### Démarrer une session Medusa

```powershell
medusa
```

Medusa ouvre un shell interactif. Les commandes qui suivent sont saisies dans ce shell.

### Identifier le package cible

```
medusa > frida-ps -Uai
```

Repérer le package name de l'application cible dans la liste (colonne Identifier).

### Chercher le module de bypass root

```
medusa > search root
```

Medusa affiche les modules disponibles correspondant à la recherche. Le module pertinent est généralement nommé `android/bypass/root_detection` ou similaire selon la version installée.

### Charger le module

```
medusa > use android/bypass/root_detection
```

### Afficher les options du module

```
medusa > show options
```

Cette commande liste les paramètres configurables du module. La plupart ont des valeurs par défaut suffisantes pour un premier test.

### Compiler et injecter

```
medusa > compile
medusa > run -f com.exemple.app
```

Le flag `-f` spawne l'application directement sous instrumentation. Medusa assemble les modules sélectionnés, génère le script Frida correspondant, et l'injecte dans le processus au démarrage.

**Alternative — Attacher à un processus déjà lancé :**

```
medusa > run -p <PID>
```

### Observer la sortie

Medusa affiche en temps réel les hooks déclenchés. Une sortie typique ressemble à :

```
[+] Build.TAGS -> release-keys
[+] File.exists bypass for /system/xbin/su
[+] RootBeer.isRooted -> false
[+] Runtime.exec hooks installed
[+] Java bypass installed
```

Chaque ligne correspond à une vérification interceptée et neutralisée.

---

## Étape 5 — Validation du bypass

Un bypass est considéré réussi lorsque l'ensemble des indicateurs suivants sont satisfaits.

**L'application ne se ferme pas au démarrage.** Si elle se fermait précédemment dès le lancement sur l'émulateur rooté, elle doit maintenant rester ouverte.

**L'interface est accessible.** L'écran principal de l'application s'affiche normalement, sans message d'erreur signalant la présence de root.

**Les hooks sont confirmés dans la sortie Medusa.** Chaque détection connue de l'application doit avoir déclenché au moins un message `[+]` dans le terminal.

**Logcat ne montre pas de crash.** Ouvrir un second terminal et filtrer les logs :

```powershell
.\adb.exe logcat | findstr -i "root detect"
```

L'absence de messages liés à la détection de root confirme que le bypass est actif et efficace.

**Test fonctionnel.** Si l'application expose une fonctionnalité normalement inaccessible sur un appareil rooté (accès à un contenu protégé, progression dans un jeu, connexion à un service bancaire), tenter d'y accéder pour confirmer que le bypass est complet.

---

## Étape 6 — Dépannage (niveau débutant)

**Medusa ne trouve pas l'émulateur**
Vérifier que `frida-server` est bien démarré sur l'émulateur avec `adb root` préalable. Exécuter `frida-ps -Uai` directement dans le terminal (hors Medusa) pour confirmer la connexion. Si la commande fonctionne hors Medusa mais pas dedans, redémarrer Medusa.

**Le module de bypass root n'apparaît pas dans `search root`**
La base de modules de Medusa est mise à jour séparément du package pip. Exécuter :

```powershell
medusa > update
```

Ou, si installé depuis les sources :

```powershell
git pull
```

**L'application se ferme malgré le bypass**
La détection passe probablement par du code natif que le module Java seul ne couvre pas. Ajouter le module natif si disponible :

```
medusa > use android/bypass/root_detection_native
medusa > compile
medusa > run -f com.exemple.app
```

Si aucun module natif n'est disponible, passer au Plan B ci-dessous.

**`Address already in use` au démarrage de frida-server**
Le serveur est déjà actif — comportement normal. Ne pas tenter de le relancer.

**`Failed to spawn: unable to find application with identifier`**
Le package name est incorrect. Vérifier avec :

```powershell
.\adb.exe shell pm list packages | findstr mot_cle
```

**Medusa compile mais aucun hook ne se déclenche**
L'application a peut-être une détection dans un thread séparé lancé après l'initialisation. Essayer d'interagir avec l'application (naviguer vers un écran, appuyer sur un bouton) pour déclencher la vérification et observer si des hooks s'activent alors.

---

## Plan B — Bypass avec Frida pur (si Medusa est indisponible)

Les deux scripts fournis avec ce laboratoire reproduisent exactement ce que Medusa ferait via ses modules de bypass root. Ils peuvent être utilisés directement avec Frida sans aucune dépendance supplémentaire.

### Description des scripts fournis

**`bypass_root.js`** — Couvre toutes les détections au niveau Java :

- `Build.TAGS` forcé à `release-keys`.
- `RootBeer.isRooted()` et `isRootedWithBusyBoxCheck()` forcés à `false` (la mention `[*] RootBeer non présent` dans les logs est normale si la librairie n'est pas incluse dans l'APK).
- `File.exists()` retourne `false` pour une liste exhaustive de chemins suspects : `/system/bin/su`, `/system/xbin/su`, `/sbin/su`, `/system/app/Superuser.apk`, `/system/bin/busybox`, et plusieurs variantes.
- `Runtime.exec()` redirige silencieusement toute tentative d'exécution de `su`, `which su` ou `busybox` vers une commande inoffensive (`echo`), évitant ainsi un crash par exception.

**`bypass_native.js`** — Couvre les détections au niveau C/C++ dans les librairies `.so` :

- Hook de `open()` et `openat()` : redirige vers `/dev/null` les tentatives d'ouverture de chemins suspects.
- Hook de `access()` : retourne `-1` (accès refusé) pour les binaires de root.
- Hook de `stat()` et `lstat()` : retourne `-1` (fichier inexistant) pour les mêmes chemins.
- Couvre également `/proc/mounts` et `/proc/self/mounts`, utilisés par certaines détections pour identifier des montages caractéristiques d'un environnement rooté.

### Déploiement des scripts

**Bypass Java seul (cas le plus courant) :**

```powershell
frida -U -f com.exemple.app -l bypass_root.js --no-pause
```

**Bypass Java + natif (si le bypass Java seul ne suffit pas) :**

```powershell
frida -U -f com.exemple.app -l bypass_root.js -l bypass_native.js --no-pause
```

**Attacher à un processus déjà lancé :**

```powershell
# Obtenir le PID
.\adb.exe shell pidof com.exemple.app

# Attacher avec les deux scripts
frida -U -p <PID> -l bypass_root.js -l bypass_native.js
```

### Sortie attendue

```
[+] Build.TAGS -> release-keys
[+] File.exists bypass for /system/xbin/su
[+] Runtime.exec hooks installed
[+] Java bypass installed
[+] Hooked open
[+] Hooked openat
[+] Hooked access
[+] Hooked stat
[+] Hooked lstat
```

Si `RootBeer` n'est pas présent dans l'APK, le script l'indique silencieusement et continue — ce comportement est attendu et non bloquant.

### Choisir entre spawn et attach

Utiliser **spawn** (`-f`) si l'application se ferme immédiatement au lancement : la détection s'exécute au démarrage, avant qu'un attach ait le temps de s'établir. Frida injecte le script avant la première ligne de code applicatif.

Utiliser **attach** (`-p`) si l'application démarre correctement mais déclenche la détection lors d'une action ultérieure (connexion à un serveur, accès à une fonctionnalité premium, etc.).

---

## Exercices guidés (livrables)

**Exercice 1 — Identification des mécanismes de détection**
Avant d'activer tout bypass, lancer l'application sur l'émulateur rooté sans instrumentation et observer son comportement. Documenter : est-ce qu'elle se ferme immédiatement ? Affiche-t-elle un message ? Filtrer logcat pour identifier les messages liés à la détection (`adb logcat | findstr -i root`). Produire un résumé d'une demi-page.

**Exercice 2 — Bypass avec Medusa**
Suivre les étapes 1 à 5 de ce laboratoire. Capturer la sortie complète de Medusa montrant les hooks déclenchés. Documenter les modules utilisés et leur effet observable sur le comportement de l'application.

**Exercice 3 — Bypass avec Frida pur (plan B)**
Reproduire le même résultat avec `bypass_root.js` et `bypass_native.js`. Comparer la sortie avec celle de Medusa. Identifier les hooks présents dans les scripts mais non déclenchés, et formuler une hypothèse sur leur absence.

**Exercice 4 — Analyse comparative**
Rédiger un tableau comparatif Medusa vs Frida pur sur les critères suivants : facilité de mise en œuvre, lisibilité de la sortie, capacité à cibler des classes spécifiques de l'application, maintenabilité du bypass, couverture des détections natives.

**Exercice 5 — Rapport de bypass**
Produire un rapport d'une page structuré comme suit : description de l'application cible, liste des mécanismes de détection identifiés, méthode de bypass retenue, preuves de succès (captures de sortie Frida / Medusa et comportement de l'application), et recommandations défensives adressées à l'équipe de développement.

---

## Foire aux questions

**Quelle est la différence entre Medusa et Frida ?**
Frida est le moteur d'instrumentation — il permet d'injecter du code JavaScript dans un processus en cours d'exécution. Medusa est un framework construit au-dessus de Frida qui fournit une interface interactive et une bibliothèque de modules préconstruits. Utiliser Medusa revient à utiliser Frida avec des scripts déjà écrits et organisés.

**Pourquoi utiliser deux scripts séparés (`bypass_root.js` et `bypass_native.js`) ?**
Les détections Java et natives opèrent à des niveaux différents de la pile logicielle. Un hook Java ne peut pas intercepter un appel système effectué directement depuis du code C. Les deux scripts se complètent et peuvent être chargés simultanément sans conflit.

**Est-ce que ce bypass fonctionne sur un vrai appareil rooté ?**
Oui, sous réserve que `frida-server` soit démarré avec les droits root sur l'appareil. La procédure est identique à celle décrite pour l'émulateur. La différence principale est qu'un vrai appareil peut avoir des protections supplémentaires au niveau noyau (SELinux enforcing, dm-verity) qui peuvent compliquer le déploiement.

**L'application détecte Frida lui-même — que faire ?**
Certaines applications vérifient la présence de Frida en plus du root. Ce cas est traité dans le LAB 11 (section anti-Frida). Dans ce laboratoire, on suppose que l'application ne dispose pas de détection de Frida active.

**Le bypass fonctionne mais l'application présente des erreurs réseaux — est-ce lié ?**
Non. Le bypass de root n'affecte pas le trafic réseau. Des erreurs réseau indiquent soit un problème de certificat SSL (traité dans un autre lab), soit un endpoint API inaccessible depuis l'émulateur.

**Medusa modifie-t-il l'APK ?**
Non. Medusa, comme Frida, opère en mémoire à l'exécution. L'APK sur le disque n'est pas modifié. Le bypass cesse d'être actif dès que la session Frida est terminée.

---

## Avertissement légal et éthique

Ce laboratoire est conduit dans un cadre pédagogique contrôlé, sur des applications expressément désignées à cet effet. Le contournement de mécanismes de protection d'applications sans autorisation constitue une infraction dans la grande majorité des juridictions. Les compétences acquises ici sont destinées à la sécurité défensive, à l'audit autorisé, et à la compréhension des limites des protections applicatives.

---

*Laboratoire développé dans le cadre du cours Sécurité des applications mobiles.*
