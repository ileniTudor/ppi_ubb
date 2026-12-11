# Academic Year 2026-2027
## Syllabus
*To be published.*

## Course Rules & Assessment
###  Grading Formula
The final grade is calculated based on two main components:
> **Final Grade** = **40%** (Milestones) + **60%** (Demo Day)
---
### How We Build
Every team builds **one AI-centred product** during the semester, adding one layer in each technical lab.
Each layer follows the same loop:

> **Specify** what it should do → **Build** it with AI → **Verify** that it does it

### Milestone Guidelines
* **Submission:** Each milestone is delivered in your **team's GitHub repository** (no MS Teams upload).
    * The repository is checked at the deadline.
* **Late Policy:**
    * ⚠️ **Penalty:** There is a **-2 points** penalty from the milestone grade for every **2 weeks of delay**.

### Participation Requirements
* **Labs:** Maximum **2 absences**.
* **Challenge Owner Meetings:** Teams are required to participate in meetings with the challenge owner to ensure project alignment.
* **Demo Day (Week 14):**
    * ❗ Participation is **mandatory** for **all** team members.

### Demo Day Criteria: Tech
**1. MVP: the core features work**
The product shows the work of 7 labs. It is not a mock-up or a slide.
* The main flow from your `SPECS.md` works from start to end, with the AI inside it.
* The AI has visible states: waiting, result, error.
* What the user does is saved, for example a history, a report or an export.

**2. Innovation**
What your product does that a plain chatbot or a generic tool cannot.
* The AI is at the core of the product, not added on top.
* You did something beyond a simple API call, for example:
    * your own data through RAG;
    * a model you fine-tuned or trained;
    * a model picked and tested for your task;
    * a smart way to combine models.
* You show that it works with numbers from your `evals/`: the real model compared with the mock or with the old way, with the metric and the data named.
* Bonus: a design idea that helps the user trust or check the AI, such as explanations, letting an expert correct the result, or a confidence score.

**3. Deploy**
The product runs outside your laptop. At least one of:
* the app is reachable at a public URL, for example on the faculty server at `scs.ubbcluj.ro/aiinference/N/`;
* the database is in the cloud;
* the model is deployed by hand on a server (faculty CPU server, LLMHub, or similar).

No API keys in the frontend or in git.

**4. Presentation**
* You talk to the audience; you don't read from the slides.
* It is catchy: a story, a strong start, a clear ending.
* Every number has a source and a metric.
* You stay within your time.

**5. Demo: the app runs without bugs**
* The live demo runs on the day with no crashes, no frozen screens and no errors you have to explain away.
* The AI answers within a time the audience can wait for.

**6. Prepared usage scenarios**
* 2–3 usage scenarios, prepared and rehearsed before you go on stage.
* You don't spend time on login: say it exists and start already signed in.
* The data is already loaded and ready to run. Don't type long patient, client or user records live.
* Fictitious data only, no real patient data.

## Attendance & Milestones
Your lab attendance and milestone status are in the shared (read-only) catalog:
* [**PPI attendance 2026-2027 (export)**](https://ubbcluj.sharepoint.com/:x:/s/ProiectareaProduselorInovative2026-2027/cQrlAhAqF2nGRbMtHZiNdm_EEgUBb2nDeuku7PJ5f3CV6E5pqA)

Find your row by your name. `1` = present, `0` = absent, `M` = excused. If something is wrong, tell the professor on MS Teams.

## Labs Tech

1.  **Lab 1:** [Innovation & Agile: How Teams Build Products](./labs/sem1-tech-intro-agile.pdf)
2.  **Lab 2:** [Innovation in UX/UI](./labs/sem2-tech-ux.pdf)
3.  **Lab 3:** [From prompt to model: AI in your product](./labs/sem3-ai1.pdf)
4.  **Lab 4:** [Your model, live: AI demo](./labs/sem4-ai-demo.pdf)
5.  **Lab 5:** [Teach the model new habits: fine-tuning](./labs/sem5-finetune.pdf)
6.  **Lab 6:** [How to pitch](./labs/sem6-how-to-pitch.pdf)

## AI Models for Your Product
The faculty hosts open AI models you can call from your app through OpenAI-compatible endpoints:
* [**LLMHub (GPU, no VPN needed)**](./llmhub.md): the faculty AI platform, with sign-in through your institutional Microsoft account (2 models for now, one of them accepts images)
* [**Faculty deploy server (CPU) and ready-to-use CPU models (through the faculty VPN)**](./ai-server.md): how to deploy your app at `https://www.scs.ubbcluj.ro/aiinference/N/`, and gpt-oss-20b with a team API key
* [**Faculty GPU servers for training (MLHub)**](./gpu-training.md): train or fine-tune your model on a faculty GPU, then take the model to your app (not for deploy)

## Kiro for Students (1,000 free credits per month)
UBB is part of **Kiro for Students**: an AI coding assistant (IDE and agent) with **1,000 credits per month** for every student.

**Setup:**
1. Go to [aws.amazon.com/builder](https://aws.amazon.com/builder/) and create an **AWS Builder ID** with your **`<your_email>@stud.ubbcluj.ro`** address.
2. Open [kiro.dev/students](https://kiro.dev/students/).
3. Sign up to Kiro with the **AWS Builder ID** option. If you registered in step 1, it should log you in automatically.
4. Go to **Settings**: a pop-up should say that you are eligible for 1,000 credits.
5. Click **I'm a student** and follow the steps to register.

> Tip: start in Kiro's **spec mode** and give it your `SPECS.md`. Check the requirements, design and tasks it writes before you let it code.

## Proposed Challenges
For this year's challenges, please view the detailed list here:
* [Go to Challenges](./challenges.md)

## Teams & Classroom
Each team works in **one shared GitHub repository**, created through Classroom 50. All milestones are delivered there.

**Create your team repository:**
1. Open the assignment link: [**PPI team repository on Classroom 50**](https://classroom50.org/LauraDiosan-CS/mirpr-2026-2027/assignments/ppi/accept) and click **Sign in with GitHub**.
2. **One** team member creates the group: under **Group name**, type **`Echipa X`**, where **X** is your team number from the team sign-up spreadsheet (e.g. `Echipa 7`), then click **Create group**.
3. The other members open the same link, find **Echipa X** under **Join a group** and click **Ask to join**. The member who created the group approves the requests (or adds teammates directly via **Manage my group**).

> If the page says **Not a member yet**, accept the GitHub invitation to the organization (check your email), then click **Check again**.
