# Chez Nest

Site vitrine d'un café solidaire premium, en un seul fichier HTML autonome.

**Voir le site : https://ntimera-vibe.github.io/chez-nest/**

> **Projet fictif de démonstration.** Chez Nest n'est pas une entreprise réelle.
> Les produits, les prix, les partenariats producteurs et les engagements
> solidaires présentés sont imaginaires et ne correspondent à aucune activité
> commerciale. Ce site est un exercice de conception web.

## Ce que contient le site

Six pages avec navigation par ancre : accueil, notre histoire, catalogue de huit
cafés et thés, engagement solidaire, quiz interactif de huit questions, contact.

## Parti pris technique

**Un seul fichier, zéro dépendance externe.** Tout est embarqué : le CSS, le
JavaScript, et jusqu'aux polices de caractères encodées directement dans le
fichier. Le site s'affiche à l'identique hors ligne, et aucune donnée de
visiteur n'est transmise à un tiers, ce qui évite au passage la question du
consentement RGPD posée par les polices hébergées chez Google.

**Sons générés à la volée.** Les retours sonores du quiz sont synthétisés par
l'API Web Audio, sans aucun fichier son.

**Accessibilité traitée comme une contrainte de conception, pas comme une
finition.** Navigation au clavier complète, focus déplacé sur le titre à chaque
changement de page, zones de mise à jour annoncées au lecteur d'écran, réponses
du quiz signalées autrement que par la couleur, hiérarchie de titres continue,
et contrastes vérifiés au niveau WCAG AA sur chaque texte de chaque page.

## Vérification

Le site est contrôlé par un script d'audit automatisé qui pilote un vrai
navigateur : contrastes calculés en sRGB, structure sémantique, étiquettes de
formulaire, focus clavier, erreurs JavaScript, dépendances réseau. Résultat
actuel : aucun défaut détecté sur les six pages.

## Licence

Le code est libre de réutilisation. Les polices embarquées, Playfair Display et
Work Sans, sont sous licence SIL Open Font License, qui autorise explicitement
l'hébergement en propre.
