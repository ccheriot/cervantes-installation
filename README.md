# Installer la borne Cervantes

Ce guide s'adresse à la personne qui installe la borne sur place. Aucune connaissance technique n'est
nécessaire : on télécharge un fichier, on double-clique, on répond à deux questions, on attend.

## Ce qu'il faut avant de commencer

- **Le PC de la borne** : Windows 10 ou 11, carte graphique NVIDIA RTX (RTX 5080 pour l'exposition),
  au moins 32 Go de mémoire et 150 Go libres sur le disque C.
- **Internet** pendant l'installation : environ 60 Go à télécharger, compter 1 à 2 heures.
- **L'écran tactile** branché et tourné en portrait, **la caméra** branchée en USB.
- **Le pilote de la carte NVIDIA** à jour : [nvidia.com/drivers](https://www.nvidia.com/drivers), choisir
  « Game Ready » ou « Studio », installer, redémarrer.

Deux réglages restent à faire à la main, une fois :

1. **Écran en portrait** : clic droit sur le bureau > Paramètres d'affichage > Orientation de
   l'affichage > Portrait.
2. **Rallumage automatique** : si le lieu coupe le courant la nuit, régler le BIOS du PC pour qu'il se
   rallume seul au retour du courant (option « Restore on AC Power Loss » ou « AC Recovery » sur
   « Power On »). Sans ce réglage, la borne reste éteinte le matin.

## Quoi installer, et où

| Organisation | PC avec la carte graphique | PC d'écran (tactile et caméra) |
|---|---|---|
| **Une seule borne** (cas habituel) | choix **1**, borne complète : tout est sur ce PC | aucun |
| **Plusieurs écrans** | choix **2**, serveur : calcul des portraits, modèles, partage par QR | choix **3** sur chacun : l'écran, la caméra et le tactile |

Le détail du cas à plusieurs écrans est plus bas.

## Installer

1. **Télécharger** [INSTALLER_BORNE.bat](https://github.com/ccheriot/cervantes-installation/releases/latest/download/INSTALLER_BORNE.bat)
   sur le PC de la borne.
2. **Double-cliquer** sur le fichier téléchargé. Si Windows affiche « Windows a protégé votre ordinateur »,
   cliquer **Informations complémentaires**, puis **Exécuter quand même**. Répondre **Oui** à la question
   de Windows sur les droits.
3. **Répondre aux questions** :
   - *Que sera cet ordinateur ?* : **1** pour une borne complète (le cas habituel : calcul et écran sur le
     même PC). Voir plus bas pour plusieurs écrans.
   - *Désactiver Smart App Control maintenant ?* (Windows 11 seulement) : répondre **O**. Cette protection
     de Windows finit par bloquer au hasard les fichiers de la borne, qui tombe alors en panne en pleine
     exposition (c'est arrivé à Singapour). C'est définitif ; l'antivirus de Windows reste actif.
     **Prévenir le propriétaire du PC.** Si l'installeur n'y arrive pas, il indique le chemin à suivre :
     Sécurité Windows > Contrôle des applications et du navigateur > Smart App Control > Désactivé, puis
     relancer `INSTALLER_BORNE.bat`.
     Sur un PC d'essai, on peut répondre **N** puis **O** à *Continuer sans le désactiver ?* : la borne
     fonctionne tant qu'il ne bloque rien.
   - *Ouverture de session automatique* : répondre **O**, puis le nom du compte Windows (Entrée pour le
     compte actuel) et son mot de passe (vide s'il n'y en a pas). C'est ce qui permet à la borne de
     redémarrer seule.
   - *Installer RustDesk ?* (PC de calcul seulement) : répondre **O**. RustDesk permet à Clément Chériot
     de dépanner la borne à distance. Choisir ensuite un **mot de passe d'accès** (8 caractères au moins),
     à garder et à ne transmettre qu'à lui. Entrée sans rien taper : il se choisira plus tard dans
     RustDesk (Réglages, Sécurité, mot de passe permanent).
4. **Attendre.** Les modèles d'intelligence artificielle se téléchargent (le plus long). La fenêtre peut
   rester longtemps sur la même ligne : ne pas la fermer.
   En cas de coupure (Internet, fenêtre fermée), relancer `INSTALLER_BORNE.bat` : ce qui est déjà
   installé est vérifié et gardé, seul ce qui manque est refait.
5. À la fin, la fenêtre affiche **INSTALLATION TERMINÉE** et l'**identifiant RustDesk** (9 chiffres
   environ) : le noter avec le mot de passe. Répondre **O** pour redémarrer.

Après le redémarrage, Windows ouvre la session tout seul, le décor de Cervantes apparaît en plein écran
avec le message « La borne se prépare » pendant quelques minutes, puis « Touchez l'écran pour commencer ».

## Essayer la borne sur un PC de studio

Pour tester la borne sur un PC qui sert à autre chose, répondre **4** à *Que sera cet ordinateur ?*.
Tout est installé (même téléchargement), mais **rien ne démarre seul** : pas de lancement à
l'ouverture de session, pas d'ouverture de session automatique, pas de redémarrage la nuit, et les
réglages de Windows (veille, notifications, gestes, Windows Update) ne sont pas touchés. Smart App
Control n'est pas désactivé. Pas besoin de redémarrer à la fin.

- **Lancer** : double-cliquer **Lancer la borne** sur le Bureau (ou `C:\Borne\LANCER_BORNE.bat`). Le
  premier lancement prend 1 à 3 minutes (« La borne se prépare »).
- **Arrêter** : **Alt + F4**. La borne s'arrête entièrement et le PC redevient normal.
- Sans caméra sur ce PC, `C:\Borne\ESSAI_CAMERA.bat` fait passer une vidéo d'essai pour la caméra.
- Pour en faire plus tard une vraie borne, relancer `INSTALLER_BORNE.bat` et répondre **1** : le
  téléchargement est gardé.

## Le QR code

Rien à faire : le QR code qui permet au visiteur de récupérer son portrait sur son téléphone marche
dès l'installation, il faut seulement que le PC soit **connecté à Internet**. Les portraits sont
effacés en ligne au bout de 2 jours. Sans Internet, la borne fonctionne, mais sans QR code.

## Régler sur place

**L'écran tactile.** Si le toucher tombe à côté du doigt, ou sur un autre écran : Panneau de
configuration > Paramètres du Tablet PC > **Configurer** (pour associer le tactile au bon écran), puis
**Étalonner**.

**La caméra.** La page de diagnostic (voir plus bas) affiche le nom de la caméra utilisée. Si le PC en a
plusieurs et que ce n'est pas la bonne, ajouter dans `C:\Borne\custom-photobooth\.env` (le créer avec le Bloc-notes s'il n'existe pas) une ligne
`CAMERA_PREFEREE=` suivie d'une partie de son nom (par exemple `CAMERA_PREFEREE=Logitech`), puis
redémarrer.

**Le cadrage.** La caméra au-dessus de l'écran, à hauteur de visage. Deux personnes doivent tenir côte à
côte dans l'image, visages entiers et bien éclairés de face : pas de fenêtre ni de spot derrière les
visiteurs. Faire quelques portraits d'essai, seul puis à deux, et regarder si les visages sont reconnus.
La borne refuse elle-même une photo où elle ne voit pas assez bien les visages, et demande au visiteur de
se replacer : si cela arrive souvent, revoir la lumière ou la hauteur de la caméra.

## Vérifier que tout fonctionne

Sur le PC de la borne, ouvrir Chrome (touches **Alt + Tab** pour sortir de l'écran de la borne) à l'adresse :

```
http://127.0.0.1:8010/diagnostic
```

La page doit dire **Tout est prêt**, en vert. Chaque ligne explique ce qui ne va pas sinon, par exemple
« Caméra non détectée (vérifier le câble USB) ». Faire ensuite un portrait d'essai sur l'écran tactile.

Depuis un autre ordinateur du même réseau, la page est à `http://<nom du PC de la borne>:8010/diagnostic`.

## Plusieurs écrans pour un seul PC de calcul

1. Sur le PC qui a la carte graphique, installer en choisissant **2** (serveur seulement). À la fin,
   la fenêtre affiche **le nom de ce PC** : le noter.
2. Sur chaque PC d'écran, installer en choisissant **3** (un écran seulement), et donner ce nom quand
   l'installeur demande l'adresse du serveur. Il vérifie que le serveur répond.

Le serveur sert un visiteur à la fois ; les autres écrans affichent l'attente pendant ce temps.

Si le nom ne répond pas, donner l'**adresse IP** du serveur, et la réserver sur la box ou le routeur
pour qu'elle ne change pas. `CHANGER_SERVEUR.bat` la modifie ensuite sur un écran.

### Écrans sans Internet : la clé USB

Les écrans n'ont pas besoin d'Internet pour fonctionner. Pour les installer sans Internet :

1. Sur un PC qui a Internet, télécharger
   [`PREPARER_CLE_USB.bat`](https://github.com/ccheriot/cervantes-installation/releases/latest/download/PREPARER_CLE_USB.bat),
   le copier à la racine d'une clé USB (1 Go suffit), et le double-cliquer **depuis la clé**. Il y dépose
   la dernière version de la borne et Chrome hors ligne, environ 200 Mo.
2. Sur chaque écran, brancher la clé et double-cliquer **`INSTALLER_DEPUIS_LA_CLE.bat`**, puis choisir **3**.

Pour mettre un écran à jour sans Internet : refaire l'étape 1 avec la clé, puis relancer l'étape 2.
Le **serveur**, lui, a besoin d'Internet pour s'installer (environ 48 Go de modèles).

## Avant l'ouverture au public

- [ ] La page de diagnostic dit **Tout est prêt**.
- [ ] La caméra réelle est en service, pas la vidéo d'essai (`ESSAI_CAMERA.bat`).
- [ ] Un portrait d'essai complet sur l'écran tactile, puis le QR code scanné avec un téléphone : la
      page s'ouvre et le bouton **Save** permet d'enregistrer l'image.
- [ ] Les logiciels qui s'ouvrent au démarrage et pourraient passer devant la borne (Discord, outils de
      supervision, etc.) sont désactivés : Gestionnaire des tâches > **Applications de démarrage** >
      Désactiver.
- [ ] Le BIOS rallume le PC au retour du courant (voir plus haut).
- [ ] Un redémarrage du PC fait revenir la borne seule, sans toucher à rien.

## Au quotidien

Tout se trouve dans le dossier **C:\Borne** :

| Pour | Double-cliquer sur |
|---|---|
| Arrêter la borne (maintenance) | `ARRETER_BORNE.bat` ; redémarrer le PC la relance |
| Mettre à jour vers la dernière version | `METTRE_A_JOUR.bat` (Internet), ou relancer `INSTALLER_BORNE.bat` |
| Changer l'adresse du serveur d'un écran | `CHANGER_SERVEUR.bat` |
| Remettre le PC comme avant la borne (veille, notifications, démarrage automatique) | `RETABLIR_PC.bat`, puis redémarrer. Les fichiers restent dans C:\Borne ; Smart App Control ne se réactive pas |
| Préparer un rapport en cas de souci | `RAPPORT.bat` : un zip apparaît sur le Bureau (journaux, état de la borne, réglages sans les mots de passe, état du PC), à envoyer |
| Essayer sans caméra (une vidéo remplace la caméra) | `ESSAI_CAMERA.bat`, à chaque double-clic : vidéo duo, vidéo solo, caméra réelle. **Revenir à la caméra réelle avant l'ouverture au public.** |

Pour quitter l'écran de la borne au clavier : **Alt + F4**, puis `ARRETER_BORNE.bat` (sinon elle revient
d'elle-même au bout de 10 secondes).

La borne se surveille seule : si une partie s'arrête ou se fige, elle est relancée automatiquement, et le
PC redémarre en dernier recours. Les photos des visiteurs sont effacées de la borne en moins de
30 minutes.

## En cas de problème

Si l'écran d'accueil affiche **« Out of service »** (serveur injoignable, moteur d'image arrêté ou caméra
absente), la cause est écrite dessous, en anglais : **redémarrer le PC**, la borne repart seule.
Pendant la création du portrait, une barre dorée avance sous la citation : le calcul suit son cours.

1. **Avant de redémarrer**, double-cliquer sur `RAPPORT.bat` dans C:\Borne (Alt + F4 pour quitter
   l'écran de la borne). Un fichier `Rapport_borne_….zip` apparaît sur le Bureau : l'envoyer à Clément
   Chériot. Sur un écran séparé, le lancer sur l'écran en panne : il interroge aussi le PC de calcul.
2. Si RustDesk est installé, donner aussi son identifiant (il est dans le rapport) : le dépannage peut
   se faire à distance.
3. Redémarrer le PC résout la plupart des blocages.
