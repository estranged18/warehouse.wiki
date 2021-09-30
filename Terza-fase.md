La terza fase prevede la messa in produzione di Warehouse su ambiente cloud scalabile, e l'integrazione dello step di deployment automatico alla CI/CD pipeline di GitHub. <br />
Secondo questo approccio, ogni modifica che viene apportata al software e' disponibile in produzione entro pochi minuti dal commitment e l'utente finale puo' accedere all'ultima versione dell'applicazione in qualsiasi momento, attraverso uno specifico URL.

# Esecuzione di Warehouse su cloud AWS

Tramite il servizio AWS Elastic Beanstalk e' stato configurato il seguente ambiente di esecuzione:

![](https://imgur.com/2rDN8ti.png)

* Una macchina [EC2](https://aws.amazon.com/ec2/) di tipo _t2.micro_ scalabile on demand fino a quattro istanze.
* Ogni istanza ospita Java Corretto 11 su [Amazon Linux 2](https://aws.amazon.com/amazon-linux-2/) a 64bit.
* Un database PostgreSQL istanziato tramite il servizio [RDS](https://aws.amazon.com/rds/), all'interno dell'ambiente stesso. Il database é in esecuzione su una macchina di tipo _t3.micro_.
* Un Application Load Balancer ([ELB](https://aws.amazon.com/elasticloadbalancing/)), che si occupa di gestire il traffico HTTP instradando in modo automatico le varie richieste.

# Continuous Deployment
Il deployment dell'applicazione su Elastic Beanstalk viene eseguito in modo automatico tramite una [specifica](https://github.com/einaregilsson/beanstalk-deploy) GitHub Action, soltanto se tutti i test di unita' e di integrazioni degli step precedenti hanno avuto esito positivo.

![](https://imgur.com/1nKQfqv.png)

La Action deve generare un bundle contenente il file _.JAR_ e un [Procfile](https://github.com/estranged18/warehouse/blob/master/Procfile) (privo di estensione), che indica le coordinate da passare all'ambiente per eseguire correttamente l'applicazione in cloud:
- Porta di ascolto del server.
- URL di riferimento del database da connettere all'applicazione.
- Username e password di accesso al database.

Al termine della procedura, l'ambiente eseguira' l'ultima versione dell'applicazione, ovvero quella che e' appena stata distribuita.

![](https://imgur.com/wJRBnv3.png)