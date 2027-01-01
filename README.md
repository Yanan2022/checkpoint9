# Monitoring Kubernetes avec Prometheus et Grafana

Système de monitoring d'un cluster Kubernetes : collecte des métriques avec
Prometheus, visualisation avec Grafana, puis alertes avec Alertmanager.
Le projet est mis au point sur un cluster local (kind), puis sera redéployé sur AWS EKS.

## Avancement

| Étape | Contenu | État |
|---|---|---|
| 1 | Prometheus, Node Exporter, Kube-State-Metrics, scrape job | Fait (local) |
| 2 | Grafana et 3 dashboards | Fait (local) |
| 3 | Requêtes PromQL et comparaison avec SQL | À faire |
| 4 | Alertes, Alertmanager (webhook), simulation de charge | À faire |
| 5 | Déploiement sur EKS | À faire |

## Architecture

```text
Node Exporter (noeuds) ───────────┐
Kube-State-Metrics (objets K8s) ──┤
kubelet / cAdvisor (conteneurs) ──┼──> Prometheus ──> Grafana (dashboards)
demo-app (/metrics) ──────────────┘        │
        ^                                  └──> Alertmanager ──> webhook (étape 4)
        │
  load-generator (trafic artificiel)
```

Prometheus fonctionne en mode *pull* : il interroge lui-même chaque cible à
intervalle régulier (30 s par défaut, 15 s pour `demo-app`).

## Fichiers

```text
01-prometheus/
  kind-cluster.yaml      Cluster local : 1 control-plane et 2 workers
  values.yaml            Configuration du chart Helm kube-prometheus-stack
  demo-app.yaml          App de démo, ServiceMonitor et générateur de trafic
02-grafana/
  cluster-health.json    Dashboard 1 : santé du cluster
  application.json       Dashboard 2 : performance de l'application
  network-storage.json   Dashboard 3 : réseau et stockage
  kustomization.yaml     Transforme les dashboards en ConfigMaps
```

## Installation (local)

Prérequis : Docker Desktop démarré, `kubectl`, `helm` et `kind`
(`brew install helm kind`).

```bash
# 1. Cluster
kind create cluster --config 01-prometheus/kind-cluster.yaml
kubectl wait --for=condition=Ready nodes --all --timeout=180s

# 2. Prometheus, Grafana et Alertmanager
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --version 97.3.1 \
  --namespace monitoring --create-namespace \
  -f 01-prometheus/values.yaml

# 3. Application de démo (après Helm, qui fournit le type ServiceMonitor)
kubectl apply -f 01-prometheus/demo-app.yaml

# 4. Dashboards
kubectl apply -k 02-grafana

# Vérification : tous les pods doivent être Running
kubectl get pods -A
```

## Accès aux interfaces

Chaque commande `port-forward` occupe un terminal, à laisser ouvert.

| Interface | Commande | Adresse |
|---|---|---|
| Prometheus | `kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090` | http://localhost:9090 |
| Grafana | `kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80` | http://localhost:3000 |
| Alertmanager | `kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-alertmanager 9093` | http://localhost:9093 |

Utilisateur Grafana : `admin`. Le mot de passe est stocké dans un Secret :

```bash
kubectl get secret -n monitoring monitoring-grafana \
  -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

## Dashboards

Ils portent le tag `checkpoint9` dans Grafana.

| Dashboard | Contenu | Filtres |
|---|---|---|
| 1 - Santé du cluster | Nœuds, pods, redémarrages, CPU, mémoire, consommation par pod | Nœud, Namespace |
| 2 - Performance de l'application | Requêtes/s, taux d'erreur 5xx, latence p50/p95/p99 | Pod |
| 3 - Réseau et stockage | Trafic par nœud et namespace, espace et débit disque | Nœud, Namespace |

Le tableau « Consommation par pod » utilise deux transformations : *Merge*
(fusion de deux requêtes) et *Organize fields* (colonnes renommées ou masquées).

## Exemples de requêtes

```promql
# État des cibles (1 = joignable, 0 = en panne)
up

# CPU utilisé par nœud (de 0 à 1)
1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))

# Taux d'erreur 5xx de l'application
sum(rate(http_requests_total{job="demo-app",code=~"5.."}[5m]))
  / sum(rate(http_requests_total{job="demo-app"}[5m]))

# Latence p95
histogram_quantile(0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket{job="demo-app"}[5m])))
```

## Limites connues

- **Nœuds kind :** ils partagent la même machine virtuelle Docker, donc leurs
  valeurs de CPU, mémoire et disque sont presque identiques.
- **Latence :** l'app répond en moins de 5 ms, le plus petit intervalle de
  l'histogramme. Les percentiles affichés sont donc des estimations.
- **Erreurs 500 :** environ 2 % des requêtes échouent volontairement, pour
  alimenter le panneau de taux d'erreur.
- **Pas de stockage persistant :** l'historique de Prometheus est perdu si son
  pod est recréé.

## Nettoyage

```bash
# Supprime le cluster local et tout ce qu'il contient
kind delete cluster --name monitoring
```
