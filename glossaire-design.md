# Glossaire Design UI/UX

---

## A

**Accessibilité** — L'interface est utilisable par tous dans toutes les conditions (daltonisme, malvoyance, handicap moteur, contexte difficile). Priorité 3 dans la hiérarchie de qualité design.

**Affordance** — Signal visuel qui indique qu'un élément est interactif. Ex : un bouton qui ressemble à un bouton invite naturellement au clic.

**Activation** — Moment où l'utilisateur comprend et ressent la valeur réelle du produit pour la première fois. Le design doit accélérer ce moment.

**Aria (Accessible Rich Internet Applications)** — Attributs HTML qui donnent du contexte aux navigateurs et lecteurs d'écran pour les composants non standards. Ex : `role="switch"`, `aria-expanded="true"`, `aria-label="Notifications actives"`, `aria-hidden`. Sans aria, un lecteur d'écran dit juste "div" — avec aria il dit "Notifications actives, interrupteur, activé". Obligatoire sur : modals, dropdowns custom, toggles animés, tout composant qui n'est pas un élément HTML natif.

**Atomic Design** — Méthode de découpage UI en niveaux : atome (bouton) → molécule (champ de formulaire) → organisme (formulaire complet) → template → page.

---

## B

**Banner** — Notification persistante affichée en haut de page, généralement pour des messages importants système. Contrairement au toast, elle ne disparaît pas automatiquement.

**Below the fold** — Partie de la page non visible sans scroller. Contenu moins prioritaire.

**Border radius** — Arrondi des coins d'un élément. Valeur faible = austère/pro, valeur forte = friendly/moderne.

**Breakpoint** — Point de rupture responsive où la mise en page change selon la largeur d'écran. Ex : mobile < 768px, tablet < 1024px, desktop > 1024px.

**Business thinking** — Approche qui relie chaque décision UI à un objectif business mesurable (conversion, rétention, activation). Ce qui distingue un designer senior d'un designer junior.

---

## C

**Cap height** — Hauteur des lettres majuscules dans une police. Utile pour aligner précisément des éléments avec du texte.

**Card** — Conteneur visuel délimité (ombre ou bordure) regroupant des infos liées. Unité de base des interfaces modernes.

**Chip** — Petit élément interactif compact représentant un tag, filtre ou choix. Ex : filtres de recherche cliquables.

**Clarté visuelle** — L'utilisateur comprend immédiatement ce qu'il voit et ce qu'il doit faire. Hiérarchie lisible, actions évidentes. Priorité 2 dans la hiérarchie de qualité design.

**Cohérence système** — L'interface se comporte de façon prévisible et uniforme d'un écran à l'autre. Mêmes tokens, mêmes patterns, mêmes conventions. Priorité 4 dans la hiérarchie de qualité design.

**Contrast ratio** — Rapport de luminosité entre texte et fond. WCAG AA exige minimum 4.5:1 pour le texte normal, 3:1 pour le grand texte.

**Contraste dynamique** — Ratio de contraste qui reste valide dans tous les états du composant (default, hover, disabled, error).

**Conversion** — Pourcentage d'utilisateurs qui accomplissent l'action principale d'un écran. Un bon design maximise ce chiffre.

**Coût cognitif** — Effort mental que l'utilisateur doit fournir pour comprendre et utiliser l'interface. Plus le coût est élevé, plus le risque d'abandon est grand.

**CSS vs JS animations** — Les animations CSS sont exécutées par le GPU du navigateur — fluides et peu coûteuses. Les animations JS sont exécutées par le CPU — plus lourdes, à éviter pour les micro-interactions.

**CTA (Call To Action)** — Élément cliquable principal qui déclenche l'action souhaitée. Ex : bouton "S'inscrire", "Acheter", "Continuer".

---

## D

**Dead end** — Écran sans sortie claire pour l'utilisateur. Erreur de flow critique — toujours prévoir une action possible.

**Delight** — Micro-interaction qui surprend positivement l'utilisateur sans être attendue. Renforce l'attachement au produit.

**Design token** — Variable de design nommée et réutilisable (couleur, spacing, radius). Ex : `--primary: #4FC3F7`.

**DOM (Document Object Model)** — Structure arborescente d'une page HTML. Plus le DOM est complexe et imbriqué, plus le navigateur rame pour le calculer et l'afficher. Un DOM minimal = une interface plus rapide.

**Drawer** — Panel qui glisse depuis le bord de l'écran (gauche, droite, bas). Alternative à la modal pour du contenu secondaire.

**Drop shadow** — Ombre portée sous un élément pour créer une impression de profondeur et d'élévation.

**Drop-off** — Moment où l'utilisateur abandonne un écran sans avoir accompli l'action principale. Identifier le risque de drop-off avant de designer force à anticiper les points de friction et à concevoir l'écran pour les minimiser. Ex : 40% des utilisateurs qui cliquent sur "mot de passe oublié" = drop-off sur le champ password.

---

## E

**Esthétique avancée** — La dimension visuelle fine : animations, micro-interactions, polish graphique. La cerise sur le gâteau, jamais la fondation. Priorité 5 dans la hiérarchie de qualité design.

**Elevation** — Profondeur simulée par les ombres. Plus un élément est "haut", plus son ombre est diffuse. Concept central du Material Design.

**Empty state** — État d'un écran quand il n'y a pas encore de contenu. Doit toujours guider vers une première action, jamais rester vide.

**Error state** — État visuel d'un composant en cas d'erreur. Toujours : couleur rouge/destructive + icône + message explicite.

---

## F

**FAB (Floating Action Button)** — Bouton d'action principal flottant, généralement rond, positionné en bas à droite. Réservé à l'action la plus importante de l'écran.

**Feedback visuel** — Réponse visuelle immédiate à une action utilisateur. Ex : bouton qui change de couleur au clic, spinner de chargement.

**Focus state** — État visuel d'un élément quand il reçoit le focus clavier (outline visible). Obligatoire sur : boutons, inputs, liens, selects, checkboxes, toggles. Sans focus state visible, un utilisateur naviguant au clavier ne sait pas où il se trouve dans l'interface — indispensable pour l'accessibilité.

**Fold** — Limite basse de la zone visible sans scroll. "Above the fold" = ce que l'utilisateur voit en premier.

**Friction bloquante** — Obstacle dans le flow qui empêche l'utilisateur d'avancer. Exemples : formulaire trop long avant d'accéder à la valeur, erreur sans message explicite, action principale introuvable, chargement sans feedback. À distinguer de la friction intentionnelle.

**Friction business** — Tout ce qui ralentit ou empêche l'utilisateur d'accomplir une action qui génère de la valeur pour le business. Contrairement à la friction UX qui impacte l'utilisateur, la friction business impacte directement le revenu ou la croissance. Ex : formulaire d'inscription trop long → moins d'inscriptions, écran de paiement confus → abandon de panier.

**Friction intentionnelle** — Résistance volontairement introduite pour protéger l'utilisateur d'une action irréversible ou critique. Ex : "Êtes-vous sûr de vouloir supprimer ?" avant une suppression définitive, double confirmation pour un virement bancaire. Bonne pratique quand elle est justifiée.

---

## G

**Glassmorphism** — Style visuel : fond semi-transparent avec flou (backdrop-filter: blur). Effet verre dépoli. Visuellement attrayant mais coûteux en performance — à utiliser avec parcimonie, jamais sur de grandes surfaces ou en superposition multiple.

**Grid** — Système de colonnes invisibles qui structure le layout. Garantit l'alignement et la cohérence visuelle.

**Gutters** — Espaces entre les colonnes d'une grille. Typiquement 16px mobile, 24px desktop.

---

## H

**Hierarchy (Visual Hierarchy)** — Organisation visuelle qui guide l'œil de l'élément le plus important au moins important. Créée par la taille, la couleur, le poids typographique et l'espacement.

**Hover state** — État visuel d'un élément au survol de la souris. Signal d'interactivité sur desktop. Absent sur mobile/tablette — le doigt touche directement.

---

## K

**KPI (Key Performance Indicator)** — Métrique principale qui mesure si un écran remplit son objectif business. Chaque écran a son KPI : login → taux de connexion réussie, onboarding → taux de complétion, paiement → taux de conversion, dashboard → temps passé et actions réalisées. Sans KPI défini, impossible de savoir si un écran est un succès ou un échec — même s'il est beau.

---

## L

**Label flottant** — Label d'un champ de formulaire qui se déplace au-dessus du champ quand l'utilisateur commence à taper. Évite la perte de contexte du placeholder.

**Labels explicites** — Texte descriptif associé à chaque champ de formulaire, visible en permanence. Contrairement au placeholder qui disparaît à la saisie, le label reste visible et est lu par les lecteurs d'écran. Jamais de placeholder seul comme label.

**Leading** — Interligne, espace vertical entre les lignes de texte. Trop serré = illisible, trop aéré = déstructuré.

**Letter-spacing (Tracking)** — Espacement horizontal entre les lettres. Augmenté sur les titres en majuscules pour la lisibilité.

---

## M

**Modal** — Fenêtre superposée au contenu principal avec fond assombri. Bloque l'interaction avec le reste jusqu'à fermeture.

---

## N

**Navigation clavier** — Capacité à naviguer dans l'interface uniquement avec Tab, Shift+Tab, Enter et les flèches directionnelles. Tout élément interactif cliquable à la souris doit être accessible au clavier : Tab pour naviguer, Enter pour activer, Escape pour fermer une modal. Obligatoire WCAG AA, utile aussi pour les power users qui préfèrent le clavier.

**Nesting** — Imbrication d'éléments HTML les uns dans les autres. Un nesting excessif (div dans div dans div dans div...) alourdit le DOM, ralentit le rendu et complique la maintenance. Règle : si un div n'a pas de rôle visuel ou sémantique, il n'a pas sa place.

**Neumorphism** — Style visuel : éléments qui semblent extrudés ou enfoncés dans le fond par des ombres douces. Tendance 2020, accessibilité souvent problématique.

---

## O

**Onboarding** — Parcours de première utilisation guidant le nouvel utilisateur vers la valeur du produit le plus vite possible.

---

## P

**Padding** — Espace intérieur entre le contenu d'un élément et sa bordure.

**Performance UI** — Ensemble des pratiques visant à réduire le coût de rendu et d'interaction d'une interface. Un design performant est fluide sur tous les appareils, y compris les mobiles bas de gamme.

**Persona** — Profil fictif représentatif d'un type d'utilisateur. Inclut : âge, métier, contexte d'usage, niveau tech, objectifs, frustrations.

**Placeholder** — Texte indicatif dans un champ vide. Disparaît à la saisie — ne jamais l'utiliser comme label.

**prefers-reduced-motion** — Préférence système activable par l'utilisateur (épilepsie, vertiges, sensibilité aux animations). Le CSS peut la détecter avec `@media (prefers-reduced-motion: reduce)` et désactiver les animations. Obligatoire sur les interfaces accessibles.

**Progressive disclosure** — Principe UX : ne montrer que l'information nécessaire au moment où elle est utile. Évite la surcharge cognitive.

---

## R

**Règle des 5 secondes** — Si en 5 secondes l'utilisateur ne comprend pas la valeur ou l'action principale d'un écran, il abandonne. Chaque écran doit passer ce test instinctivement.

**Rétention** — Capacité du produit à faire revenir l'utilisateur. Le design contribue via la clarté, la fluidité et le delight.

---

## S

**Safe area** — Zone de l'écran non masquée par les éléments système (encoche, barre de navigation iOS/Android). Le contenu interactif doit rester dans cette zone.

**Skeleton screen** — Placeholder de chargement en forme de contenu réel (rectangles gris). Réduit la perception du temps d'attente.

**Snackbar** — Notification temporaire en bas d'écran, courte, qui disparaît automatiquement. Pour les confirmations d'action non critiques.

**Spacing scale** — Échelle d'espacements cohérente basée sur un multiple (généralement 8px). Ex : 8, 16, 24, 32, 48, 64px.

**State** — État d'un composant interactif : default, hover, active, disabled, loading, error, success.

**Stepper** — Composant de progression par étapes numérotées. Indique où l'utilisateur en est dans un flow multi-étapes.

**Success state** — État visuel confirmant qu'une action a réussi. Toujours : couleur verte/positive + icône + message court.

---

## T

**Toast** — Notification temporaire légère qui apparaît brièvement (2-4s) puis disparaît. Moins prioritaire que la snackbar, souvent en haut de l'écran.

**Touch target** — Zone cliquable/tappable d'un élément interactif. Minimum 44×44px sur iOS, 48×48px sur Android (recommandation Material).

**Type scale** — Échelle de tailles de texte cohérente. Ex : 12 / 14 / 16 / 20 / 24 / 32 / 48px.

---

## U

**UX fonctionnelle** — L'interface remplit sa fonction principale. L'utilisateur peut accomplir son objectif sans friction bloquante. Priorité 1 dans la hiérarchie de qualité design.

---

## V

**Variant** — Déclinaison d'un composant. Ex : bouton primary / secondary / ghost / danger.

---

## W

**WCAG** — Web Content Accessibility Guidelines. Standard international d'accessibilité. Niveau AA = minimum recommandé pour tout produit pro.

**Whitespace (Negative space)** — Espace vide intentionnel entre les éléments. Améliore la lisibilité, donne de la respiration, hiérarchise le contenu.
