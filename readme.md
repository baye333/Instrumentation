# Flask Observability avec Docker, Kubernetes, OpenTelemetry et Jaeger

![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes&logoColor=white)
![Minikube](https://img.shields.io/badge/Minikube-Local%20Cluster-3970E4?logo=kubernetes&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Tracing-000000?logo=opentelemetry&logoColor=white)
![Jaeger](https://img.shields.io/badge/Jaeger-Distributed%20Tracing-60D0E4?logo=jaeger&logoColor=black)

## 1. Présentation du projet

Ce projet consiste à construire et déployer une application web Flask dans un cluster Kubernetes local avec Minikube, puis à mettre en place un système d'observabilité permettant de suivre les requêtes HTTP grâce à OpenTelemetry et Jaeger.

L'objectif est de comprendre comment une application conteneurisée peut produire des traces distribuées, les exporter vers un collecteur et les visualiser dans une interface graphique.

Le projet utilise également Prometheus Client pour exposer des métriques applicatives.

### Objectifs pédagogiques

À la fin du projet, nous devons être capables de :

- Développer une application web avec Flask.
- Exposer des métriques avec Prometheus Client.
- Instrumenter une application Python avec OpenTelemetry.
- Comprendre le fonctionnement du protocole OTLP.
- Construire une image Docker.
- Charger une image Docker dans Minikube.
- Déployer une application avec Kubernetes.
- Exposer une application à travers un Service Kubernetes.
- Déployer Jaeger pour collecter et visualiser les traces.
- Générer des requêtes HTTP et analyser leurs traces.

---

## 2. Architecture globale

L'architecture repose sur deux composants principaux :

- **Flask** : l'application qui reçoit les requêtes HTTP et génère les traces.
- **Jaeger** : le système de collecte, de stockage et de visualisation des traces.

OpenTelemetry assure l'instrumentation et l'export des traces entre les deux composants.

### Schéma de fonctionnement

```text
                 UTILISATEUR
                      |
                      |
                 Requête HTTP
                      |
                      v
             +------------------+
             |  Flask Service   |
             |   Kubernetes     |
             +------------------+
                      |
                      v
             +------------------+
             |   Flask Pod      |
             |                  |
             |   app.py         |
             |                  |
             | OpenTelemetry    |
             | Instrumentation  |
             +------------------+
                      |
                      |
                OTLP / HTTP
                  Port 4318
                      |
                      v
             +------------------+
             | Jaeger Collector |
             |   Kubernetes     |
             +------------------+
                      |
                      v
             +------------------+
             |  Jaeger Storage  |
             |  In-memory       |
             +------------------+
                      |
                      v
             +------------------+
             |  Jaeger Query    |
             |   Port 16686     |
             +------------------+
                      |
                      v
              Interface Web
              http://localhost
```

**Remarque :** dans notre configuration, Jaeger utilise le mode All-in-One. Le collector, le stockage en mémoire et l'interface de consultation sont réunis dans un seul conteneur.

---

## 3. Technologies utilisées

| Technologie | Rôle dans le projet |
|---|---|
| Python 3.10 | Langage de programmation |
| Flask | Framework web |
| Docker | Conteneurisation de l'application |
| Kubernetes | Orchestration des conteneurs |
| Minikube | Cluster Kubernetes local |
| OpenTelemetry | Instrumentation et export des traces |
| OTLP | Protocole de transmission des données de télémétrie |
| Jaeger | Collecte et visualisation des traces |
| Prometheus Client | Exposition des métriques applicatives |
| WSL Ubuntu | Environnement de travail Linux |

---

## 4. Structure du projet

Voici l'organisation recommandée du projet :

```text
Opentelemetry-k8s/
│
├── app.py
│
├── requirements.txt
│
├── Dockerfile
│
├── .dockerignore
│
├── k8s/
│   │
│   ├── jaeger-all-in-one.yaml
│   │
│   └── flask-deployment.yaml
│
└── README.md
```

### Explication des fichiers

| Fichier | Description |
|---|---|
| `app.py` | Code source de l'application Flask |
| `requirements.txt` | Dépendances Python |
| `Dockerfile` | Instructions de construction de l'image Docker |
| `.dockerignore` | Fichiers exclus de la construction Docker |
| `jaeger-all-in-one.yaml` | Déploiement et Services Kubernetes de Jaeger |
| `flask-deployment.yaml` | Déploiement et Service Kubernetes de Flask |
| `README.md` | Documentation du projet |

---

# PARTIE I — Préparation de l'application Flask

## 5. Création de l'application Flask

Le fichier `app.py` contient notre application web.

Il possède trois routes principales :

- `/` : page d'accueil et génération de traces.
- `/metrics` : exposition des métriques applicatives.
- `/crash` : route de test qui arrête volontairement le processus Flask.

### Code de l'application

```python
from flask import Flask
from prometheus_client import Counter, Gauge, Histogram, generate_latest
import time
import random
import os

# OpenTelemetry
from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.instrumentation.flask import FlaskInstrumentor
from opentelemetry.instrumentation.requests import RequestsInstrumentor

# Configuration OpenTelemetry
SERVICE_NAME = os.getenv("OTEL_SERVICE_NAME", "super-app")

OTLP_TRACES_ENDPOINT = os.getenv(
    "OTEL_EXPORTER_OTLP_TRACES_ENDPOINT",
    "http://jaeger-collector.observability.svc.cluster.local:4318/v1/traces"
)

resource = Resource.create({
    "service.name": SERVICE_NAME
})

provider = TracerProvider(resource=resource)

trace.set_tracer_provider(provider)

otlp_exporter = OTLPSpanExporter(
    endpoint=OTLP_TRACES_ENDPOINT,
    timeout=5
)

provider.add_span_processor(
    BatchSpanProcessor(otlp_exporter)
)

# Initialisation Flask
app = Flask(__name__)

# Instrumentation automatique
FlaskInstrumentor().instrument_app(app)
RequestsInstrumentor().instrument()

# Métriques Prometheus
VISITES = Counter(
    'visites_total',
    'Nombre total de visites'
)

UTILISATEURS = Gauge(
    'utilisateurs_actifs',
    'Nombre d’utilisateurs actifs'
)

TEMPS = Histogram(
    'temps_requete',
    'Temps des requêtes'
)

@app.route("/")
def accueil():

    VISITES.inc()

    UTILISATEURS.set(random.randint(10, 100))

    with TEMPS.time():
        time.sleep(random.uniform(0.1, 0.5))

    tracer = trace.get_tracer(__name__)

    with tracer.start_as_current_span("business.compute"):
        time.sleep(random.uniform(0.05, 0.15))

    return "Bienvenue dans ma super app !"


@app.route("/metrics")
def metrics():

    return generate_latest(), 200, {
        'Content-Type': 'text/plain'
    }


@app.route("/crash")
def crash():

    os._exit(1)


if __name__ == "__main__":

    app.run(
        host="0.0.0.0",
        port=5000
    )
```

### Explication des notions importantes

#### 5.1. Qu'est-ce qu'une trace ?

Une trace représente le parcours d'une requête à travers une application.

Elle permet de comprendre quelles opérations ont été réalisées pendant le traitement d'une requête.

Par exemple, lorsqu'un utilisateur visite la page d'accueil :

```text
Requête HTTP GET /
       |
       v
Flask Request
       |
       v
business.compute
       |
       v
Réponse HTTP 200
```

Une trace peut contenir plusieurs opérations appelées **spans**.

#### 5.2. Qu'est-ce qu'un span ?

Un span représente une opération individuelle réalisée pendant le traitement d'une requête.

Chaque span possède notamment :

- Un nom.
- Un identifiant unique.
- Un identifiant de trace.
- Une heure de début.
- Une durée.
- Un statut.
- Des attributs.

Dans notre application, nous créons manuellement un span :

```python
tracer = trace.get_tracer(__name__)

with tracer.start_as_current_span("business.compute"):
    time.sleep(random.uniform(0.05, 0.15))
```

Le nom de ce span est `business.compute`.

OpenTelemetry crée également automatiquement des spans pour les requêtes Flask grâce à `FlaskInstrumentor`.

#### 5.3. Qu'est-ce que l'instrumentation ?

L'instrumentation consiste à ajouter des mécanismes permettant de collecter des informations sur le fonctionnement d'une application.

Il existe deux approches :

**Instrumentation automatique :**

```python
FlaskInstrumentor().instrument_app(app)
RequestsInstrumentor().instrument()
```

Elle permet de générer des traces pour certaines opérations sans écrire manuellement un span pour chaque requête.

**Instrumentation manuelle :**

```python
with tracer.start_as_current_span("business.compute"):
    # Opération à surveiller
    pass
```

Elle permet de surveiller précisément une opération métier.

#### 5.4. Qu'est-ce que OTLP ?

OTLP signifie **OpenTelemetry Protocol**.

C'est le protocole utilisé pour transmettre les données de télémétrie, notamment :

- Les traces.
- Les métriques.
- Les logs.

Dans notre projet, nous utilisons OTLP sur HTTP.

L'adresse de notre collector est :

```text
http://jaeger-collector.observability.svc.cluster.local:4318/v1/traces
```

Le port `4318` correspond au récepteur OTLP HTTP.

---

## 6. Installation des dépendances Python

Créer le fichier `requirements.txt` :

```text
Flask==3.1.0
prometheus-client==0.21.1
requests==2.32.3
opentelemetry-api==1.29.0
opentelemetry-sdk==1.29.0
opentelemetry-exporter-otlp-proto-http==1.29.0
opentelemetry-instrumentation-flask==0.50b0
opentelemetry-instrumentation-requests==0.50b0
```

Installer les dépendances :

```bash
pip install -r requirements.txt
```

Tester l'application :

```bash
python app.py
```

Ouvrir :

```text
http://127.0.0.1:5000
```

Vérifier les métriques :

```text
http://127.0.0.1:5000/metrics
```

À ce stade, l'application doit fonctionner localement.

---

# PARTIE II — Conteneurisation avec Docker

## 7. Comprendre Docker

Docker permet de construire une image contenant une application et son environnement d'exécution.

Une image Docker est un modèle utilisé pour créer des conteneurs.

Dans notre projet :

- Le code Flask est placé dans une image.
- Les dépendances Python sont installées dans cette image.
- Kubernetes utilise ensuite cette image pour lancer un Pod.

### 7.1. Création du Dockerfile

Créer un fichier `Dockerfile` :

```dockerfile
FROM python:3.10-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

COPY requirements.txt /tmp/requirements.txt

RUN pip install --no-cache-dir -r /tmp/requirements.txt

RUN adduser --disabled-password --gecos "" appuser

USER appuser

COPY --chown=appuser:appuser . .

ENV OTEL_SERVICE_NAME=flask-demo \
    OTEL_TRACES_EXPORTER=otlp \
    OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf \
    OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://jaeger-collector.observability.svc.cluster.local:4318/v1/traces \
    OTEL_TRACES_SAMPLER=always_on

EXPOSE 5000

CMD ["python", "app.py"]
```

### 7.2. Explication des instructions Docker

| Instruction | Explication |
|---|---|
| `FROM` | Définit l'image de base |
| `WORKDIR` | Définit le répertoire de travail |
| `ENV` | Définit des variables d'environnement |
| `COPY` | Copie des fichiers dans l'image |
| `RUN` | Exécute une commande pendant la construction |
| `USER` | Définit l'utilisateur d'exécution |
| `EXPOSE` | Documente le port utilisé par l'application |
| `CMD` | Définit la commande de démarrage par défaut |

**Pourquoi utiliser un utilisateur non privilégié ?**

Par défaut, certains conteneurs exécutent leurs processus avec les privilèges de l'utilisateur `root`.

Nous créons donc `appuser` pour limiter les privilèges du processus Flask.

### 7.3. Création du `.dockerignore`

Créer `.dockerignore` :

```text
__pycache__/
*.pyc
*.pyo
.git/
.gitignore
.venv/
venv/
.env
```

Ce fichier évite d'envoyer inutilement certains fichiers dans le contexte de construction Docker.

### 7.4. Construire l'image Docker

Depuis la racine du projet :

```bash
docker build -t flask-otel-app:1.0 .
```

Vérifier :

```bash
docker images | grep flask-otel-app
```

Notre image s'appelle :

```text
flask-otel-app:1.0
```

### 7.5. Charger l'image dans Minikube

Minikube possède son propre environnement d'exécution de conteneurs.

Une image disponible dans Docker n'est pas automatiquement disponible dans le cluster Minikube.

Nous devons donc charger notre image :

```bash
minikube image load flask-otel-app:1.0
```

Vérifier :

```bash
minikube image ls | grep flask-otel-app
```

**Notion importante : imagePullPolicy**

Dans notre manifeste Kubernetes, nous utilisons :

```yaml
imagePullPolicy: IfNotPresent
```

Cela signifie que Kubernetes utilise l'image locale si elle est déjà présente.

C'est adapté à notre environnement Minikube puisque nous avons chargé l'image manuellement.

---

# PARTIE III — Déploiement de Jaeger dans Kubernetes

## 8. Comprendre Kubernetes

Kubernetes est un système d'orchestration de conteneurs.

Il permet notamment de :

- Déployer des applications.
- Gérer les conteneurs.
- Redémarrer les applications en cas de problème.
- Exposer des services.
- Gérer la communication entre les composants.

Dans ce projet, nous utilisons Minikube pour disposer d'un cluster Kubernetes local.

Vérifier son état :

```bash
minikube status
```

Vérifier le cluster :

```bash
kubectl get nodes
```

## 9. Déployer Jaeger All-in-One

### 9.1. Qu'est-ce que Jaeger ?

Jaeger est une plateforme de distributed tracing.

Il permet de collecter, stocker et visualiser les traces produites par les applications instrumentées.

Dans notre projet, Jaeger reçoit les traces envoyées par Flask via OTLP.

### 9.2. Qu'est-ce que Jaeger All-in-One ?

Le mode All-in-One regroupe plusieurs composants dans un seul conteneur :

- Le collector : reçoit les traces.
- Le stockage : conserve temporairement les traces en mémoire.
- Le query service : permet de rechercher les traces.
- L'interface Web : affiche les résultats.

C'est une solution pratique pour apprendre et réaliser des tests locaux.

Pour une architecture de production, il faudra étudier une architecture distribuée et un stockage persistant.

### 9.3. Création du namespace

Dans Kubernetes, un Namespace permet de séparer logiquement les ressources d'un cluster.

Nous créons le namespace :

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: observability
```

Le namespace `observability` regroupe les composants liés à l'observabilité.

### 9.4. Déploiement Jaeger

Le fichier `k8s/jaeger-all-in-one.yaml` contient le Namespace, le Deployment et les Services de Jaeger.

Le Deployment utilise :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jaeger
  namespace: observability
  labels:
    app: jaeger

spec:
  replicas: 1

  selector:
    matchLabels:
      app: jaeger

  template:
    metadata:
      labels:
        app: jaeger

    spec:
      containers:
        - name: all-in-one
          image: jaegertracing/all-in-one:1.57
          imagePullPolicy: IfNotPresent

          args:
            - "--memory.max-traces=50000"

          ports:
            - containerPort: 16686
            - containerPort: 4317
            - containerPort: 4318
            - containerPort: 14268
            - containerPort: 14250
            - containerPort: 9411

          readinessProbe:
            httpGet:
              path: /
              port: 16686
            initialDelaySeconds: 5
            periodSeconds: 10

          livenessProbe:
            httpGet:
              path: /
              port: 16686
            initialDelaySeconds: 10
            periodSeconds: 20
```

**Pourquoi ne pas définir `command` ?**

L'image Jaeger possède déjà son propre point d'entrée :

```text
/go/bin/all-in-one-linux
```

Dans Kubernetes :

- `command` remplace l'ENTRYPOINT de l'image.
- `args` remplace ou fournit les arguments transmis à l'ENTRYPOINT.

Nous conservons donc l'ENTRYPOINT fourni par l'image et ajoutons uniquement l'argument `--memory.max-traces=50000`.

### 9.5. Création du Service Collector

Un Service Kubernetes permet aux applications de communiquer avec un Pod à travers un nom DNS stable.

Notre application Flask doit envoyer ses traces au collector.

Voici le Service :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: jaeger-collector
  namespace: observability

spec:
  selector:
    app: jaeger

  ports:
    - name: otlp-grpc
      port: 4317
      targetPort: 4317

    - name: otlp-http
      port: 4318
      targetPort: 4318

    - name: jaeger-grpc
      port: 14250
      targetPort: 14250

    - name: jaeger-http
      port: 14268
      targetPort: 14268

    - name: zipkin
      port: 9411
      targetPort: 9411

  type: ClusterIP
```

**Pourquoi ClusterIP ?**

ClusterIP expose le Service uniquement à l'intérieur du cluster Kubernetes.

Flask et Jaeger étant dans le même cluster, il n'est pas nécessaire d'exposer le collector directement sur Internet.

### 9.6. Création du Service Query

Le Service Query permet d'accéder à l'interface Jaeger :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: jaeger-query
  namespace: observability

spec:
  selector:
    app: jaeger

  ports:
    - name: http
      port: 16686
      targetPort: 16686

  type: ClusterIP
```

### 9.7. Appliquer le manifeste

```bash
kubectl apply -f k8s/jaeger-all-in-one.yaml
```

Vérifier le Pod :

```bash
kubectl get pods -n observability
```

Vérifier les Services :

```bash
kubectl get svc -n observability
```

Vérifier les endpoints :

```bash
kubectl get endpoints -n observability
```

Le Pod Jaeger doit être :

```text
1/1 Running
```

---

# PARTIE IV — Déploiement de Flask dans Kubernetes

## 10. Comprendre un Pod Kubernetes

Un Pod est la plus petite unité déployable dans Kubernetes.

Il contient un ou plusieurs conteneurs qui partagent notamment le même réseau et certains espaces de stockage.

Dans notre projet, le Pod Flask contient le conteneur de notre application.

## 11. Comprendre un Deployment

Un Deployment permet de déclarer l'état souhaité d'une application.

Par exemple :

```yaml
replicas: 1
```

Cela indique à Kubernetes qu'il doit maintenir une réplique de notre application.

Si le Pod est supprimé ou rencontre certains problèmes, le Deployment veille à ce qu'un nouveau Pod soit créé pour maintenir l'état souhaité.

## 12. Création de `flask-deployment.yaml`

Ce fichier contient deux ressources Kubernetes :

1. Un Deployment pour Flask.
2. Un Service pour exposer Flask.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
  namespace: default
  labels:
    app: flask-app

spec:
  replicas: 1

  selector:
    matchLabels:
      app: flask-app

  template:
    metadata:
      labels:
        app: flask-app

    spec:
      containers:
        - name: flask-app
          image: flask-otel-app:1.0
          imagePullPolicy: IfNotPresent

          ports:
            - name: http
              containerPort: 5000

          env:
            - name: OTEL_SERVICE_NAME
              value: "flask-demo"

            - name: OTEL_EXPORTER_OTLP_TRACES_ENDPOINT
              value: "http://jaeger-collector.observability.svc.cluster.local:4318/v1/traces"

          readinessProbe:
            httpGet:
              path: /
              port: 5000
            initialDelaySeconds: 5
            periodSeconds: 10

          livenessProbe:
            httpGet:
              path: /
              port: 5000
            initialDelaySeconds: 10
            periodSeconds: 20

---
apiVersion: v1
kind: Service
metadata:
  name: flask-service
  namespace: default

spec:
  selector:
    app: flask-app

  ports:
    - name: http
      port: 5000
      targetPort: 5000

  type: NodePort
```

### 12.1. Comprendre les variables OpenTelemetry

```yaml
- name: OTEL_SERVICE_NAME
  value: "flask-demo"
```

Cette variable définit le nom du service qui sera associé aux traces.

Dans Jaeger, nous retrouverons le service :

```text
flask-demo
```

La deuxième variable définit l'adresse du collector :

```yaml
- name: OTEL_EXPORTER_OTLP_TRACES_ENDPOINT
  value: "http://jaeger-collector.observability.svc.cluster.local:4318/v1/traces"
```

Décomposition du nom DNS :

```text
jaeger-collector
       |
       v
Nom du Service Kubernetes

observability
       |
       v
Namespace

svc.cluster.local
       |
       v
Domaine DNS interne Kubernetes
```

Cette adresse permet à Flask de communiquer avec Jaeger sans connaître l'adresse IP du Pod.

### 12.2. Comprendre les probes

Kubernetes propose des mécanismes pour surveiller l'état des applications.

**Readiness Probe**

Elle permet de déterminer si le conteneur est prêt à recevoir du trafic.

**Liveness Probe**

Elle permet de déterminer si le conteneur fonctionne toujours correctement.

Dans notre configuration, Kubernetes effectue une requête HTTP sur la route `/` du port `5000`.

### 12.3. Comprendre NodePort

NodePort est un type de Service Kubernetes qui expose une application sur un port du nœud.

Nous l'utilisons pour accéder à Flask depuis notre machine.

Les principaux types de Services Kubernetes sont :

| Type | Utilisation |
|---|---|
| ClusterIP | Communication interne au cluster |
| NodePort | Exposition sur un port du nœud |
| LoadBalancer | Exposition à travers un répartiteur de charge externe |
| ExternalName | Association d'un Service à un nom DNS externe |

### 12.4. Déployer Flask

```bash
kubectl apply -f k8s/flask-deployment.yaml
```

Vérifier les Pods :

```bash
kubectl get pods
```

Vérifier le Service :

```bash
kubectl get svc flask-service
```

Consulter les logs :

```bash
kubectl logs deployment/flask-app
```

---

# PARTIE V — Génération des premières traces

## 13. Tester l'application Flask

Pour obtenir l'URL d'accès à Flask :

```bash
minikube service flask-service --url
```

La commande affiche une URL permettant d'accéder à l'application.

Exemple :

```text
http://127.0.0.1:XXXXX
```

Ouvrir cette adresse dans le navigateur.

Résultat attendu :

```text
Bienvenue dans ma super app !
```

Actualiser plusieurs fois la page afin de générer plusieurs requêtes.

## 14. Comment les traces sont-elles envoyées ?

Le fonctionnement est le suivant :

1. L'utilisateur envoie une requête HTTP à Flask.
2. Flask reçoit la requête.
3. OpenTelemetry génère des spans grâce à l'instrumentation.
4. Le span manuel `business.compute` est également créé.
5. Le `BatchSpanProcessor` regroupe les spans avant leur export.
6. `OTLPSpanExporter` transmet les données à Jaeger.
7. Le collector Jaeger reçoit les traces.
8. Jaeger les rend disponibles pour la consultation.

### 14.1. Comprendre BatchSpanProcessor

Dans notre application :

```python
provider.add_span_processor(
    BatchSpanProcessor(otlp_exporter)
)
```

Le BatchSpanProcessor ne transmet pas nécessairement chaque span immédiatement.

Il regroupe les spans pour les exporter par lots.

Cette méthode réduit le coût des communications réseau et améliore les performances par rapport à un export synchrone à chaque opération.

### 14.2. Comprendre OTLP HTTP et OTLP gRPC

OpenTelemetry propose notamment deux modes de communication :

| Protocole | Port par défaut | Description |
|---|---:|---|
| OTLP HTTP | 4318 | Transmission via HTTP |
| OTLP gRPC | 4317 | Transmission via gRPC |

Notre application utilise :

```text
OTLP HTTP
Port 4318
```

C'est pourquoi notre endpoint se termine par :

```text
/v1/traces
```

---

# PARTIE VI — Visualisation dans Jaeger

## 15. Accéder à l'interface Jaeger

Pour exposer l'interface Web, utiliser le port-forward :

```bash
kubectl port-forward -n observability svc/jaeger-query 16686:16686
```

Ouvrir le navigateur :

```text
http://localhost:16686
```

L'interface Jaeger permet de rechercher et d'analyser les traces.

## 16. Rechercher notre service Flask

Dans l'interface Jaeger :

1. Ouvrir la page de recherche.
2. Sélectionner le service `flask-demo`.
3. Cliquer sur le bouton de recherche.
4. Sélectionner une trace.
5. Examiner les spans associés.

Le résultat attendu est un service nommé :

```text
flask-demo
```

Une trace doit notamment contenir une opération correspondant à :

```text
business.compute
```

Les autres spans peuvent correspondre aux requêtes HTTP Flask instrumentées automatiquement.

### 16.1. Comment lire une trace ?

Une trace permet d'observer :

- Le temps total de traitement.
- Les opérations réalisées.
- La durée de chaque span.
- Les relations entre les spans.
- Les erreurs éventuelles.
- Les attributs associés aux opérations.

Cela permet de comprendre où une application passe du temps et de diagnostiquer certains problèmes.

---

# PARTIE VII — Dépannage

## 17. Commandes Kubernetes utiles

### Vérifier les Pods

```bash
kubectl get pods -A
```

### Vérifier les Services

```bash
kubectl get svc -A
```

### Vérifier les Deployments

```bash
kubectl get deployments -A
```

### Consulter les logs Flask

```bash
kubectl logs deployment/flask-app
```

### Consulter les logs Jaeger

```bash
kubectl logs deployment/jaeger -n observability
```

### Décrire un Pod Flask

```bash
kubectl describe pod -l app=flask-app
```

### Décrire un Pod Jaeger

```bash
kubectl describe pod -n observability -l app=jaeger
```

### Vérifier les endpoints du collector

```bash
kubectl get endpoints jaeger-collector -n observability
```

## 18. Erreurs fréquentes

### 18.1. ImagePullBackOff

**Cause possible :**

Kubernetes ne trouve pas l'image Docker demandée.

**Vérification :**

```bash
minikube image ls | grep flask-otel-app
```

**Solution :**

```bash
minikube image load flask-otel-app:1.0
```

Vérifier aussi le nom et le tag de l'image dans le manifeste.

### 18.2. CrashLoopBackOff

**Cause possible :**

L'application s'arrête après son démarrage.

**Diagnostic :**

```bash
kubectl logs deployment/flask-app
```

Pour consulter les logs du conteneur précédent :

```bash
kubectl logs -p deployment/flask-app
```

Examiner également :

```bash
kubectl describe pod -l app=flask-app
```

### 18.3. Jaeger ne démarre pas

Vérifier :

```bash
kubectl describe pod -n observability -l app=jaeger
```

Puis :

```bash
kubectl logs deployment/jaeger -n observability
```

Attention à la différence entre `command` et `args` dans Kubernetes.

L'image Jaeger 1.57 possède déjà cet ENTRYPOINT :

```text
/go/bin/all-in-one-linux
```

Il ne faut pas le remplacer inutilement.

### 18.4. Aucune trace dans Jaeger

Vérifier l'adresse du collector dans Flask :

```text
http://jaeger-collector.observability.svc.cluster.local:4318/v1/traces
```

Vérifier que le Service existe :

```bash
kubectl get svc jaeger-collector -n observability
```

Vérifier ses endpoints :

```bash
kubectl get endpoints jaeger-collector -n observability
```

Vérifier les logs Flask :

```bash
kubectl logs deployment/flask-app
```

Vérifier les logs Jaeger :

```bash
kubectl logs deployment/jaeger -n observability
```

Il faut également s'assurer que l'application reçoit des requêtes et que les spans sont bien exportés.

### 18.5. Erreur de connexion au collector

Une erreur de connexion peut provenir :

- D'un Service mal configuré.
- D'un namespace incorrect.
- D'un nom DNS incorrect.
- D'un Pod Jaeger non opérationnel.
- D'un port OTLP HTTP non disponible.

La première vérification consiste à contrôler le Service et ses endpoints.

---

# PARTIE VIII — Nettoyage du projet

## 19. Supprimer les ressources Kubernetes

Pour supprimer le déploiement Flask :

```bash
kubectl delete -f k8s/flask-deployment.yaml
```

Pour supprimer Jaeger :

```bash
kubectl delete -f k8s/jaeger-all-in-one.yaml
```

Vérifier :

```bash
kubectl get pods -A
```

Si le namespace `observability` existe encore :

```bash
kubectl get namespace observability
```

La suppression du manifeste Jaeger supprime normalement aussi le Namespace défini dans ce fichier.

## 20. Supprimer l'image Docker

Si l'on souhaite également supprimer l'image locale :

```bash
docker rmi flask-otel-app:1.0
```

Pour supprimer l'image présente dans Minikube :

```bash
minikube image rm flask-otel-app:1.0
```

Ces opérations sont facultatives : elles ne sont pas nécessaires pour simplement arrêter le projet.

---

# PARTIE IX — Notions essentielles à retenir

## 21. Différence entre métriques, logs et traces

Ces trois types de données sont les piliers de l'observabilité.

| Type | Description | Exemple |
|---|---|---|
| Metrics | Données numériques agrégées | Nombre de requêtes, durée moyenne |
| Logs | Événements enregistrés | Erreur de connexion à la base |
| Traces | Parcours d'une requête | Étapes d'une requête HTTP |

### Métriques

Dans notre application, Prometheus Client expose :

```python
VISITES = Counter(
    'visites_total',
    'Nombre total de visites'
)
```

Un Counter représente une valeur qui augmente au fil du temps.

```python
UTILISATEURS = Gauge(
    'utilisateurs_actifs',
    'Nombre d’utilisateurs actifs'
)
```

Un Gauge représente une valeur qui peut augmenter ou diminuer.

```python
TEMPS = Histogram(
    'temps_requete',
    'Temps des requêtes'
)
```

Un Histogram permet d'observer la distribution des durées ou d'autres valeurs numériques.

### Logs

Les logs enregistrent des événements textuels produits par l'application.

Dans Kubernetes, nous pouvons consulter les logs avec :

```bash
kubectl logs deployment/flask-app
```

### Traces

Les traces permettent de suivre une requête pendant son traitement.

Dans notre projet, elles sont produites par OpenTelemetry et visualisées avec Jaeger.

## 22. Différence entre OpenTelemetry et Jaeger

Il est important de ne pas confondre ces deux technologies.

**OpenTelemetry :**

- Instrumente les applications.
- Produit des données de télémétrie.
- Définit des API et des SDK.
- Permet d'exporter les données vers différents systèmes.

**Jaeger :**

- Reçoit les traces.
- Les stocke.
- Permet de les rechercher.
- Fournit une interface de visualisation.

En résumé :

```text
OpenTelemetry = Instrumenter et exporter

Jaeger = Recevoir, stocker et visualiser
```

## 23. Différence entre Docker et Kubernetes

**Docker :**

Permet de construire des images et d'exécuter des conteneurs.

**Kubernetes :**

Permet d'orchestrer les conteneurs sur un cluster.

Dans notre projet :

```text
Docker
  |
  v
Construction de l'image Flask
  |
  v
Minikube
  |
  v
Kubernetes
  |
  v
Déploiement du Pod Flask
```

---

# PARTIE X — Améliorations possibles

## 24. Évolutions du projet

Une fois la collecte et la visualisation des traces fonctionnelles, plusieurs améliorations sont envisageables :

| Évolution | Objectif |
|---|---|
| Prometheus | Collecter les métriques |
| Grafana | Créer des tableaux de bord |
| OpenTelemetry Collector | Centraliser et traiter les données de télémétrie |
| Loki | Centraliser les logs |
| Tempo | Stocker et rechercher des traces |
| Alertmanager | Gérer les alertes |
| Helm | Simplifier le déploiement des composants |
| Argo CD | Mettre en place le GitOps |
| Persistent Storage | Conserver les données après redémarrage |

### Architecture cible possible

```text
                 APPLICATION FLASK
                       |
          +------------+------------+
          |            |            |
          v            v            v
       TRACES       METRICS        LOGS
          |            |            |
          v            v            v
    OpenTelemetry   Prometheus    Loki
     Collector                    |
          |            |          |
          v            |          |
        Tempo          |          |
          |            |          |
          +------------+----------+
                       |
                       v
                    Grafana
                       |
                       v
                TABLEAUX DE BORD
```

Cette architecture est une évolution possible et non une partie déjà déployée du projet actuel.

---

# 25. Checklist de validation finale

Voici les points à valider pour considérer le projet fonctionnel.

- [ ] L'application Flask fonctionne localement.
- [ ] Les dépendances Python sont installées.
- [ ] L'image Docker `flask-otel-app:1.0` est construite.
- [ ] L'image est disponible dans Minikube.
- [ ] Le Pod Jaeger est `Running`.
- [ ] Le Service `jaeger-collector` possède des endpoints.
- [ ] Le Pod Flask est `Running`.
- [ ] Le Service `flask-service` est créé.
- [ ] L'application Flask est accessible depuis le navigateur.
- [ ] Les requêtes génèrent des traces.
- [ ] Le collector Jaeger reçoit les traces.
- [ ] Le service `flask-demo` apparaît dans Jaeger.
- [ ] Le span `business.compute` est visible dans une trace.

---

# Conclusion

Ce projet permet de mettre en pratique plusieurs concepts fondamentaux du DevOps et de l'observabilité.

Nous avons étudié le développement d'une application Flask, sa conteneurisation avec Docker, son déploiement dans Kubernetes à travers Minikube et l'intégration d'OpenTelemetry avec Jaeger.

L'objectif final est de disposer d'une application dont les opérations peuvent être observées et analysées à travers des traces distribuées.

Cette première architecture constitue une base pour évoluer vers une plateforme d'observabilité plus complète intégrant Prometheus, Grafana, Loki et OpenTelemetry Collector.

**Projet : Flask Observability avec Docker, Kubernetes, OpenTelemetry et Jaeger.**