state: 26th Feb 2018


* create archives, xx_xx_xxxx -> current date; exclude node_modules, other excluded files needs to be determined:

  `$ tar --exclude='epi-lab-client/node_modules' -czvf epi-lab-client_xx_xx_xxxx.tar.gz epi-lab-client`

  `$ tar --exclude='epi-lab-server/node_modules' -czvf epi-lab-server_xx_xx_xxxx.tar.gz epi-lab-server`


* if it concerns: move archives to win


* from win copy archives to <intermediate server> with e.g. winscp


* from <intermediate server> copy both archives to the web server machine:

  `$ scp epi-lab-* xxx@<web_server>:/...`


### on the web server machine


Currently the app is running under a user accountr. We need to get nodejs and mongodb installed globally
in order to run the app systemwide.

Installation dir:

- unpack archives:

  `  $ tar -xzvf epi-lab-client_xx_xx_xxxx.tar.gz`

  `  $ tar -xzvf epi-lab-server_xx_xx_xxxx.tar.gz`

- in epi-lab-server

  `  $ yarn`

- in epi-lab-client

  `  $ yarn`

Running the app:
- start mongo

- start backend, in epi-lab-server:

  `  $ export NODE_ENV=production`

  `  $ npm start`

- start frontend, in epi-lab-client:

  `  $ npm start`

  `  $ ng build`




