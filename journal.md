## TP 07

| Run     | Heure | Durée | Lien du run                                                                       |
|---------|-------|-------|-----------------------------------------------------------------------------------|
| prévu   | 11:15 | 40 s  | https://github.com/AdeLine49/demo-cicd-adeline-cailleau/actions/runs/49768777679  |
| 1er run | 10:53 | 25s   | https://github.com/AdeLine49/demo-cicd-adeline-cailleau/actions/runs/49768777679  |
| 2e run  | 10:57 | 24 s  | https://github.com/AdeLine49/demo-cicd-adeline-cailleau/actions/runs/49768777679  |
| 4e run  | 11:22 | 21s   | https://github.com/AdeLine49/demo-cicd-adeline-cailleau/actions/runs/49768777679  |                                                                              |
| 5e run  | 11:53 | 21s   | https://github.com/AdeLine49/demo-cicd-adeline-cailleau/actions/runs/49768777679  |
| 6e run  | 11:56 | 20s   | https://github.com/AdeLine49/demo-cicd-adeline-cailleau/actions/runs/49768777679  |                                                                                |

- **1er run :** `
- **2e run :** `Cache restored from key: setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f'
- **Cause :** Le second run est plus rapide car les dépendances Maven ont été restaurées depuis le cache créé lors du premier run au lieu d'être téléchargées.

### Étape 3 — Matrice
- **Prédiction :** Seule la branche `build (25)` compilera, la branche `build (21)` va échouer car un compilateur Java 21 ne peut pas cibler la version 25.

- **Erreur exacte :** `fatal error compiling: error: release version 25 not supported `
- **Cause :** Le JDK 21 ne connaît pas le bytecode de Java 25, et `fail-fast: false` a permis à `build (25)` de terminer malgré cet échec.

4e run : modif a été effectué, j'ai mis 21 à la place de 25, retour à la normale.


Test artifact absent
- **Prédiction (Étape 4) :** Le job sera vert (avec un avertissement) et le run ne contiendra aucun artifact.

- **Ligne affichée :** `Warning: No files were found with the provided path: dossier-inexistant/. No artifacts will be uploaded.`
- **Cause :** Par défaut, `upload-artifact` émet un simple avertissement sans faire échouer le job lorsqu'aucun fichier n'est trouvé.

 TP 8 - Tests, TDD & quality gate
 