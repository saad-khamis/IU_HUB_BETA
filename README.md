# IU_HUB

A proposed redesign of the student portal at Innovation University. This is a personal student project, not the official portal, and all the data in it is made up.

![IU_HUB dashboard](docs/dashboard.png)

## What a student can do

- **Dashboard:** see the CGPA trend, grade distribution, registered hours and fees in one place
- **Courses and registration:** add and drop courses, up to 18 credit hours
- **Payments:** see what is paid and what is still due
- **Profile:** view academic and personal details
- **Search and dark mode:** find a page or course quickly, and switch between light and dark

![Course registration](docs/registration.png)

## How it is built

- React 19 with React Router, built with Vite
- Tailwind CSS for styling and Recharts for the charts
- Every page gets its data from one file, `src/data/api.js`. It returns demo data today, so a real back end can replace it with few changes to the pages.

```
src/
  pages/        one file per page
  components/   layout and shared UI parts
  data/         demo data and the functions that serve it
  auth/         demo sign-in
  config/       page routes and menu
```

## Run it

You need Node.js 20.19 or newer.

```bash
npm install
npm run dev
```

Open the address that Vite prints, then sign in with the demo account: username `saad`, password `1234`.

## Status

This is a front-end beta. The sign-in is for the demo only, and changes are lost when the page reloads. The next step is a back end with real accounts.

## Author

Saad Khamis: [portfolio](https://saad-khamis.github.io), [LinkedIn](https://www.linkedin.com/in/saad-khamis)
