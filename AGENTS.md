## About This Project

This is a full-stack social learning platform built with the TERN stack (TypeScript, Express, React, Node.js) and PostgreSQL. The project is structured as a monorepo with a `client` directory for the React frontend and a `server` directory for the Express backend.

## Getting Started

1.  **Install dependencies**:
    ```bash
    npm install
    ```
2.  **Set up environment variables**:
    Create a `.env` file in the root directory and add your PostgreSQL database connection string:
    ```
    DATABASE_URL="your_postgresql_database_url"
    ```
3.  **Run database migrations**:
    ```bash
    npm run db:push
    ```
4.  **Run the development server**:
    ```bash
    npm run dev
    ```
    This will start both the backend server and the Vite development server for the frontend. The application will be available at `http://localhost:5000`.

## Running Tests

There are currently no tests in the project. When adding new features, please include corresponding tests. You can run tests using the `npm test` command.

## Code Style

This project uses Prettier for code formatting and ESLint for linting. Please ensure that you have the appropriate extensions installed in your editor to automatically format your code on save.

Before committing, you can run the following commands to check for any issues:
```bash
npm run check # Runs the TypeScript compiler to check for type errors
```

## Database Migrations

This project uses Drizzle ORM to manage the database schema. The schema is defined in `shared/schema.ts`.

When you make changes to the schema, you will need to create a new migration file. You can do this by running the following command:
```bash
npx drizzle-kit generate
```
This will generate a new migration file in the `migrations` directory.

To apply the migrations to your database, run the following command:
```bash
npm run db:push
```

## Deployment

The project can be built for production by running the following command:
```bash
npm run build
```
This will create a `dist` directory with the compiled server code and the built frontend assets.

To run the application in production, use the following command:
```bash
npm run start
```
