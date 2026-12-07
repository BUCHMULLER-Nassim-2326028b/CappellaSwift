# Cappella : réécrire un logiciel de doublage en Swift pour Mac et Windows

Un ami avait besoin d'utiliser Cappella sur son MacBook Pro Apple Silicon. Le logiciel dont il disposait avait été conçu pour Windows, et les solutions de compatibilité ne répondaient pas correctement à son besoin. J'ai commencé une réécriture en Swift pour lui permettre de travailler sur Mac.

Cappella est à l'origine un logiciel de bande rythmo développé par Chinkel pour le doublage. Il sert à écrire des dialogues et à les synchroniser avec une vidéo. Mon travail porte sur une nouvelle implémentation, réalisée sans accès à son code source, avec une interface macOS native et la lecture des projets DetX de l'application d'origine.

Le projet s'est ensuite étendu à Windows. Les deux versions sont écrites en Swift et partagent le même moteur métier, avec SwiftUI et AppKit sur Mac, WinUI 3 via Swift-WinRT sur Windows.

![Éditeur Cappella sous Windows : script à gauche, image à droite, cartouche de timecode et bande rythmo à quatre pistes en bas.](images/editeur-windows.png)

*Capture de la version Windows avec la scène de test du dépôt. Aucun film n'est chargé : la zone vidéo affiche la mire de l'application.*

## Comprendre l'outil avant de le réécrire

Une bande rythmo présente les dialogues sur un axe temporel qui défile sous l'image. Le texte arrive devant un repère fixe au moment où il doit être prononcé. Sa largeur et ses signes de synchronisation traduisent le rythme de la réplique.

Pour ce projet, il fallait comprendre les conventions de Cappella : l'organisation des pistes, les signes, les boucles et les raccourcis utilisés pendant la détection et la saisie. Ces habitudes influencent autant l'interface que les règles du document.

Le dépôt conserve un inventaire des menus relevés dans le binaire d'origine, une analyse anonymisée de la structure d'un DetX et une documentation des raccourcis. Ces références ont servi à reconstruire les comportements. Elles permettent aussi de distinguer les fonctions reproduites de celles qui demandent encore une comparaison avec l'original.

## Organiser l'écran autour du travail de synchronisation

L'éditeur conserve une disposition adaptée au travail sur les dialogues. Le script occupe la partie gauche, la vidéo la partie droite et la bande rythmo s'étend sur toute la largeur en bas. Le cartouche placé sous le script rassemble le timecode, la boucle courante et les indications audio.

Cette organisation permet de passer du texte à l'image, puis à sa position sur la bande. La même réplique existe dans le script pour être lue et sur la rythmo pour être calée. Les dialogues et la boucle en cours prennent une teinte rouge, ce qui aide à retrouver la position de lecture dans la liste.

Les proportions des panneaux sont ajustables. On peut donner davantage de place à l'image, élargir le script ou augmenter la hauteur de la bande. La version Windows conserve ces proportions dans ses préférences. Le réglage fait partie du confort de travail, notamment lorsque la taille de l'écran change.

J'ai gardé une forte densité d'information : les commandes principales restent dans les menus, les indications temporelles sont regroupées et la bande dispose de ses propres repères. Le design doit permettre de reconnaître rapidement la piste et le moment sur lesquels on intervient.

## Dessiner une bande qui représente le temps

La rythmo comporte quatre pistes. La piste sélectionnée se distingue par son fond, tandis que les graduations, les séparations et le repère de lecture restent visibles. Les boucles sont signalées en bleu ; les signes de début et de fin de phrase utilisent respectivement du vert et du rouge.

Les noms de rôles apparaissent près des répliques. Les changements de plan traversent les pistes, mais sont dessinés avant les phrases afin de ne pas masquer leurs libellés. L'ordre des couches participe donc directement à la lisibilité.

La police de bande par défaut est PreludeFLF, embarquée avec les distributions. Son dessin incliné rappelle l'écriture des bandes rythmo. La taille et la famille restent modifiables depuis les préférences, avec un choix parmi les polices installées.

Sur Mac, le dessin passe par un `Canvas` SwiftUI. Les textes sont mesurés, puis transformés horizontalement pour occuper leur intervalle temporel. Un segment de deux secondes doit couvrir la distance correspondant à ces deux secondes, quelle que soit sa longueur typographique naturelle.

Le zoom agit sur le nombre de pixels par seconde. La position d'un élément est calculée à partir de son écart avec l'image courante, multiplié par cette échelle. Dans l'éditeur, le repère reste au centre de la bande ; les phrases et leurs signes se déplacent autour de lui.

## Préserver la lisibilité en thème sombre

Le projet propose un thème clair et un thème sombre. Les fonds des panneaux et des pistes, la couleur du texte et celle des indications actives sont adaptés à chaque présentation.

![Éditeur Cappella sous Windows en thème sombre, avec les mêmes répliques et les quatre pistes de la bande.](images/capture-dark-edition.png)

*Le thème sombre conserve les repères colorés et différencie la piste active des autres pistes.*

La difficulté consiste à préserver les contrastes utiles à l'édition. Les signes doivent rester reconnaissables sur des fonds de luminosité différente. La sélection d'une piste, le rôle et la position de lecture ne doivent pas se confondre.

Sur Mac, le thème touche également l'icône du Dock, avec une variante de la ressource graphique. Sur Windows, la barre de titre et les contrôles internes suivent l'apparence choisie dans l'application. Les sélecteurs de fichiers conservent le comportement natif du système.

## Séparer l'édition de la lecture

Un mode lecture inspiré de Joker propose une autre disposition : l'image à gauche, les informations de timecode et de rôles à droite, puis une bande beige en bas. Le repère fixe se trouve au premier sixième de la largeur. Les dialogues à venir restent ainsi visibles sur une grande partie de la bande.

![Mode lecture de Cappella sous Windows : bande beige en bas, panneau de timecode et de rôles à droite.](images/capture-light-lecture.png)

*Le mode lecture avec la scène synthétique du dépôt. La zone image reste noire en l'absence de vidéo.*

La colonne des rôles défile progressivement avec le temps. Elle évite un déplacement brutal de toute la liste à chaque nouvelle réplique. Le titre du projet, le numéro de boucle et le prochain timecode complètent cette présentation.

Ce mode est aussi la base de l'export vidéo. Sa scène est définie dans le moteur commun en coordonnées de référence de 1 920 × 1 080. Les interfaces adaptent cette scène à la fenêtre et les exporteurs l'utilisent pour produire les images du fichier final.

Le mode vidéo seule reste distinct. Il agrandit la vidéo dans l'espace de travail tout en conservant les menus. Le retour à l'éditeur restaure ses séparateurs et garde le lecteur ainsi que sa position.

## Partager les règles, conserver des interfaces natives

Le portage Windows a conduit à séparer les responsabilités du projet. `CappellaCore` contient le modèle du document, la lecture et l'écriture DetX, les opérations d'édition et les règles audio communes. Il ne dépend pas de SwiftUI ou de WinUI.

![Architecture de Cappella : les interfaces natives Mac et Windows utilisent un moteur Swift partagé, avec des couches multimédias propres à chaque système.](images/architecture.svg)

*Le moteur commun porte les règles du projet. Chaque plateforme conserve ses contrôles, ses événements et ses décodeurs natifs.*

Sur Mac, `CappellaSession` gère notamment la session du document, les événements d'ouverture du Finder et l'adaptation des menus AppKit. L'interface associe SwiftUI aux composants AppKit nécessaires pour la saisie, les fenêtres et certains contrôles.

Sur Windows, Swift-WinRT permet d'utiliser WinUI 3 depuis Swift. Des projections générées exposent les API du système. Une petite couche C/C++ complète l'intégration pour le décodage multimédia, les polices et certaines opérations de fenêtre.

Cette séparation permet de corriger une règle d'édition une seule fois. La recherche d'une phrase, les vitesses de transport ou le contrôle des chevauchements utilisent les mêmes règles sur les deux plateformes, même lorsque leur présentation diffère.

## Saisir du texte sur une surface déformée

Une réplique étirée sur la bande ne se comporte pas comme le contenu d'un champ de texte ordinaire. Le curseur doit correspondre au texte dessiné, la sélection doit rester cohérente et les modifications ne doivent pas déplacer les signes de manière arbitraire.

Sur Mac, j'utilise un `NSTextView` pour conserver les fonctions de saisie natives : sélection, presse-papiers, caractères composés et méthodes de saisie. Il est intégré dans SwiftUI. Son contenu est mis à jour lorsqu'il change réellement, avec une protection pendant la composition de texte, afin que les rafraîchissements de l'interface ne viennent pas interrompre la frappe.

Sur Windows, un champ natif invisible reçoit la saisie pendant que la bande dessine le texte étiré, la sélection et le curseur. Le champ reste focusable et prend en charge les accents, AltGr et le presse-papiers. La géométrie affichée doit ensuite correspondre à ses positions de sélection.

Le modèle utilise des positions en scalaires Unicode, tandis que les composants natifs peuvent exprimer leurs sélections en UTF-16. Les conversions doivent tenir compte de cette différence. Un caractère composé ou un emoji ne peut pas être traité comme un simple octet de texte.

## Donner un sens explicite à la fin d'une phrase

Une nouvelle phrase peut rester ouverte pendant la saisie et la lecture. Sa fermeture est une action explicite : Entrée ou un signe de sortie fixe sa fin à la position courante.

Le modèle conserve cet état avec `pendingEnd`. Il distingue la borne nécessaire à la prévisualisation d'une véritable sortie de phrase. La borne provisoire ne doit donc pas apparaître comme un signe visible ou être exportée comme une décision de synchronisation.

Les signes internes associent une image à une position dans le texte. Le rendu découpe la réplique entre ces ancrages, puis étire séparément chaque segment. Déplacer un signe modifie ainsi le calage d'une portion de phrase.

Les opérations d'édition contrôlent l'ordre des ancrages et l'espace disponible sur la piste. Un collage peut traverser une boucle, mais il ne doit pas écraser une autre phrase. Le choix du rôle et les confirmations de l'interface s'appuient sur ces règles communes.

## Synchroniser une position exacte et un mouvement continu

Les positions du projet sont enregistrées en nombres entiers d'images. Cette représentation convient aux signes et aux timecodes, mais un défilement limité à ces positions serait saccadé sur un écran qui se rafraîchit plus souvent que la vidéo.

Le rendu conserve donc une position fractionnaire pour le mouvement, tandis que le timecode affiche l'image courante. Une fonction commune traite aussi les petites erreurs numériques lors de la conversion entre secondes et images : une position censée tomber exactement sur une image ne doit pas revenir juste avant elle à cause d'un arrondi flottant.

Sur Windows, les positions fournies par le lecteur peuvent arriver par paliers. Une horloge monotone interpole leur évolution. Lorsqu'une nouvelle mesure arrive, les petits écarts sont corrigés progressivement par la vitesse, afin d'éviter un saut visible de la bande.

Le déplacement est confié à Windows Composition, indépendamment de la mise en page XAML. Les éléments visibles sont recherchés dans un index trié ; les bornes maximales cumulées permettent de retrouver les phrases qui traversent la zone affichée, même lorsqu'elles commencent plus tôt.

Cette organisation réduit les reconstructions pendant la lecture. Les géométries sont recalculées lors d'une modification du document ou de la présentation, puis déplacées pendant le transport.

## Traiter l'audio avant et arrière

Le logiciel permet de changer de sens et de vitesse, avec des commandes de Jog et de Shuttle. Le retour arrière demande un traitement audio spécifique : une vitesse négative du lecteur vidéo ne suffit pas à produire le son attendu.

Les médias sont décodés avec AVFoundation sur Mac et Media Foundation sur Windows. Le moteur commun traite ensuite les échantillons PCM et distingue la version originale (VO) de la version internationale (VI). Avec deux canaux, le premier correspond à la VO et le second à la VI ; avec quatre canaux, les deux premiers forment la VO stéréo et les deux suivants la VI stéréo.

La lecture normale ne doit pas attendre la préparation du son inversé. Pour les formats PCM pris en charge, les données peuvent être lues par blocs à la demande. Le cache est réservé au retour arrière et peut être réutilisé lors d'une ouverture ultérieure.

L'inversion porte sur les trames d'échantillons, en conservant l'ordre des canaux à l'intérieur de chaque trame. Le cache tient compte de l'identité du fichier, de sa taille et de sa date de modification. Un manifeste n'est écrit qu'une fois la préparation terminée.

Cette préparation peut demander du temps et de l'espace disque. Les codecs et la synchronisation restent à vérifier avec davantage de médias réels, particulièrement en lecture inverse.

## Ouvrir un DetX sans perdre ses informations

La compatibilité avec les projets existants donne son utilité au portage. Le lecteur DetX interprète le XML pour reconstruire les rôles, les répliques, les signes et les repères temporels.

Le projet conserve aussi le document source. Lors de l'écriture, les éléments modifiés sont mis à jour dans cette structure afin de préserver les informations que l'éditeur n'expose pas. Les rôles, les phrases et les signes gardent des références à leurs éléments d'origine.

Un cas particulier concerne les lignes inachevées : elles ne doivent pas être transformées en phrases terminées par l'ajout d'une sortie inventée. Certaines structures non prises en charge provoquent également une erreur explicite plutôt qu'une interprétation approximative.

Le format de travail `.cappellaproject` sérialise le modèle avec `Codable`. Les écritures passent par un remplacement atomique. La compatibilité DetX reste un chantier de validation : les variantes de fichiers et la réouverture des exports dans le logiciel original doivent encore être testées plus largement.

## Pouvoir revenir sur une opération

L'historique du projet est indépendant des mécanismes d'annulation des interfaces natives. Il conserve les états précédents et suivants, avec des groupes de modification pour traiter une saisie comme une transaction. Annuler la saisie en cours peut ainsi restaurer le projet et son historique avant cette opération.

La sauvegarde automatique crée des copies de récupération séparées du document source. Chaque projet ouvert possède une identité unique, ce qui évite de confondre les sauvegardes de plusieurs fenêtres. L'intervalle est réglable et la fonction peut être désactivée.

L'ouverture d'un autre projet demande aussi de traiter les modifications en cours : enregistrer, les abandonner ou annuler l'ouverture. Ces comportements sont moins visibles que la bande, mais ils comptent lorsqu'on travaille longtemps sur un document.

## Exporter le script et la présentation de lecture

L'export RTF propose plusieurs présentations : page de garde, liste des rôles, croisillé et script classique ou documentaire. Il permet également de filtrer par rôle et d'inclure les timecodes de sortie. L'ordre des boucles et des répliques vient du moteur commun.

L'export MP4 reprend la scène du mode lecture. Il propose une plage de timecodes, une définition 720p ou 1080p et une cadence de sortie de 24, 25, 30 ou 60 images par seconde. La cadence du projet continue à définir ses timecodes, indépendamment de celle de l'export.

Sur Mac, le rendu utilise Core Text et l'encodage passe par `AVAssetWriter`. Windows dessine la scène hors écran avec GDI et utilise Media Foundation pour l'encodage. Les lecteurs d'export sont distincts du transport de l'éditeur. La progression et l'annulation sont prévues, et le fichier final remplace un fichier temporaire après sa finalisation.

Cet export reste expérimental et peut être très lent. La version documentée utilise les encodeurs natifs ; FFmpeg n'y est pas intégré.

## Construire et vérifier les distributions

Swift Package Manager organise le moteur, les interfaces et leurs tests. La configuration sélectionne les cibles propres à chaque système. Les workflows GitHub Actions prévoient des compilations natives pour macOS Apple Silicon, Windows x64 et Windows ARM64.

Les contrôles portent sur les règles d'édition, la navigation et les conversions temporelles. Des scripts complètent ces tests en lançant l'application, en ouvrant un DetX et en vérifiant la saisie sur la bande. Un scénario utilise aussi un projet synthétique de mille phrases.

Sur Windows, les projections WinRT sont générées à partir des API utilisées. Le packaging sélectionne les DLL nécessaires et produit une archive portable ainsi qu'un installateur Inno Setup. Sur Mac, la distribution contient le bundle de l'application.

Le portage a bénéficié d'une assistance par modèle de langage. Les tests, les comparaisons avec l'original et les retours d'utilisation restent nécessaires pour vérifier le comportement du résultat.

## Les limites actuelles

Les deux interfaces ne proposent pas encore exactement les mêmes fonctions. L'enregistrement microphone et la détection automatique des plans sont disponibles côté Mac et restent à porter sur Windows. La projection Windows est également moins complète.

Le déplacement de plans et plusieurs outils de l'application d'origine demandent encore du travail. La compatibilité des anciens projets, les codecs, le rendu typographique et la lecture inverse nécessitent des validations supplémentaires en situation d'utilisation. Windows ARM64 reste aussi en cours de validation.

La signature commerciale Windows et la notarisation Mac ne sont pas encore en place. La suite du projet porte sur ces vérifications, la parité entre plateformes et les performances de l'export vidéo, tout en conservant la compatibilité des documents et les habitudes de travail de Cappella.
