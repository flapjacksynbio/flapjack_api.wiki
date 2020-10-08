### Flapjack REST API

In addition to having the flapjack public site [flapjack](https://www.flapjack.org), users can install the system in their own servers or laptops. In order for this to work, you need to install the application in this back-end repository and also the interactive fron-end. 

For a comprehensive documentation and deployment instructions, you can access the [Flapjack backend documentation](https://github.com/SynBioUC/flapjack_api/blob/gh-pages/Flapjack_doc_backend.pdf) (in constant development).

This instructions cover the **local installation** of the back-end, for installing the client go to [flapjack_frontend](https://github.com/SynBioUC/flapjack_frontend/).

#### Install requirements
* Git
* docker>=18.09.5 
* docker-compose>=1.23.2

#### Installation
<pre>
<code>
$ git clone https://github.com/SynBioUC/flapjack_api.git
$ cd flapWeb_api/
$ docker-compose -f docker-compose.dev.yml up --build
</code>
</pre>
#### Make migrations
Enter to the docker container env and run migrations (execute the SQL commands):
<pre>
<code>
$ docker exec -it api bash
$ python manage.py migrate
</code>
</pre>
#### Data base exploration. Use password = 123456
<pre>
<code>
$ docker exec -it api bash
$ psql -U guillermo -h db -d registry
</code>
</pre>