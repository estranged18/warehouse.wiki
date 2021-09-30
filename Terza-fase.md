La terza fase prevede la messa in produzione di Warehouse su ambiente cloud scalabile, e l'integrazione dello step di deployment automatico alla CI/CD pipeline di GitHub. <br />
In questo modo l'utente esterno potra' raggiungere l'applicazione in qualsiasi momento, attraverso uno specifico [URL](http://warehouse-dev.eba-kmvc9yxy.eu-west-1.elasticbeanstalk.com/) e avere sempre a disposizione l'ultima versione disponibile.

# Esecuzione di Warehouse su cloud AWS

Tramite il servizio AWS Elastic Beanstalk e' stato configurato il seguente ambiente di esecuzione:

![](https://imgur.com/2rDN8ti.png)

* Una macchina [EC2](https://aws.amazon.com/ec2/) di tipo _t2.micro_ scalabile on demand fino a quattro istanze.
* Ogni istanza ospita Java Corretto 11 su [Amazon Linux 2](https://aws.amazon.com/amazon-linux-2/) a 64bit.
* Un database PostgreSQL istanziato tramite il servizio [RDS](https://aws.amazon.com/rds/), all'interno dell'ambiente stesso. Il database é in esecuzione su una macchina di tipo _t3.micro_.
* Un Application Load Balancer ([ELB](https://aws.amazon.com/elasticloadbalancing/)), che si occupa di gestire il traffico HTTP instradando in modo automatico le varie richieste.

