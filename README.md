# DaSilva129 Style

Thème bleu néon pour Jellyfin : une interface sombre, moderne et animée, inspirée des grandes plateformes de streaming. Dégradés bleu, cyan et indigo, cartes qui s'illuminent au survol, fond aurore animé et typographie Inter / Space Grotesk.

Créé par **DaSilva129**.

## Aperçu

- Fond sombre avec une aurore bleutée animée
- En-tête en verre dépoli avec un liseré lumineux
- Cartes de médias qui se soulèvent et s'illuminent au survol
- Titres et boutons en dégradé bleu, cyan et indigo
- Lecteur vidéo et barre de progression aux couleurs du thème
- Menu latéral avec sélection lumineuse

## Installation (environ 2 minutes)

Ce thème fonctionne uniquement depuis un **navigateur web** sur ordinateur (Chrome, Firefox, Edge ou Safari). Il ne s'applique pas dans l'application mobile ni sur la TV.

### Étape 1 : ouvrir le tableau de bord de Jellyfin

1. Connectez-vous à votre serveur Jellyfin avec un **compte administrateur**.
2. Cliquez sur l'icône du menu (les trois traits en haut à gauche).
3. Cliquez sur **Tableau de bord**.

### Étape 2 : trouver le champ CSS personnalisé

- **Jellyfin 10.9 et plus récent** : allez dans **Affichage**, puis cherchez la section **Personnalisation** ou **Custom CSS**.
- **Versions plus anciennes** : allez dans **Général**, puis cherchez le champ **Custom CSS**.

Vous ne trouvez pas ? Utilisez la barre de recherche du tableau de bord et tapez « CSS ».

### Étape 3 : coller le thème

Dans le champ **Custom CSS**, copiez-collez cette ligne, en la plaçant tout au début :

```css
@import url('https://cdn.jsdelivr.net/gh/DaSilva129/DaSilva129-JellyfinStyle@main/theme.css');
```

### Étape 4 : enregistrer et recharger

1. Cliquez sur **Enregistrer** en bas de la page.
2. Rechargez la page avec **Ctrl + F5** (ou **Cmd + Maj + R** sur Mac).

Le thème s'applique immédiatement. Si rien ne change, rechargez une fois de plus.

## Désactiver le thème

Supprimez la ligne `@import` du champ **Custom CSS**, cliquez sur **Enregistrer** et rechargez la page.

## Dépannage

| Problème | Solution |
|---|---|
| Rien ne change après l'installation | Vérifiez que le lien ouvre bien du texte dans le navigateur, puis faites Ctrl + F5. |
| Le thème ne s'applique pas sur le téléphone | C'est normal : utilisez un navigateur sur ordinateur. |
| Les modifications récentes n'apparaissent pas | Le cache de jsDelivr peut prendre quelques minutes. Attendez, puis rechargez avec Ctrl + F5 ou en navigation privée. |
| Certains éléments gardent l'ancien style | Videz le cache du navigateur, puis rechargez la page. |
| Un élément paraît mal affiché | La version de Jellyfin a peut-être changé. Ouvrez un ticket dans l'onglet