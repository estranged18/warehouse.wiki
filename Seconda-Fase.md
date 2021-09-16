# Build dell'immagine Docker.
L'ultima fase del [workflow](https://github.com/estranged18/warehouse/blob/master/.github/workflows/java-CI-CD-with-maven-%5Bmaster%5D.yml) analizzato nella sezione precedente, `build-docker-image`, si occupa di costruire l'immagine Docker dell'applicazione e di pubblicarla su [Docker Hub](https://hub.docker.com/). Questa operazione permette di rendere costantemente disponibile in cloud l'ultima versione stabile del software.

![](https://imgur.com/oSyNwxZ.png)

JHipster mette a disposizione dello sviluppatore il plugin [Jib](https://github.com/GoogleContainerTools/jib/tree/master/jib-maven-plugin), che esegue build e push dell'immagine tramite il comando: `mvn compile jib:build`, dopo aver effettuato il login su Docker Hub. 

Jib svolge questa operazione senza necessita' di avere Docker installato sulla propria macchina, quindi non ha bisogno del Docker Dameon, ne' di un _Dockerfile _con le instruzioni da seguire.

# Messa in produzione su Docker.
Una volta scaricata l'immagine di Warehouse e' sufficiente lanciare il [Docker-Compose](https://github.com/estranged18/warehouse/blob/master/src/main/docker/app.yml) per avviare l'applicazione in modalita' _produzione_ all'interno di un container. 

Il Compose si occupera' di scaricare e installare anche l'immagine del database PostgresSQL in un altro container e collegarlo a quello contente l'applicazione, tramite il comando: `$docker-compose -f <PATH>/file-compose.yml up`. 

![](https://imgur.com/3fUGe69.png)



