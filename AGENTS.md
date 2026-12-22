# linux-control-apk

Dépôt de distribution de l'application Android Linux Control : un README et des tags de version,
ni code ni APK. Les APK sont des fichiers joints aux releases GitHub (`elkir0/linux-control-apk`, public).

- Le code (Kotlin/Compose), les scripts Termux, les tests et le changelog sont dans le dépôt privé
  `samsungfold`, dossier `../samsungfold/linux-control/src`. Toute modification de l'application se fait là-bas.
- Avant de publier un APK, comparer son SHA-256 à `../samsungfold/linux-control/src/release/SHA256SUMS.txt`.
- Ne jamais mettre ici ni dans une release la clé de signature (`debug.keystore`, gardée dans `samsungfold`) :
  avec elle, n'importe qui peut signer une mise à jour acceptée par l'application installée.
- Les tags `v1.0.0` à `v1.0.2` pointent tous sur le commit initial : ils servent d'ancre aux releases, pas
  d'historique du code.
