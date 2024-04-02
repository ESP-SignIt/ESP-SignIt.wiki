# Spécifications :

## Lire un flux vidéo

* Une personne parlant la langue des signes
    * Une seule personne doit être présente dans le flux vidéo. La traduction pour plusieurs personnes à la fois dans une même vidéo est hors scope.
* De face
    * L'outil doit être capable de traduire une personne parlant la LSF face à la caméra. La traduction pour les personnes de côté ou fortement de biais ne fait pas partie du scope du projet. Selon l'implémentation, il n'est pas exclu que la reconnaissance fonctionne pour une personne légèrement de biais.
* Flux live ou vidéo enregistrée
    * L'outil doit pouvoir lire un flux vidéo. Ce flux vidéo peut aussi bien être un flux en direct qu'une vidéo pré-enregistrée.

## Identifier des signes
* Reconnaître un signe
    * L'outil doit être capable de reconnaitre un signe de la LSF réalisés par l'orateur présent dans la vidéo.
* Reconnaître une suite de signes
    * L'outil doit être capable de reconnaitre une série de signes de la LSF réalisés par l'orateur présent dans la vidéo.
* Différencier les signes ‘alphabet et nombre’ 
    * Les signes représentant l'alphabet et les nombres doivent être reconnus et traités de façon différenciée, étant différent de signes représentant directement des mots.
* Être fiable à 90%
    * L'outil doit reconnaitre avec succès au moins 90% des signes réalisés par l'orateur. _Cible arbitraire, à redéfinir à partir des POC et benchmarks qui seront réalisés._
* Chaque signe doit être identifié moins d’une seconde après sa réalisation
    * L'outil doit être capable de reconnaitre des signes rapidement, en particulier dans un contexte de flux vidéo en direct. La reconnaissance du signe est une étape nécessaire à la compréhension et traduction des phrases, il faut donc que cette étape soit réalisée rapidement pour permettre une traduction réactive.

## Déduire des phrases à partir des signes
* Décomposer les suites de signes en phrase LSF
    * L'outil doit être capable, à partir d'une suite de signes, d'identifier une phrase complète de LSF.
* Reconstruire en phrase en français 
    * À partir d'une phrase complète de LSF, l'outil doit être capable de traduire cette phrase en français.
* Afficher cette phrase sur le flux vidéo 
    * L'outil doit être capable de retourner les phrases traduites. 
    * Ces phrases doivent ensuite être affichées sur le flux vidéo par l'outil. Ces phrases traduites suivront un format adapté au type de flux vidéo : sous-titrage en live pour un flux en direct, ou bien transcription, fichier de sous-titres et/ou incrustation pour une vidéo enregistrée.
* Prononcer cette phrase en utilisant la synthèse vocale
    * Des modules de l'outil doivent permettre d'entendre les phrases via de la synthèse vocale.
* Chaque phrase est traduite, retournée et affichée moins de trois secondes après la fin de la phrase.

## Solution modulaire
* Outil constitué de différents modules
    * L'architecture complète n'est fixée, mais l'outil doit être modulaire.
    * Un même module de traduction doit pouvoir être utilisé avec différentes interfaces graphiques.
* Compatibilité Linux/Windows/Android
    * L'outil doit être compatible aussi bien avec des systèmes Unix que Windows. Il doit aussi être compatible avec les téléphones Android.
* CLI fourni
    * L'outil doit fournir une interface de type Command Line.

## Addendum
Dans le cas des vidéos pré-enregistrées, les contraintes de temps seront moins strictes pour augmenter la fiabilité du résultat. Pour rappel, dans le cas d'une vidéo, l’outil doit être capable de fournir une transcription, un fichier de sous-titres (phrases + timing dans la vidéo) et/ou la vidéo avec les sous-titres incrustés.
