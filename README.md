# TPs React — Université de Lille

Recueil des 8 TPs de React (Licence Informatique, Université de Lille).
Cette page sert de point d'entrée : chaque TP est hébergé dans son propre dépôt public.

## Comment ça marche

Les dépôts sont **publics** : tu peux les consulter directement, mais pour travailler
dessus (modifier le code, garder ta progression, rendre ton travail) il faut les **forker**.

### 1. Forker le TP

Sur la page du TP qui t'intéresse, clique sur le bouton **Fork** (en haut à droite).
GitHub crée une copie du dépôt sur ton propre compte. C'est cette copie que tu modifies —
le dépôt d'origine reste intact.

> Pas besoin de demander un accès : le fork est instantané et ne nécessite aucune
> autorisation de ma part.

### 2. Cloner ton fork en local

```bash
git clone git@github.com:<ton-pseudo>/react-tp1.git
cd react-tp1
```

### 3. Installer et lancer

À partir du TP2, les projets utilisent [Vite](https://vite.dev/) :

```bash
npm install
npm run dev
```

Le sujet complet de chaque TP est dans les fichiers Markdown à la racine du dépôt
(`A-preparatifs.md`, `B-...`, etc.), à lire dans l'ordre alphabétique.

## Les 8 TPs

| TP | Thèmes | Dépôt |
|----|--------|-------|
| **TP1** | TypeScript, `renderElement`, modules, Vite | [react-tp1](https://github.com/Gaspard4i/react-tp1) |
| **TP2** | Premier composant, VideoDetail, VideoList, debug VS Code | [react-tp2](https://github.com/Gaspard4i/react-tp2) |
| **TP3** | `useState`, `useEffect` | [react-tp3](https://github.com/Gaspard4i/react-tp3) |
| **TP4** | Imbrication, refs, navigation | [react-tp4](https://github.com/Gaspard4i/react-tp4) |
| **TP5** | AJAX, VideoForm, perfectionnement | [react-tp5](https://github.com/Gaspard4i/react-tp5) |
| **TP6** | Navigation, VideoDetail, VideoForm | [react-tp6](https://github.com/Gaspard4i/react-tp6) |
| **TP7** | Les bases, optimisations | [react-tp7](https://github.com/Gaspard4i/react-tp7) |
| **TP8** | GameList, finalisation | [react-tp8](https://github.com/Gaspard4i/react-tp8) |

> Lien direct vers tous les dépôts :
> [github.com/Gaspard4i?tab=repositories&q=react-tp](https://github.com/Gaspard4i?tab=repositories&q=react-tp)

## À propos des contributions

Ces dépôts servent à **partager** les TPs. Le moyen prévu pour les utiliser est le **fork** :
chacun travaille sur sa propre copie. Les Pull Requests vers les dépôts d'origine ne sont
pas fusionnées.
