# SoloSpace

SoloSpace is a feature-rich social learning platform designed to connect learners and creators. It provides a collaborative environment for users to share knowledge, engage in discussions, and learn together.

## Features

*   **Social Feed**: A central feed where users can see posts from people they follow.
*   **Spaces**: Dedicated areas for specific topics, projects, or groups.
*   **Discussions**: Threaded discussions within spaces to facilitate conversations.
*   **Courses**: A complete learning management system (LMS) with courses, lessons, and progress tracking.
*   **Gamification**: Leaderboards and achievements to encourage engagement.
*   **Direct Messaging**: Private one-on-one and group messaging.
*   **Bookmarks**: Save posts for later reference.
*   **User Profiles**: Customizable user profiles with activity history.
*   **Admin Panel**: A comprehensive admin dashboard to manage users, courses, and site settings.
*   **And more**: Including polls, media uploads, notifications, and a global search.

## Technology Stack

*   **Frontend**:
    *   [React](https://reactjs.org/)
    *   [Vite](https://vitejs.dev/)
    *   [TypeScript](https://www.typescriptlang.org/)
    *   [Tailwind CSS](https://tailwindcss.com/)
    *   [shadcn/ui](https://ui.shadcn.com/)
    *   [TanStack Query](https://tanstack.com/query/latest)
    *   [Wouter](https://github.com/molefrog/wouter)
*   **Backend**:
    *   [Node.js](https://nodejs.org/)
    *   [Express.js](https://expressjs.com/)
    *   [TypeScript](https://www.typescriptlang.org/)
    *   [Drizzle ORM](https://orm.drizzle.team/)
    *   [PostgreSQL](https://www.postgresql.org/)
    *   [Passport.js](http://www.passportjs.org/) for authentication

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

*   Node.js and npm
*   A PostgreSQL database

### Installation

1.  Clone the repo
    ```sh
    git clone https://github.com/your_username/solospace.git
    ```
2.  Install NPM packages
    ```sh
    npm install
    ```
3.  Set up your environment variables. Create a `.env` file in the root directory and add the following:
    ```
    DATABASE_URL="your_postgresql_database_url"
    ```
4.  Apply database migrations:
    ```sh
    npm run db:push
    ```
5.  Run the development server:
    ```sh
    npm run dev
    ```

The application will be available at `http://localhost:5000`.

## Project Structure

```
.
├── client/         # Frontend React application
│   ├── src/
│   │   ├── components/ # Reusable UI components
│   │   ├── hooks/      # Custom React hooks
│   │   ├── lib/        # Utility functions and libraries
│   │   ├── pages/      # Application pages
│   │   └── App.tsx     # Main application component and router
│   └── index.html
├── server/         # Backend Express.js application
│   ├── services/   # Business logic for various features
│   ├── index.ts    # Server entry point
│   ├── routes.ts   # API route definitions
│   └── auth.ts     # Authentication setup
├── shared/         # Code shared between client and server
│   └── schema.ts   # Drizzle ORM database schema
└── package.json
```
