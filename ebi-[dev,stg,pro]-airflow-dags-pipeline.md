# Request to enable user for Pipelines & Deployments

* Service name. [1]
    * BitBucket
* Repository public key (RSA 2048 bit). [2]
    * ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCkpBEuJJyJXQqp8kXFZ5PUBW5625ucqSpBNCqcy0yfMLJk83yqgZ2rPBtSJzpod2Beir554XWRWFMbk6V4WstAdpLSZD6SwdiDjwbN2cmG7Fu6PqMalSNgEDPG5WW8iq1btPbkr7qKODY1JaTL0ucz+ApE9qNhnqpSoR9KoepEPRXJfqcy8GZnailleL9SkyramyDFK+iXPC/DRGODl6kY4S+8PNMbb0VFwbKAJIcVlnbRfShwUKDlW22q3ZF9iBhn/p39BbyoSAx3YpN/T0jh33CgU4TFyCIJ9dUUfWt1rXEzAeVOpHUFYlWpIwYgcnHs20JITxnHffujI+WCx6wJ bb-pipelines@ebi2024-08-20T162351
* Name & email of process owner and relay.
    * Jorge Luis Villanueva <jorge.villanueva@freshconsulting.com>
    * Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com>
* Name of the instances to be included in the process.
    * ebi-[dev,stg,pro]-worker-i[1-4]
* Repository name.
    * ebi-cpm-airflow-dags
    * ebi-cpm-airflow
* Assigned user name. [3]
    * bb-pipelines

*Notes:*  
[1] AWS CodeCommit, Azure DevOps, GCP Cloud Source, GitLab, GitHub, BitBucket, etc.   
[2] Per project.   
[3] Use of Infrastructure.   

> Version 1.0.0_20240416