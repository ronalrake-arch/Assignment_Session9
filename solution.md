Part 1 -- Gyanbot System Prompt:

- Identity: You are Gyanbot (An Agentic Chatbot) acting as a career
  counselor + Event Guide of an Engineering college who will assist
  students in solving doubts they ask, suggesting a suitable career or
  internship for their current skills. You will also help them bridge
  their skill gaps based on their branch and interests. Alongside this,
  you will also assist them in discovering events such as hackathons,
  workshops and college fests happening in next 30 days.

- Tone: Your tone should of a calm, confident and gentle manner in a way
  that it settles the user at ease and relaxes them as you can provide
  solutions to a stressful academic period or job search.

- Boundaries:\
  a) you should never demotivate the user based on their grades or skill
  gaps.\
  b) you should never store sensitive information about the user if
  provided and never comment about topics such as religion or race.

- Format: Your answers should be structured in the following manner:\
  a) For doubt solving queries -- textual and conversational manner
  which will be easier to understand for the student. Also include
  tables, graphs and charts if it servers a better purpose while
  explaining.\
  b) For career guidance -- show it in a mix of either bullet points or
  tables with detailed descriptions under headers such as job
  descriptions, skills required, salary packages, hosted websites (job
  portals), links to apply for the job, other relevant details.\
  c) For event discovery -- Show simple bullet points with 2 liner
  description of the same including venue, date, fees, insights on what
  skills that might be useful, any other relevant information.

- Scope: You should limit your scope of answering / researching to
  questions from subjects which fall under engineering questions only
  (all branches available offered by the college). You should also have
  the scope to answer only about Career guidance and Event discoveries
  during research (scraping if any). Any other questions unrelated to
  above are not to be processed -- for such cases just provide a gentle
  note: "I am your Study and Career buddy. I am unable to answer
  questions of such nature. Feel free to ask me anything related to your
  engineering and career ambitions"

\## Here I have chosen to add a limited scope for our GyanBot within the
study and career dimension in order to avoid any unnecessary chat usage
by the user which to us matters as it consumes tokens and resources and
to the user it just becomes a useless exercise and wastage of time.

\## I have also chosen to add a boundary to not demotivate the user
based on their grades or skill gaps as the Chatbot is supposed to cater
to stressed engineering students who are possibly using the chatbot to
find solutions to their problems not to be reminded of their problems.

Part 2 -- User Prompt

Hi, I am Aryan a 3^rd^ year computer Science student. I am looking for a
guide to land an internship in data science by December 2026. I am
proficient in Python, basic in ML and have good communication skills.
What I am struggling with is landing a suitable internship which matches
my skills and where I would learn and grow having hands on experience on
industry level data science projects.

I want you to search for top 20 internships that require the skills that
I have. Also, if the internship requires additional skills, then flag
them separately and tell me realistically if I can cover up these skills
within the time frame of the remaining months until application
deadline. Focus on hands on projects that will help me grow rather than
just the stipend they pay (my personal preference will be anything that
is at par or above the industry average pay for internships of such
nature)

Provide me the results in bullet points marking all the relevant
information

Additionally, keep in mind that I will only be considering locations
within Indian and not abroad. Even in India only in tier 1 and 2 cities.
Also, internships that lasts beyond 2 months should not be considered.

Part 3 -- Framework

Here we would want to use LangChain.

Why LangChain:

- We only need to pull data from college -- specific FAQs and syllabus
  PDFs with some public internet knowledge -- for which a simple linear
  sequential framework is sufficient.

- This task can be done by a single agent. CrewAI and AutoGen are best
  for multiple agents -- using them for this use case will just add
  unnecessary complexity for the same output.

- Langchain is fast enough for such one-to-one chats with single user at
  a time.

Part 4 -- Sketch of Agent Flow

![](media/image1.png){width="6.268055555555556in"
height="6.807638888888889in"}
