# Den Fehler „Uploads are disabled" bei Ethereum EIPs beheben

[English version](README.md)

Wenn GitHub die Meldung **„Uploads are disabled. File uploads require push access to this repository."** anzeigt, während Sie zu [`ethereum/EIPs`](https://github.com/ethereum/EIPs) beitragen möchten, versuchen Sie in der Regel, Dateien direkt in das Haupt-Repository hochzuladen.

In dieses Repository dürfen nur Maintainer direkt pushen. Mitwirkende sollten von einem **Fork** aus arbeiten und anschließend einen **Pull Request** öffnen.

## Was der Fehler bedeutet

Die Meldung bedeutet **nicht**, dass Sie nicht beitragen können. Sie bedeutet:

- Sie haben keinen direkten Schreibzugriff auf `ethereum/EIPs`
- GitHub blockiert Uploads in das Upstream-Repository
- Sie müssen Ihre Änderungen stattdessen aus Ihrem eigenen Fork einreichen

## Empfohlener Workflow

Mit diesen Schritten tragen Sie auf dem üblichen GitHub-Weg bei.

### 1. Das EIPs-Repository forken

Öffnen Sie das [Repository ethereum/EIPs](https://github.com/ethereum/EIPs) und wählen Sie **Fork**.

Erstellen Sie den Fork in Ihrem eigenen GitHub-Konto, damit Sie dort Änderungen pushen dürfen.

### 2. Den eigenen Fork klonen

Klonen Sie **Ihren Fork**, nicht das Upstream-Repository:

```bash
git clone https://github.com/YOUR-USERNAME/EIPs.git
cd EIPs
```

Ersetzen Sie `YOUR-USERNAME` durch Ihren GitHub-Benutzernamen.

### 3. Den Upstream-Remote hinzufügen

Verbinden Sie Ihren lokalen Klon mit dem offiziellen EIPs-Repository, damit Sie künftige Updates abrufen können:

```bash
git remote add upstream https://github.com/ethereum/EIPs.git
git remote -v
```

Danach sollte `origin` auf Ihren Fork und `upstream` auf `ethereum/EIPs` zeigen.

### 4. Einen Branch für die Änderung erstellen

Erstellen Sie vor dem Bearbeiten einen eigenen Branch, statt direkt auf `master` zu arbeiten:

```bash
git checkout -b your-eip-change
```

Verwenden Sie einen kurzen, beschreibenden Branch-Namen, der zu Ihrer Arbeit passt.

### 5. Änderungen vornehmen und committen

Bearbeiten Sie die gewünschten Dateien. Für einen neuen EIP-Entwurf kopieren Sie die Vorlage und ersetzen `draft_title_abbrev` durch einen kurzen Titel:

```bash
cp eip-template.md EIPS/eip-draft_title_abbrev.md
```

Committen Sie anschließend Ihre Arbeit:

```bash
git add .
git commit -m "docs: describe your change"
```

Verwenden Sie eine Commit-Nachricht, die klar beschreibt, was Sie geändert haben.

### 6. In den eigenen Fork pushen

Pushen Sie Ihren Branch zu GitHub:

```bash
git push -u origin your-eip-change
```

Dieser Push geht an **Ihren Fork**. GitHub erlaubt ihn daher, obwohl Sie keinen Schreibzugriff auf das Upstream-Repository haben.

### 7. Einen Pull Request öffnen

Nach dem Push:

1. Öffnen Sie Ihren Fork auf GitHub
2. Wählen Sie die Aufforderung zum Erstellen eines Pull Requests
3. Prüfen Sie, dass das Basis-Repository `ethereum/EIPs` ist
4. Reichen Sie Ihren Pull Request zur Überprüfung ein

## Den Fork aktuell halten

Synchronisieren Sie Ihren Fork mit dem Upstream-Repository, bevor Sie neue Änderungen vornehmen:

```bash
git fetch upstream
git checkout master
git merge upstream/master
git push origin master
```

## Falls Sie das falsche Repository geklont haben

Haben Sie `https://github.com/ethereum/EIPs.git` direkt geklont und lokal zu arbeiten begonnen, lässt sich das meist beheben, ohne Änderungen zu verlieren:

```bash
git remote rename origin upstream
git remote add origin https://github.com/YOUR-USERNAME/EIPs.git
git push -u origin your-eip-change
```

So bleibt das offizielle Repository als `upstream` erhalten, und Ihr Fork wird zum neuen `origin`.

## Checkliste zur Fehlerbehebung

Wenn der Upload-Fehler weiterhin auftritt, prüfen Sie Folgendes:

- Sie pushen nach `https://github.com/YOUR-USERNAME/EIPs.git`
- Ihr Branch existiert in Ihrem Fork
- Sie öffnen einen Pull Request, statt direkt in `ethereum/EIPs` hochzuladen
- Sie sind in dem GitHub-Konto angemeldet, dem der Fork gehört

## Ressourcen

- [Repository ethereum/EIPs](https://github.com/ethereum/EIPs)
- [GitHub Docs: Fork a repository](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
- [GitHub Docs: Creating a pull request from a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)
- [GitHub Docs: Managing remote repositories](https://docs.github.com/en/get-started/git-basics/managing-remote-repositories)

## Umfang dieses Repositorys

Dieses Repository ist nur ein Leitfaden für den Beitrags-Workflow. Hier werden **keine** echten EIP-Änderungen eingereicht. Für tatsächliche Vorschläge und Änderungen nutzen Sie das Repository [`ethereum/EIPs`](https://github.com/ethereum/EIPs).
