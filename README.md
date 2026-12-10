# Student Payment System

## Run with Docker

Install Docker Desktop, then from the repository root run:

```sh
docker compose up --build
```

Open the app at [http://localhost:8080](http://localhost:8080). The frontend
proxies API requests to the backend; MongoDB and PostgreSQL are available to
the application on the internal Compose network. PostgreSQL migrations run
automatically when the backend starts.

MongoDB and PostgreSQL data are stored on the host in
`D:\Mitesh Juikar\Docker\Volume\student_payment_system\mongo` and
`D:\Mitesh Juikar\Docker\Volume\student_payment_system\postgres`. Docker
creates these directories if they do not exist. To stop the services without
removing data, run:

```sh
docker compose down
```

The PostgreSQL container and backend use the same `POSTGRES_PASSWORD` value.
The default (`postgres`) is intended only for local development. To choose a
different password, create a repository-root `.env` file:

```env
POSTGRES_PASSWORD=your_local_password
```

PostgreSQL uses this value only when initializing an empty data directory.
Changing it later does not change the password in an existing database; update
the PostgreSQL role password in that database and keep `.env` in sync.

To rebuild after changing application code or dependencies, run
`docker compose up --build` again.
