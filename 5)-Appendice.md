# Sicurezza

Un aspetto importante per la sicurezza del progetto é quello dell'esposizione di dati sensibili all'interno dei file del repository.

Affinche' sia possibile effettuare operazioni come il deploy su AWS, oppure il caricamento dell'immagine dell'applicazione su Docker Hub, e' necessario autenticarsi tramite le credenziali associate all'account del relativo servizio. Questa problematica e' stata trattata attraverso l'utilizzo dei [GitHub Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets):

![](https://imgur.com/qhgThEh.png)

In questo modo, ogni volta che sara' necessario inserire il valore di una di queste informazioni, bastera' scrivere il nome del secret relativo ad esso. <br /> E' possibile notare questa pratica nell'immagine seguente, estratta del file [_.yml_](https://github.com/estranged18/warehouse/blob/master/.github/workflows/java-CI-CD-with-maven-%5Bmaster%5D.yml) che gestisce la pipeline CI/CD.

![](https://imgur.com/5mDO6Yi.png)

Un altro file che contiene dati sensibili e' il [Procfile](https://github.com/estranged18/warehouse/blob/master/Procfile). Il Procfile contiene tutte le informazioni necessarie per l'esecuzione dell'applicazione nell'environment Elastic Beanstalk: la porta di ascolto del server, l'URL di connessione al database RDS e le credenziali di accesso al database stesso. Queste informazioni sono state salvate in un set di variabili di ambiente e sostituite con esse all'interno del file.

![](https://imgur.com/RM9Tqq8.png) 

# Istruzioni per l'uso del progetto

Per contribuire allo sviluppo dell'applicazione e' sufficiente proporre le modifiche da integrare al sorgente tramite l'operazione di [Pull Request](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests), ma prima di effettuare la richiesta e' necessario modificare i seguenti file aggiornando correttamente il numero di versione, al fine di garantire la coerenza dell'intero sistema:
- [Procfile](https://github.com/estranged18/warehouse/blob/master/Procfile):           _... warehouse-x.y.z-SNAPSHOT.jar_
- [package.json](https://github.com/estranged18/warehouse/blob/master/package.json):   _... "version": "x.y.z-SNAPSHOT", ..._
- [pom.xml](https://github.com/estranged18/warehouse/blob/master/pom.xml):             _... <version>x.y.z-SNAPSHOT</version> ..._
- [java-CI-CD-with-maven-[master].yml](https://github.com/estranged18/warehouse/blob/master/.github/workflows/java-CI-CD-with-maven-%5Bmaster%5D.yml):
  - _... run: zip -j vx.y.z-SNAP.zip Procfile target/warehouse-x.y.z-SNAPSHOT.jar ..._
  - _... version_label: vx.y.z-SNAPSHOT ..._
  - _... deployment_package: vx.y.z-SNAP.zip ..._
- [release-and-publish-[master].yml](https://github.com/estranged18/warehouse/blob/master/.github/workflows/release-and-publish-%5Bmaster%5D.yml):
  - _... tag_name: x.y.z-SNAPSHOT ..._
  - _... release_name: Warehouse x.y.z-SNAPSHOT ..._
  - Nella sezione _body_ e' possibile descrivere i cambiamenti apportati alla nuova versione da rilasciare.
- [elastic-beanstalk-deploy[master].yml](https://github.com/estranged18/warehouse/blob/master/.github/workflows/elastic-beanstalk-deploy-%5Bmaster%5D.yml)
  - _...


