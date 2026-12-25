# Fondements mathématiques de la VaR et de l'Expected Shortfall

> **Projet académique de groupe – Master 2 Monnaie, Banque, Finance – Gestion des Risques Financiers (EGRF), Université de Rouen Normandie.**
> Réalisé par **Hamed Abikanlou, Jean Martial Anaonou, Babacar Ba et Mansour Boye**, sous la direction de M. Cyril Dell'Eva.

## Objectif

Présenter les deux grandes mesures du **risque de marché** : leur origine, leur définition mathématique, leur calcul et leurs limites, puis expliquer pourquoi l'**Expected Shortfall** complète (et corrige en partie) la **Value at Risk**.

## 1. La Value at Risk (VaR)

**Origine.** Développée dans les années 1990 par J.P. Morgan (système *RiskMetrics*), la VaR est devenue un standard international de mesure du risque de marché, notamment avec les accords de Bâle II.

**Idée.** La VaR est la perte maximale qu'un portefeuille peut subir sur un horizon donné, pour un niveau de confiance fixé.
Exemple : une VaR à 95 % sur un jour signifie qu'il y a 5 % de chances que la perte journalière dépasse ce montant.

**Définition.** Soit $L$ la perte du portefeuille sur l'horizon considéré. La VaR au niveau de confiance $\alpha$ est le quantile $\alpha$ de la distribution de $L$ :

$$\mathrm{VaR}_\alpha(L) = \inf\{\, l \in \mathbb{R} \mid P(L \le l) \ge \alpha \,\}$$

**Cas paramétrique (loi normale, moyenne nulle).**

$$\mathrm{VaR}_\alpha = z_\alpha \times \sigma \times P$$

avec $P$ la valeur du portefeuille, $\sigma$ la volatilité sur la période et $z_\alpha = \Phi^{-1}(\alpha)$ : $z_{95\%} \approx 1{,}65$ et $z_{99\%} \approx 2{,}33$.

**Cas de plusieurs facteurs de risque corrélés (forme matricielle).**

$$\mathrm{VaR}_\alpha = z_\alpha \times \sqrt{M_{POS} \times M_{COV} \times M_{POS}^{T}}$$

avec $M_{POS}$ le vecteur des positions et $M_{COV}$ la matrice de covariance des facteurs de risque.

**Limites de la VaR**

| Catégorie | Limite | Conséquence |
|---|---|---|
| Distribution | Suppose souvent une loi normale | Sous-estime les pertes extrêmes (queues épaisses) |
| Cohérence | Pas toujours sous-additive | Peut pénaliser la diversification |
| Portée | Ignore l'ampleur des pertes au-delà du seuil | Sous-évalue le risque réel |
| Agrégation | Dépend de corrélations supposées stables | Instable en période de crise |
| Linéarité | Approximation Delta | Erreurs sur les produits non linéaires (options) |
| Historique | Dépend de la fenêtre d'observation | VaR instable dans le temps |
| Dynamique | Mesure statique | Ne prévoit pas la contagion |

## 2. L'Expected Shortfall (ES), ou Tail VaR

**Idée.** L'ES est la **perte moyenne au-delà de la VaR** : là où la VaR donne un seuil, l'ES mesure la gravité moyenne des pertes extrêmes.

**Définition.**

$$\mathrm{ES}_\alpha(L) = E\left[\,L \mid L > \mathrm{VaR}_\alpha(L)\,\right] = \frac{1}{1-\alpha}\int_\alpha^1 \mathrm{VaR}_p(L)\,dp$$

L'ES est donc la moyenne des VaR de tous les niveaux supérieurs à $\alpha$.

**Cas paramétrique (loi normale, moyenne nulle).**

$$\mathrm{ES}_\alpha = \beta_\alpha \times \sigma \times P \quad \text{avec} \quad \beta_\alpha = \frac{\varphi(z_\alpha)}{1-\alpha}$$

soit $\beta_{95\%} \approx 2{,}06$ et $\beta_{99\%} \approx 2{,}67$. L'ES est donc toujours supérieur à la VaR au même niveau de confiance.

**Une mesure de risque cohérente** (Artzner et al., 1999). Une mesure de risque $\rho$ est cohérente si elle vérifie :

| Propriété | Formule |
|---|---|
| Monotonie | $X \le Y \Rightarrow \rho(X) \le \rho(Y)$ |
| Invariance par translation | $\rho(X + c) = \rho(X) + c$ |
| Homogénéité positive | $\rho(\lambda X) = \lambda\,\rho(X)$ pour $\lambda \ge 0$ |
| Sous-additivité | $\rho(X + Y) \le \rho(X) + \rho(Y)$ |

L'ES vérifie ces quatre propriétés ; la VaR ne vérifie pas toujours la sous-additivité.

**Limites de l'ES**
- Forte sensibilité aux données extrêmes et aux valeurs atypiques.
- Calcul plus complexe (intégration numérique, simulations de Monte-Carlo).
- Dépendance au modèle de distribution choisi.
- Moins intuitive à interpréter pour des décideurs non spécialistes.

## Ce que j'en retiens

- La VaR répond à la question « jusqu'où puis-je perdre dans 95 % des cas ? », mais pas à « combien puis-je perdre dans les 5 % restants ? ».
- L'ES répond à cette deuxième question et respecte la logique de diversification : c'est pourquoi la réglementation de marché (FRTB, Bâle III) l'a retenue à la place de la VaR.
- Aucune mesure n'est parfaite : le choix du modèle de distribution reste déterminant.

## Fichiers

| Fichier | Contenu |
|---|---|
| `README.md` | Synthèse du projet |
| `Presentation_VaR_ES.pdf` | Support de présentation du groupe |

---

**Babacar Ba** – Étudiant en Master 2 Monnaie, Banque, Finance (Gestion des Risques Financiers), Université de Rouen Normandie · [Site personnel](https://babacar-ba.github.io)
