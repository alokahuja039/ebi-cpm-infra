# Request to enable user for Pipelines & Deployments

* Service name. [1]
    * BitBucket
* Repository public key (RSA 2048 bit). [2]
    * ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDK5N2pkvPCVHYrOw9YNMcv+AwFwW1cwNhhUXrqPwogYTslsQEAeTO3AjaJbFtwgMCXN5kZRIg8B4pOHNTkneWVDDTN0kX0F0ecWa4kZbekfJkq9jhkLcO7z7TfuZKfLVZCI7XWy9tp1wcGsoDr/+YSiYdUCryW0Yopv2lIVpx/SCy479MOwd1M3o0ARKZyjZNzsPi51BYzinDho/KXIgnPOiQS3G30XK/xhE/dW8LSHWnhqPEvPwGZRtfF+eiISBIh0gVsjb/1xHHCJiPC+v7ggtaS6pFbRazYFt9MUw0in2pm159xy3zK1B5ubToF4zssPJOgggTbfhfJMdnhSiBV
* Name & email of process owner and relay.
    * Jorge Luis Villanueva <jorge.villanueva@freshconsulting.com>
    * Erick Rodriguez Alcantar <erick.rodriguez@freshconsulting.com>
* Name of the instances to be included in the process.
    * ebi-[dev,stg,pro]-worker-i[1-4]
* Repository name.
    * ebi-cpm-airflow-dags
* Assigned user name. [3]  

*Notes:*  
[1] AWS CodeCommit, Azure DevOps, GCP Cloud Source, GitLab, GitHub, BitBucket, etc.   
[2] Per project.   
[3] Use of Infrastructure.   

> Version 1.0.0_20240416