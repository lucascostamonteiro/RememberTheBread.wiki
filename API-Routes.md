API Routes

## List
A logged in user may delete one of my lists, removing it from my list summary, from database, and redirecting to the default page `/:user/all`.

   `DELETE /:user/:listId`

## Task
A logged in user may delete one of my tasks, removing it from my `/app` page and from database.

   `DELETE /:user/:taskId`