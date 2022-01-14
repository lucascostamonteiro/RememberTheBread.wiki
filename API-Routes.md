API Routes

## List
A logged in user may delete one of my lists, removing it from my list summary, from database, and redirecting to the default page `/:user/all`.

   `DELETE /:user/:listId`

A logged in user may edit one of my lists, marking it as complete or renaming it, which appears both in the database and on the frontend.

   `PUT /:user/:listId`

## Task
A logged in user may delete one of my tasks, removing it from my `/app` page and from database.

   `DELETE /:user/:taskId`

A logged in user may edit one of my tasks, marking it as complete or renaming it, which appears both in the database and on the frontend.

   `PUT /:user/:taskId`