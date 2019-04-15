## Quick

Quick set up can be done with `docker-compose up`

## Long

To set up this you will need

* RabbitMQ
* Postgres
* python3 - this works on python3.6 and probably won't work on other versions, but you can try
* (Optional) nodejs environment to build frontend

### RabbitMQ

Install with the credentials from https://github.com/c0rvax/project-black/blob/master/config/config.yml

### Postgres

Install with the credentials from https://github.com/c0rvax/project-black/blob/master/config/config.yml

### Install Python3 

Install that for your architecture (3.6 and 3.7 seem to be OK). Next install dependencies from https://github.com/c0rvax/project-black/blob/master/requirements.txt

### Install nodejs

Goto `app/` and run

```
npm i
npm run dev
```

### Run python server

In the main app directory run `python3 server.py`

### Run amass worker

In the main app directory run `python3 spawn_worker.py amass`