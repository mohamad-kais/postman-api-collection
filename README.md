# Postman — Restful-Booker

A Postman collection for the Restful-Booker API. Same API as my Cypress repo, different tool.

Three folders: Health, Auth, and Booking Lifecycle (create → get → put → patch → delete → verify). Every request has assertions in its Tests tab. The Auth request stashes the token in a collection variable and Create stashes the booking id, so the lifecycle folder just runs top to bottom.

Import the collection + environment into Postman, pick the **Restful-Booker (public)** environment, and run the folder.

Headless with Newman:

```bash
npm install
npm test
```

CI runs Newman on each push; it fails the build if any assertion fails.
