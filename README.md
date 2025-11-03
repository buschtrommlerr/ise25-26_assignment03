# CampusCoffee (WS 25/26)

## Prerequisites

* Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) or a compatible open-source alternative such as [Rancher Desktop](https://rancherdesktop.io/).
* Install the [Temurin JDK 21](https://adoptium.net/temurin/releases/?version=21&os=any&arch=any) and [Maven 3.9](https://maven.apache.org/install.html) either via the provided [`mise.toml`](mise.toml) file (see [getting started guide](https://mise.jdx.dev/getting-started.html) for details) or directly via your favorite package manager.
* Install a Java IDE. We recommend [IntelliJ](https://www.jetbrains.com/idea/), but you are free to use alternatives such as [VS Code](https://code.visualstudio.com/) with suitable extensions.

## Build application

First, make sure that the Docker daemon is running.
Then, to build the application, run the following command in the command line (or use the Maven integration of your IDE):

```shell
mvn clean install
```
**Note:** In the `dev` profile, all repositories are cleared before startup, the initial data is loaded (see [`LoadInitialData.java`](application/src/main/java/de/seuhd/campuscoffee/LoadInitialData.java)).

You can use the quiet mode to suppress most log messages:

```shell
mvn clean install -q
```

## Start application (dev)

First, make sure that the Docker daemon is running.
Before you start the application, you first need to start a Postgres docker container:

```shell
docker run -d -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres:17-alpine
```

Then, you can start the application:

```shell
cd application
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```
**Note:** The data source is configured via the [`application.yaml`](application/src/main/resources/application.yaml) file.

## REST API

You can use `curl` in the command line to send HTTP requests to the REST API.

### POS endpoint

#### Get POS

All POS:
```shell
curl http://localhost:8080/api/pos
```
POS by ID:
```shell
curl http://localhost:8080/api/pos/1 # add valid POS id here
```

#### Create POS

```shell
curl --header "Content-Type: application/json" --request POST --data '{"name":"New Café","description":"Description","type":"CAFE","campus":"ALTSTADT","street":"Hauptstraße","houseNumber":"100","postalCode":69117,"city":"Heidelberg"}' http://localhost:8080/api/pos
```

#### Update POS

Update title and description:
```shell
curl --header "Content-Type: application/json" --request PUT --data '{"id":4,"name":"New coffee","description":"Great croissants","type":"CAFE","campus":"ALTSTADT","street":"Hauptstraße","houseNumber":"95","postalCode":69117,"city":"Heidelberg"}' http://localhost:8080/api/pos/4 # set correct POS id here and in the body
```

## Übungszettel 3, Aufgabe 3.2c: Alle verwendeten Befehle zum senden einer neuen POS an die REST API mittels POST-Request

### 1. Umgebung einrichten und Anwendung starten 
Zunächst: Desktop Docker öffnen (damit Postgres im Container gestartet werden kann)  
In das Repository wechseln: 
```shell 
cd ~/Documents/Informatik/ISW/ise25-26_assignment03
```

Und den Postgres-Container starten:
```shell
docker run -d -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres:17-alpine
```

In den application path wechseln:
```shell
cd application
```

Und die Anwendung starten (lokaler Webserver wird gestartet):
```shell
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

Das Terminalfenster ist jetzt erstmal blockiert. Wechsle in neues Terminal. 

### 2. Neuen POS-Eintrag über die REST-API createn

Zunächst rufen wir alle bereits eingetragenen POS auf:
```shell
curl http://localhost:8080/api/pos
```

Für die Bäckerei Kohlmann brauchen wir die Infos: name, description, type, campus, street, houseNumber, postalCode, city. Diese holen wir von Google Maps.
Um für die Bäckerei Kohlmann einen neuen POS anzulegen, schicken wir einen POST-Request an die URL http://localhost:8080/api/pos. Die von Maps extrahierten
Informationen sind im POST-Request im JSON-Format enthalten:
```shell
curl --header "Content-Type: application/json" --request POST --data '{"name":"Bäckerei Kohlmann","description":"Walking distance to KIP","type":"BAKERY","campus":"INF","street":"Im Neuenheimer Feld","houseNumber":"370","postalCode":69120,"city":"Heidelberg"}' http://localhost:8080/api/pos
```

Der Server trägt das empfangene POS dann in die Datenbank ein.

### 3. POS-Eintrag prüfen

Mittels
```shell
curl http://localhost:8080/api/pos
```

können wir den Inhalt der Datenbank nochmal einsehen und sicherstellen, dass die Bäckerei Kohlmann auch eingetragen ist. 
Alternativ können wir die POS ID (welche im JSON-Objekt in der Antwort des Servers beim Anlegen des neuen POS-Eintrags enthalten war) verwenden:

```shell
curl http://localhost:8080/api/pos/5
```

### 4. README.md bearbeiten

```shell
nano README.md 
```
