# Chat Platform API

Maintained by **BeanColby44**.

This NestJS backend supports direct messages, group conversations, friend requests, and user profiles. The HTTP API uses cookie-based sessions stored in MySQL. A Socket.IO gateway delivers real-time updates for messages, typing indicators, presence, and voice and video call signaling.

## Run locally

Install Node.js, Yarn Classic, and MySQL. Create a local development database and a MySQL user with permission to create and update tables in it. TypeORM synchronizes the schema when the server starts.

Create `.env.development` beside `package.json`. Set the database values to match your local installation and replace the cookie secret with a random value.

```dotenv
PORT=3001
MYSQL_DB_HOST=127.0.0.1
MYSQL_DB_PORT=3306
MYSQL_DB_NAME=chat_platform
MYSQL_DB_USERNAME=chat_app
MYSQL_DB_PASSWORD=replace_with_database_password
COOKIE_SECRET=replace_with_random_secret
```

From the project directory, install the locked dependencies and start the development server.

```sh
yarn install --frozen-lockfile
yarn start:dev
```

With these settings, the HTTP API base is `http://localhost:3001/api`. The server accepts browser requests from `http://localhost:3000`. Include credentials in browser requests so the session cookie is sent after login.

For file uploads, the image storage module reads `SPACES_KEY` and `SPACES_SECRET_KEY`. Check the configured storage endpoints before enabling uploads in your environment. [Storage configuration](src/image-storage/image-storage.module.ts)

## Development commands

| Command | Purpose |
| --- | --- |
| `yarn start:dev` | Restart the server when source files change |
| `yarn build` | Compile the TypeScript application |
| `yarn start:prod` | Run the compiled server after building |
| `yarn test` | Run unit tests |
| `yarn test:e2e` | Run end-to-end tests |
| `yarn test:cov` | Generate a test coverage report |
