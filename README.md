# CourseQueue (Edu Dashboard)

A course registration dashboard with an AI assistant that helps students choose classes and build a semester schedule without conflicts. Students search the catalog, add course sections to a draft schedule shown on a weekly calendar, and ask the assistant about courses, time conflicts, or what to take next.

Built in 2023 with Remix, Prisma, MySQL, and the OpenAI API.

![Registration view: course catalog, weekly schedule, and the AI assistant](docs/screenshots/registration-chatbot.png)

> **Status:** The live demo is offline. It used PlanetScale for its MySQL database, and PlanetScale ended its free tier in 2024. The code runs against any MySQL database; see [Running it locally](#running-it-locally).

## Features

- **Course catalog with search.** Search courses by title, with each result showing its course code and subject.
- **Course pages with sections.** Each course lists its sections with instructor, meeting days, times, and seats taken out of capacity.
- **Draft schedule on a weekly calendar.** Sections a student picks appear on a Monday–Friday calendar as drafts. The student can remove them before pressing **Register** to enroll in all of them at once.
- **Conflict checking on the server.** Adding a section is rejected if the student is already in that course or if its days and times overlap a class they already have. The reason is shown in a toast message.
- **AI course assistant.** A chat panel answers questions about courses and the student's schedule (see below).
- **Dashboard.** Shows the student's registered classes on the weekly calendar.
- **Demo reset.** One button on the home page clears the demo student's enrollments.

## How the AI assistant works

The assistant runs in a Remix action (`app/routes/chatbot.tsx`). On each question, the server:

1. Loads the student's current draft schedule and the full course catalog, with sections, instructors, and meeting times.
2. Puts both into the system prompt with rules: answer questions about the courses offered, **always check for time conflicts** with the student's schedule, reply in Markdown, and stay on topic. The assistant can't register students itself.
3. Sends the system prompt, the conversation so far, and the new question to a **fine-tuned GPT-3.5 Turbo model**, trained on example conversations to improve its advice on courses.

The reply is rendered as Markdown in the chat panel. The client side is a small hook (`app/utils/chatbot.hook.ts`) built on Remix's `useFetcher`, so the conversation updates without a page reload.

![Course page with sections, instructors, meeting days, and enrollment counts](docs/screenshots/course-sections.png)

## Stack

- **Remix 2** for server-rendered routes, with loaders and actions for data and forms
- **TypeScript** and **React 18**
- **Prisma** ORM on **MySQL** (originally hosted on PlanetScale)
- **OpenAI API** with a fine-tuned `gpt-3.5-turbo` model
- **Tailwind CSS**, Headless UI, and Radix UI, with light and dark themes that follow the system setting
- `react-hot-toast` with flash messages from a cookie session

## Data model

Defined in `prisma/schema.prisma`:

- **Subject** → **Course** → **CourseSection** (instructor, start and end time, capacity) → **CourseSectionDay**
- **Student** → **Enrollment** (course and section, status `DRAFT` or `ENROLLED`)
- **Teacher** → **CourseSection**

## Running it locally

You need Node 18+, a MySQL database, and an OpenAI API key.

```sh
npm install
```

Create a `.env` file:

```sh
DATABASE_URL="mysql://user:password@localhost:3306/edu_dashboard"
OPENAI_API_KEY="sk-..."
```

Create the tables, then start the dev server:

```sh
npx prisma db push
npm run dev
```

Notes:

- The app is a single-student demo; it always acts as student `1`. Add a student, subjects, courses, sections, and teachers to the database before using it. `prisma/seed.js` predates the current schema and needs updating before it will run.
- The fine-tuned model ID in `app/routes/chatbot.tsx` belongs to the original OpenAI account. To run the assistant on another account, change it to a base model such as `gpt-4o-mini`.

For production, `npm run build` generates the Prisma client and builds the app, and `npm start` serves it.

## Project layout

```
app/
  routes/        home, dashboard, registration, course pages, chatbot action
  components/    week calendar, course cards, chat UI
  data/          Prisma queries for courses, enrollments, students
  utils/         Prisma client, chatbot hook, calendar helpers, flash messages
prisma/          schema and seed script
```
