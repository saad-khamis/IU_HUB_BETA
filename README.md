# IU_HUB: University Student Portal (beta)

A redesign of Innovation University's student information system, made by one of its students. It is an independent project, not the university's official portal.

This is the front end only. It runs on demo data and has no back end yet.

![IU_HUB dashboard with CGPA progress, grade distribution and registered courses](docs/dashboard.png)

## What works

- **Dashboard:** CGPA progress chart, grade distribution, registered courses and an academic summary
- **Registration:** add and drop courses, with a limit of 18 credit hours
- **Payments:** outstanding fees, payment history and a demo payment
- **Courses and profile** pages
- **Search** across pages and courses
- **Light and dark themes**, remembered between visits

## Not finished yet

- There is no back end. The data lives in `src/data`, and course or payment changes are lost when you refresh.
- Sign-in is a demo with one fixed account, shown on the login page.
- The notifications and lectures pages are in `src/pages`, but they are not linked yet.

## Run it

```bash
npm install
npm run dev
```

Open the address Vite prints, then sign in with the demo account shown on the login page.

## Built with

React 19, Vite, React Router, Tailwind CSS, Recharts and Lucide icons.

---

Designed and built by [Saad Khamis](https://saad-khamis.github.io).
