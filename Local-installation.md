### Flapjack client

In addition to having the flapjack public site [flapjack](https://www.flapjack.org), users can install the system in their own servers or laptops. In order for this to work, you need to install the application in this front-end repository and also the REST API. This instructions cover the installation of the front-end, for installing the API go to [flapjack_api](https://github.com/SynBioUC/flapjack_api/).

#### Install requirements
* Git
* docker>=18.09.5 
* docker-compose>=1.23.2

#### Installation
<pre><code>$ git clone https://github.com/SynBioUC/flapjack_frontend.git
$ cd flapjack_frontend/
$ docker-compose -f docker-compose.dev.yml up --build</code></pre>