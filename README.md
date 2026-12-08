<p align="center">
  <a href="https://clearc.fr/pro"><img src="https://clearc.fr/og-pro.jpg" alt="Clearc, l'app d'audit de code" width="720"></a>
</p>
 
<h1 align="center">Clearc</h1>
 
<p align="center">
  <strong>L'audit de code, net.</strong><br>
  Auditez le code et le site en ligne d'une app sur votre machine, triez chaque point et exportez un rapport PDF prêt à envoyer.
</p>
 
<p align="center">
  <a href="https://github.com/ValentinGiraud-dev/clearc-releases/releases/latest"><strong>Télécharger la dernière version</strong></a>
  ·
  <a href="https://clearc.fr">clearc.fr</a>
  ·
  <a href="https://clearc.fr/exemple">Exemple de rapport</a>
</p>
 
---
 
Ce dépôt contient uniquement les **installeurs** de l'app Clearc et leurs notes de version. Le code source n'est pas public.
 
## Télécharger
 
| Système | Fichier |
|---|---|
| Mac Apple Silicon (M1 et suivants) | `Clearc_<version>_aarch64.dmg` |
| Mac Intel (macOS 11 et plus) | `Clearc_<version>_x64.dmg` |
| Windows 10 et 11 | `Clearc_<version>_x64-setup.exe` |
 
Tous les fichiers sont dans la [dernière release](https://github.com/ValentinGiraud-dev/clearc-releases/releases/latest).
Vous pouvez aussi passer par la [page de téléchargement](https://clearc.fr/pro), qui choisit le bon fichier pour vous.
 
Clearc est **gratuit pendant la bêta**. L'accès deviendra payant plus tard, et vous serez prévenu à l'avance.
 
## Ce que fait Clearc
 
- **Analyse locale** : le moteur tourne dans l'app, sans serveur. Le code ne quitte jamais votre ordinateur.
- **Plus de 50 contrôles, sans IA** : sécurité, dépendances, qualité, performance, SEO, accessibilité et RGPD, sur le code et sur le site en ligne. Une même analyse donne toujours le même résultat.
- **Un score sur 100** par catégorie et au global. Un problème critique (un fichier `.env` commité, par exemple) est signalé comme bloquant avant la mise en production.
- **Tri rapide** : chaque point se classe en « C'est un problème » ou « Faux positif », et le score se recalcule.
- **Plan d'action** : les corrections par priorité, avec un prompt prêt à donner à votre IA (Cursor, Claude, Lovable…).
- **Rapport PDF** prêt à envoyer au client.
- **Re-audit** : après les corrections, vos décisions de tri sont reprises et l'évolution du score s'affiche.
 
Les fichiers sensibles comme `.env` sont repérés mais **jamais lus** : Clearc vérifie seulement s'ils sont suivis par Git et couverts par le `.gitignore`.
 
La méthode, le calcul du score et les limites de l'audit sont expliqués sur [clearc.fr/methode](https://clearc.fr/methode).
 
## Installation
 
### Mac
 
1. Ouvrez le `.dmg` et glissez Clearc dans **Applications**.
2. Au premier lancement, macOS bloque l'app : Clearc n'est pas encore signé par Apple.
   Allez dans **Réglages Système › Confidentialité et sécurité**, puis cliquez sur **Ouvrir quand même**.
3. Les lancements suivants sont normaux.
 
### Windows
 
1. Lancez `Clearc_<version>_x64-setup.exe`.
2. Si SmartScreen s'affiche : **Informations complémentaires › Exécuter quand même**.
 
## Mises à jour
 
Clearc vous propose les nouvelles versions dans le menu de gauche et les installe en un clic, depuis l'app. Les mises à jour sont signées : l'app refuse tout fichier qui ne vient pas de ce dépôt.
 
## Vous préférez qu'on audite votre app ?
 
Clearc est aussi un service. Je m'appelle Valentin Giraud, développeur freelance fullstack français, basé à Lyon. J'audite les apps créées avec l'IA : l'outil trouve, je relis chaque point et je vous explique quoi corriger, dans quel ordre.
 
- [Demander un audit](https://clearc.fr/#demande) : devis gratuit et sans engagement
- [Voir un exemple de rapport](https://clearc.fr/exemple)
- [Lire le blog](https://clearc.fr/blog) : sécurité, RGPD et SEO des apps créées avec l'IA
 
## Un bug, une question ?
 
Écrivez-moi via le [formulaire de contact](https://clearc.fr/#demande), en précisant votre système et la version de Clearc (visible dans **Paramètres**).
 
---
 
<p align="center">
  © Valentin Giraud · Fait à Lyon · <a href="https://clearc.fr">clearc.fr</a>
</p>
 
