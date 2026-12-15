# AGENTS.md — Documenso Helm Chart

## Projet

Chart Helm pour [Documenso](https://github.com/documenso/documenso), une plateforme open-source de signature électronique de documents. Le chart est basé sur les conventions Bitnami (dépendance `common` chart) et cible un déploiement Kubernetes avec PostgreSQL (CloudNativePG), cert-manager pour les certificats TLS et de signature.

- **Image** : `docker.io/documenso/documenso` (tag actuel : `v2.23.1`)
- **Port applicatif** : `3000` (Next.js)
- **Version du chart** : `0.5.0` (voir `Chart.yaml`)
- **Mainteneur** : Benoît Pourre (@captnbp)

## Structure du dépôt

```
documenso-helm/
├── Chart.yaml                  # Métadonnées du chart, dépendance common (Bitnami)
├── Chart.lock                  # Lock de la dépendance common
├── values.yaml                 # Valeurs par défaut (40K, très documenté avec @param)
├── README.md                   # Documentation utilisateur du chart
├── templates/
│   ├── _helpers.tpl            # Helpers Helm (noms, secrets, URLs)
│   ├── statefulset.yaml        # Déploiement principal de l'app Documenso
│   ├── secret.yaml             # Secrets (NextAuth, SMTP, OIDC, signing)
│   ├── configmap.yaml          # ConfigMap (minimal, config via env vars)
│   ├── certificate.yaml        # Certificat TLS (cert-manager)
│   ├── signing-certificate.yaml # Certificat de signature documentaire (PKCS12)
│   └── ...                     # service, ingress, networkpolicy, etc.
├── charts/                     # Dépendance common (Bitnami) — ne pas éditer
├── .gitlab-ci.yml              # CI via GitLab CI lib externe (helm.yaml)
├── .forgejo/                   # Workflows Forgejo Actions
├── IMPLEMENTATION_PLAN.md      # Plan d'implémentation
├── IMPLEMENTATION_SUMMARY.md   # Résumé d'implémentation
└── renovate.json               # Config Renovate (mise à jour deps)
```

## Conventions et règles

### Style Helm / Bitnami
- Utiliser les helpers du chart `common` (`common.names.fullname`, `common.labels.standard`, etc.) — ne pas réinventer les helpers de nommage.
- Les labels et annotations suivent le pattern Bitnami via `common.labels.*`.
- Ne jamais éditer les fichiers sous `charts/` (dépendance externe).

### Gestion des versions
- Le tag image dans `values.yaml` (`image.tag`) et l'`appVersion` dans `Chart.yaml` doivent rester synchronisés avec la version Documenso cible.
- Les mises à jour de version sont principalement gérées par Renovate (`renovate.json`) et les commits recientes suivent le pattern `chore: Upgrade Documenso to X.Y.Z`.

### Secrets et sécurité
- Ne jamais commiter de secrets en clair. Tous les secrets sont auto-générés ou référencés via `existingSecret`.
- Le certificat de signature documentaire est au format **PKCS12 (.p12)**, protégé par mot de passe, généré via cert-manager.
- La télémétrie est désactivée par défaut (`DOCUMENSO_DISABLE_TELEMETRY=true`).

### Documentation des valeurs
- `values.yaml` utilise les commentaires structurés Bitnami : `## @param`, `## @skip`, `## ref:` pour générer la doc README.
- Toute nouvelle valeur doit être documentée avec ces annotations.

## Commandes utiles

```bash
# Valider les templates
helm template documenso . --debug

# Lint du chart
helm lint .

# Dry-run d'installation
helm install documenso . --dry-run --debug \
  --set ingress.hostname=documenso.example.com \
  --set postgresql.enabled=true \
  --set smtp.host=smtp.example.com \
  --set smtp.from=noreply@example.com

# Vérifier les ressources déployées
kubectl get all,certificates,secrets -l app.kubernetes.io/name=documenso

# Health check local
kubectl port-forward svc/documenso 3000:3000
curl http://localhost:3000/api/health
```

## Points d'attention

- **Port 3000** (pas 8080) : c'est une app Next.js.
- **Health endpoint** : `/api/health` (pas `/healthz` ou `/`).
- **Base de données** : PostgreSQL via CloudNativePG, la connexion est passée via `NEXT_PRIVATE_DIRECT_DATABASE_URL`.
- **Variables d'environnement sensibles** : préfixées `NEXT_PRIVATE_` pour les secrets côté serveur Next.js.
- **Certificat de signature** : monté en volume, référencé via `NEXT_PRIVATE_SIGNING_LOCAL_FILE_PATH` et `NEXT_PRIVATE_SIGNING_PASSPHRASE`.

## CI/CD

- GitLab CI : `.gitlab-ci.yml` inclut un template externe `doca/gitlab-ci-lib` (pipeline `helm.yaml`) — le lint et le packaging du chart sont gérés là-bas.
- Forgejo Actions : voir le dossier `.forgejo/` pour les workflows de build/publish d'image.
- Renovate : `renovate.json` pour les mises à jour automatiques des dépendances (image Documenso, chart common, etc.).
