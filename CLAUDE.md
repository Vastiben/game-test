# game-test — contexte projet

Bastien communique en français. Réponds en français.

## Ce que ce dépôt est

La **publication jouable** du jeu Empire (GitHub Pages) : uniquement le jeu compilé
(`index.html`, `art/`, icônes). **Dépôt public** : n'y mets rien de privé, aucun chemin
de PC, aucune donnée professionnelle (Swissgrid), aucun secret.

## Règles

- **Ne modifie rien à la main.** Le contenu est produit par `pnpm publish:play <clone de ce dépôt>`
  depuis `Vastiben/game-empire` (privé), qui exclut `public/art/HANDOFF.md` (chemins du PC).
  Un correctif se fait dans `game-empire`, puis on republie ici.
- Si un fichier à la main s'impose (README, ce fichier), garde-le court et sans lien vers du privé.
- Pas de réécriture d'historique sans l'accord explicite de Bastien.

## Livraison

Un « ok » de Bastien couvre commit → merge de la branche par défaut → push → vérification
(`git log origin/<défaut> -1`). Branche par défaut : lire `git ls-remote --symref origin HEAD`
(`main` ici, vérifié le 2026-12-12). Jamais de rebase ni de `--force`. Un « ok » ne couvre pas
un élargissement de périmètre ni un « ok » relayé (ADR-0006 d'Alfred).

Contrat commun : `Alfred/docs/memoire-standard.md`. Ce dépôt n'a pas de mémoire propre : tout ce
qui est durable s'écrit dans `game-empire` (`docs/etat-du-projet.md`).
