# Revue de code CHIP-8 (`chip8-rs`)

## Résumé
Le projet est une bonne base fonctionnelle, mais plusieurs points peuvent provoquer des bugs d'exécution, des comportements non conformes à CHIP-8, ou des blocages de l'émulateur.

## Bugs critiques

1. **Validation d'index incorrecte dans `set_key_state`**
   - Code actuel: `if index > self.key.len()`.
   - Problème: `index == 16` passe le test, puis `self.key[16]` panic (hors limites).
   - Correctif: utiliser `if index >= self.key.len()`.

2. **Sous-dépassement possible du pointeur de pile (`sp`) sur `00EE`**
   - `sp` est un `usize` et décrémenté sans garde (`self.sp -= 1`).
   - Si un `RET` survient avec `sp == 0`, cela sous-dépasse.
   - Correctif: `checked_sub`, ou test d'underflow + gestion d'erreur.

3. **Attente active bloquante dans `Fx0A` (wait for key)**
   - Boucle `while !pressed` sans sortie événementielle.
   - Cela bloque la boucle principale (fenêtre, rendu, timers).
   - Correctif: implémenter un état "en attente de touche" non bloquant entre cycles.

## Erreurs de comportement (émulation)

4. **Gestion des relâchements clavier incorrecte**
   - Sur `KeyReleased`, le code met *toutes* les touches à `false`.
   - Comportement attendu: ne libérer que la touche concernée.

5. **Flags de borrow faux pour `8xy5` et `8xy7`**
   - Le flag `VF` devrait valoir 1 quand il n'y a **pas** d'emprunt (`>=`), pas uniquement `>`.
   - Cas d'égalité actuellement mal géré.

6. **Wrap écran incomplet dans `Dxyn`**
   - Le code force `pos_x`/`pos_y` à 0 si dépassement, au lieu d'un modulo.
   - Correctif: `% 64` et `% 32` pour un wrapping correct.

7. **`00E0` (clear screen) ne déclenche pas forcément un redraw**
   - `self.draw` n'est pas activé dans ce chemin.
   - Effet possible: écran visuellement non rafraîchi immédiatement.

8. **Timers (`dt`/`st`) décrémentés à la vitesse CPU, pas à 60 Hz**
   - CHIP-8 spécifie 60 Hz pour ces timers.
   - Correctif: séparer cadence CPU et cadence timers.

## Robustesse / qualité

9. **Bornage du `pc` fragile**
   - `if self.pc + 2 < 0xFFF { self.next_instruction() }` est une protection insuffisante.
   - Les lectures d'opcode devraient être sécurisées avant accès mémoire.

10. **`load_program` prend `&Vec<u8>` au lieu de `&[u8]`**
    - API moins idiomatique et moins flexible.
    - Correctif: `pub fn load_program(&mut self, program: &[u8])`.

11. **Trace opcode en production (`println!`) à chaque cycle**
    - Impact perf important et bruit console.
    - Correctif: behind feature flag / log level debug.

12. **Sémantique `Fx55`/`Fx65` potentiellement non portable**
    - Le code incrémente `I` après copie.
    - Certaines ROMs attendent l'autre variante (I inchangé).
    - Recommandation: rendre le comportement configurable (mode SCHIP/COSMAC).

## Plan d'amélioration recommandé

1. Corriger d'abord les points **1, 2, 3, 4, 5** (stabilité + conformité de base).
2. Ajouter des tests unitaires sur décodage opcodes sensibles (`8xy5`, `8xy7`, `Fx0A`, `Dxyn`).
3. Isoler le "core" émulateur de la couche SFML pour faciliter les tests.
4. Ajouter une boucle de timing explicite (CPU Hz configurable + timers 60 Hz).
5. Introduire des options de compatibilité CHIP-8 (shift quirks, load/store quirks, jump quirks).
