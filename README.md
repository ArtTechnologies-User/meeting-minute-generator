# meeting-minute-generator
## Inspiration
The idea for the Meeting Minute Generator came from my professional experience and daily workflow. As someone who works in tech and productivity, I’ve often seen how meetings consume valuable time yet end without clear documentation. Inconsistent notes lead to confusion, missed responsibilities, and wasted effort.

I wanted to solve this problem by building a tool that ensures every meeting produces structured, actionable minutes. The hackathon gave me the perfect opportunity to experiment with AI models I’ve been using recently — GPT‑4o‑mini and GPT‑3.5‑turbo — and apply them to a real-world challenge.

Through this project, I learned how to integrate AI into Node.js applications, manage environment variables securely, and handle quota limitations gracefully. The process wasn’t without challenges — debugging .env setup, handling API errors, and designing fallback logic tested my problem-solving skills. But overcoming these hurdles reinforced my belief that AI can transform everyday workflows.

This project is inspired by the need for clarity and accountability in team collaboration. My goal is to make meetings more productive by letting AI handle the documentation, so people can focus on decisions and outcomes.

## What it does
The Meeting Minute Generator automatically transforms meeting transcripts into clear, structured minutes. It identifies key discussion points, decisions made, and action items, then organizes them into a concise format that teams can share immediately after a meeting.

Instead of spending time manually writing notes, the tool uses AI models (GPT‑4o‑mini and GPT‑3.5‑turbo) to process raw text and generate professional‑quality minutes. The output includes:

- Agenda recap: what was discussed.

- Key decisions: outcomes agreed upon.

- Action items: tasks assigned with responsibilities.

- Follow‑ups: items to revisit in future meetings.

To ensure the prototype runs smoothly even without credits, I implemented a demo fallback that produces structured meeting minutes when the API call isn’t available. This allowed me to showcase the workflow end‑to‑end while keeping the GPT‑5.6 integration intact for future use.

## How we built it
The Meeting Minute Generator was designed with a strong emphasis on simplicity, reliability, and real-world usability. I chose Node.js as the backend framework to manage the application logic and handle API requests. To keep sensitive information like API keys safe, I used the dotenv library for secure management of environment variables.

For the AI component, I integrated OpenAI’s GPT‑4o‑mini and GPT‑3.5‑turbo models. The GPT‑4o‑mini was perfect for lighter tasks, while GPT‑3.5‑turbo acted as a backup when we hit quota limits. This dual-model approach allowed me to create error-handling logic that kept the app running smoothly, even when faced with constraints.

The workflow is pretty straightforward:

1. Input a meeting transcript or notes.
2. The backend sends the text to the OpenAI API.
3. The model processes the content and generates structured minutes.
4. The output is neatly organized into agenda items, key decisions, action items, and follow-ups.

To ensure seamless development and demo capabilities, even when credits were low, I implemented mock/demo responses. This fallback logic enabled me to keep building, testing, and showcasing the user experience without any hiccups, while still preserving the real GPT‑5.6 integration for future use.

In summary, this project beautifully blends AI-driven natural language processing with solid backend engineering to create a tool that enhances meeting productivity and accountability.

## Challenges we ran into
One of the toughest challenges I faced was getting the API credentials right. Setting up the .env file and making sure the application could securely access the OpenAI API key required some serious debugging.

Another obstacle was managing quota limitations. While developing, I frequently hit usage caps on both GPT‑4o‑mini and GPT‑3.5‑turbo. To keep things moving forward, I created fallback logic and implemented mock responses, allowing the app to be tested and demoed without any crashes.

Finding the right balance between clarity and brevity in the generated minutes was also tricky. The early outputs were either too wordy or overlooked key details. By iterating on prompt design and experimenting with different models, I was able to refine the structure into something truly useful for real teams.

Lastly, integrating error handling into the Node.js backend was quite the learning experience. I needed to ensure the app wouldn’t break when the API threw errors, but instead would respond gracefully with alternatives, maintaining reliability even when faced with constraints.

## Accomplishments that we're proud of
I successfully created a working prototype of the Meeting Minute Generator, seamlessly integrating it with OpenAI’s conversational models.

I tackled some technical challenges, particularly with setting up the environment and managing API keys, ensuring everything was secure and reliable.

I now designed fallback logic and mock responses, allowing the app to stay functional even when we hit quota limits — a clever workaround that kept our development on track despite constraints.

I honed my prompt engineering skills to generate concise, structured minutes that clearly outline the agenda, decisions made, and action items.

I learned to handle errors gracefully in Node.js, which made the application more robust and user-friendly.

I successfully built a project that directly addresses a common workplace issue: transforming chaotic meetings into actionable documentation.

## What we learned
Working on the Meeting Minute Generator was a fantastic learning experience about developing AI-powered applications under real-world constraints. I discovered how to effectively manage environment variables and API keys using .env files, which is essential for maintaining security and reliability.

I also gained valuable experience in managing API quota limits and designing fallback logic. This involved creating mock responses so we could continue testing and demonstrating the app, even when usage was limited.

Another significant takeaway was mastering prompt engineering — refining my interactions with AI models to yield concise, structured outputs instead of overly detailed or incomplete notes.

On the backend, I improved my skills in Node.js error handling, ensuring the app can respond smoothly when the API encounters issues.

Most importantly, I learned how to identify a real workplace challenge (like messy meetings and inadequate documentation) and turn it into a practical AI solution that boosts productivity and accountability.

## What's next for Meeting Minute Generator
The Meeting Minute Generator is just the starting point. Looking ahead, I have some exciting plans to expand the project in a few key ways:

1. Real-time integration: Imagine generating minutes live during meetings, so teams walk away with documentation right away.

2. Platform connections: I want to integrate with Zoom, Microsoft Teams, and Google Meet to automatically capture transcripts.

3. Collaboration tools: How about exporting minutes directly into Slack, Trello, or other project management platforms for smooth follow-up?

4. Multi-language support: This will enable teams from different regions to receive minutes in the language they prefer.

5. Advanced customization: Users will have the option to customize the format of minutes, whether they want an executive summary, detailed notes, or task-focused outlines.

The goal is to make meetings universally productive, ensuring that every conversation wraps up with clarity, accountability, and actionable outcomes.

## How Codex and GPT‑5.6 Accelerated Development

- **Codex CLI**: Used to scaffold the Node.js project quickly, generate boilerplate code, and handle repetitive tasks like `.env` setup and error handling. This saved hours of manual coding.  
- **GPT‑5.6**: Powered the natural language processing to transform raw transcripts into structured minutes. Its ability to identify agenda, blockers, and action items made the output far more useful than generic summaries.  
- **Key Decisions**:
  - Chose GPT‑4o‑mini for lightweight tasks and GPT‑3.5‑turbo as a fallback when quotas were hit.  
  - Designed a demo fallback mode so the app always produces output, even without API credits.  
  - Structured minutes into clear categories (Agenda, Updates, Blockers, Decisions, Action Items) to maximize usability.  



## 🔗 Try it out

### 1. Clone the repository
```bash
git clone https://github.com/ArtTechnologies-User/meeting-minute-generator
cd meeting-minute-generator
```


### 2. Install dependencies
```bash
npm install
```

### 3. Set up environment variables
Create a file named .env in the project root and add your OpenAI API key:
OPENAI_API_KEY=your_api_key_here

### 4. Run the app
```bash
npm start -- transcript.txt
```

