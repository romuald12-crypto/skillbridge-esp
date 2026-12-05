# SkillBridge : la première mission IT, encadrée

## 1. Problème
- Les étudiants en informatique savent coder, tester et analyser des données, mais on leur demande de l'expérience pour être recrutés.
- Les TPE et PME ont des besoins IT ponctuels (automatiser un reporting, créer un petit site), sans budget pour un prestataire.
- *Preuves de terrain : à compléter avec les résultats des entretiens.*

## 2. Personas
- **Étudiant L2/L3 en informatique** (cible prioritaire) : projets scolaires, pas d'expérience professionnelle, candidatures sans réponse.
- **Dirigeant de TPE/PME** (cible secondaire) : besoin ponctuel, faute de budget pour un prestataire.

## 3. Solution
SkillBridge propose quatre étapes pour chaque première mission :
1. **Profil** : compétences et projets scolaires.
2. **Mission par niveau** : missions adaptées au niveau de l'étudiant.
3. **Mentor** : un professionnel cadre la mission et aide en cas de difficulté.
4. **Validation** : le livrable est vérifié selon une grille fixée dès le départ, et ajouté au portfolio.

## 4. Parcours utilisateur (exemple)
Une PME compile ses ventes chaque semaine sous Excel. Un étudiant de 2e année automatise le rapport en Python. La PME gagne du temps, l'étudiant gagne sa première référence.

## 5. Concurrence
Voir [analyse-concurrentielle.md](analyse-concurrentielle.md).
Notre différence : aucune plateforme étudiée ne combine missions IT courtes, par niveau, avec mentor et grille de validation.

## 6. Modèle économique
- **Source de revenus** : commission de 10 % sur chaque mission, payée par la PME.
- **Exemple** : une mission facturée 300 € rapporte 30 € à SkillBridge ; l'étudiant reçoit 270 €.
- **Pourquoi ce taux** : plus accessible que les plateformes existantes pour les TPE et PME, tout en finançant le mentorat et la validation.
- **À vérifier** : le taux sera ajusté après les entretiens avec les PME.

## 7. Faisabilité
- **MVP** : formulaire de profil étudiant, catalogue de missions par niveau, candidature, validation manuelle par l'équipe.
- **Technologies** : Next.js (interface), Supabase (base de données et connexion), Vercel (hébergement de l'application).
- **Faisabilité technique** : technologies connues de l'équipe, déploiement possible en quelques jours pour un MVP.
- **Site vitrine** : page statique hébergée sur GitHub Pages (lien à ajouter une fois en ligne).
- **Contrainte** : le matching automatique et la messagerie viendront après le MVP.

## 8. Charge de travail sur deux ans
- Profil étudiant et entreprise
- Catalogue et publication de missions
- Matching par compétences et niveau
- Mentorat et suivi
- Validation des livrables
- Messagerie
- Portfolio et historique des missions

## 9. Prochaines étapes
- Confirmer le besoin auprès de 10 étudiants et 10 dirigeants.
- Développer le MVP.
- Tester avec un premier groupe d'étudiants et de PME.
