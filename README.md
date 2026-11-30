<div align="center">

# 🧠 Du classeur Excel à l'application de bureau

### 32 572 formules et 5 470 lignes de macros, remplacées par un double-clic.

Cotation du test de Szondi · Application Windows autonome · Réalisé par **ACT-IA**

</div>

> **Ceci est une présentation.** Le code source reste privé. Démonstration sur demande.

---

## Le problème

Beaucoup de métiers reposent sur un classeur Excel devenu indispensable, que plus personne n'ose toucher. Celui-ci servait à coter un test projectif utilisé en psychologie clinique, le test de Szondi. Son état des lieux :

| Constat | Mesure |
|---|---|
| Formules | 32 572 |
| Lignes de macros | 5 470 |
| Formules cassées | 154 |
| Dossiers conservés | un seul : chaque nouvelle passation écrasait la précédente |
| Contrôle de saisie | aucun |

Le format était arrivé au bout de ce qu'il permet.

## La solution

Une application de bureau qui reprend toute la logique du classeur, corrige ses anomalies et ajoute ce qui lui manquait.

- ⌨️ **Une saisie qui ne laisse rien passer.** Les dix passations sont vérifiées au fil de la frappe.
- ⚡ **Des résultats immédiats.** Profils et analyses se recalculent en direct.
- 🗂️ **De vrais dossiers.** Chaque personne suivie garde l'historique de ses sessions, comparables dans le temps.
- 📈 **Les courbes du classeur, commentées.** Le praticien retrouve ses repères, intitulés d'origine compris.
- 🖨️ **Des documents prêts à imprimer.** Une synthèse courte, un compte rendu détaillé avec ses points de vigilance, et le dossier intégral.
- 📚 **Des lectures sourcées.** Chaque interprétation est attribuée à son auteur, avec la référence et la page.
- 💾 **Sauvegarde et restauration**, plus une copie automatique à chaque ouverture.

## Comment ça marche

```mermaid
flowchart LR
    A["Saisie contrôlée des dix passations"] --> B["Moteur de calcul"]
    B --> C["Profils, analyses et courbes"]
    C --> D["Dossier suivi dans le temps"]
    C --> E["Documents imprimables"]
    D --> F["Base locale, sur le poste"]
```

## Ce qui fait la différence

| | |
|---|---|
| **Installation en un double-clic** | Aucune dépendance, aucune configuration, aucun prérequis technique. |
| **Rien ne sort du poste** | Les données sont stockées localement. Pas de serveur, pas de cloud, pas de compte. |
| **Un moteur vérifiable** | Les mêmes données produisent toujours le même résultat, ce qui permet de détecter la moindre régression. |
| **La règle métier écrite en français** | Une spécification lisible par le praticien fait foi, pas le code. |
| **Les anomalies tracées** | Chaque formule cassée du classeur est consignée, avec le traitement retenu. |
| **L'outil reste à sa place** | Il signale des configurations. L'interprétation appartient au praticien. |

## Sous le capot

| Couche | Choix |
|---|---|
| Application | Tauri, pour un exécutable Windows léger et autonome |
| Interface | React, TypeScript |
| Moteur de calcul | TypeScript pur, sans dépendance, sans effet de bord |
| Données | SQLite, en local |

## État du projet

Version 0.5.0. Moteur complet, dossiers, courbes, documents imprimables et bibliographie livrés. Dernière étape avant diffusion : la validation de l'installeur sur un poste vierge.

## Votre classeur est le prochain ?

La méthode se transpose à tout classeur devenu critique : inventaire des formules, règle métier réécrite en clair, moteur testé contre l'existant, puis une application que l'on installe sans service informatique.

---

<div align="center">

### Un besoin proche dans votre entreprise ?

**Parlons-en : le premier échange ne coûte qu'un café.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mickaël_Moisan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mickael-moisan-42605774/)
[![E-mail](https://img.shields.io/badge/E--mail-mickael.moisan@act--ia.fr-D97757?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:mickael.moisan@act-ia.fr)

[Voir mes autres réalisations](https://github.com/actia-mickael)

<sub>© ACT-IA, Mickaël Moisan. Tous droits réservés. Ce dépôt est une présentation : il ne contient pas le code source.</sub>

</div>
