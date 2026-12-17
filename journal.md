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

### TP 08 — Étape 3 (JaCoCo)
- **Prédiction :** Le build risque de ne pas passer (ou d'avoir un manque de couverture) car la méthode `nextPatch()` n'est appelée par aucun test.

- **Verdict JaCoCo :** `[WARNING] Rule violated for class org.sebsy.cicd.Version: instructions covered ratio is 0.75, but expected minimum is 0.80`
- **Écart :** La prédiction était juste : le build a bien échoué à 75 % car la méthode `nextPatch()` n'était pas testée.

- **Rapport JaCoCo après ajout du test `nextPatch()` :**
    - `Version` : 84 % d'instructions couvertes (66 % des branches).
    - `nextPatch()`, `nextMinor()`, `nextMajor()`, `toString()` : 100 %.
    - Seuil de 80 % dépassé : le build passe au vert (`BUILD SUCCESS`).

### TP 08 — Étape 4 (SpotBugs)
- **Run en échec (build 21) :** https://github.com/AdeLine49/demo-cicd-adeline-cailleau/actions/runs/50068216901/job/154356483665?pr=1#annotation:4:1193
- **Erreur SpotBugs :** `[ERROR] Low: Comparison of String objects using == or != in org.sebsy.cicd.Version.toString() [org.sebsy.cicd.Version] At Version.java:[line 65] ES_COMPARING_STRINGS_WITH_EQ`
- **Explication :** SpotBugs reproche de comparer deux `String` avec `==`, ce qui teste si ce sont les mêmes objets en mémoire au lieu de comparer leur texte ; il faut utiliser `.equals()`.


