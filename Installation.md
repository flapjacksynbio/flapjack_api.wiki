### Flapjack REST API

In addition to having the flapjack public site [flapjack](https://www.flapjack.org), users can install the system in their own servers or laptops. In order for this to work, you need to install the application in this back-end repository and also the interactive fron-end. This instructions cover the installation of the back-end, for installing the client go to [flapjack_frontend](https://github.com/SynBioUC/flapjack_frontend/).

#### Install requirements
* Git
* docker>=18.09.5 
* docker-compose>=1.23.2

#### Installation
* `git clone https://github.com/SynBioUC/flapjack_api.git`
* `cd flapWeb_api/`
* `docker-compose -f docker-compose.dev.yml up --build`

#### Make migrations
Enter to the docker container env:
* `docker exec -it api bash`
* Run the migrations (execute the SQL commands):
 `python manage.py migrate`

#### Data base exploration
* `docker exec -it api bash`
* `psql -U guillermo -h db -d registry`
* Password: 123456