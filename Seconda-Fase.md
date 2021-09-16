# Build dell'immagine Docker.
L'ultima fase del workflow analizzato nella sezione precedente: `build-docker-image`, si occupa di costruire l'immagine docker dell'applicazione e di pubblicarla su [Docker Hub](https://hub.docker.com/). Questa operazione permette di rendere costantemente disponibile in cloud l'ultima versione stabile del software.

JHipster mette a disposizione dello sviluppatore il plugin [Jib](https://github.com/GoogleContainerTools/jib/tree/master/jib-maven-plugin) per effettuare il build dell'immagine e' sufficiente eseguire il comando 