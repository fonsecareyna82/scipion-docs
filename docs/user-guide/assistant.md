# AI Assistant

The help chat can answer with an AI model that reads your projects. You ask in your own words, and it looks at your protocols, parameters, outputs and logs to answer: why a protocol failed, what a run produced, which protocol or parameter to use next.

It can also **propose actions**, such as relaunching a protocol with more threads or making a subset. Each proposal comes as a card, and nothing happens until you press **Apply**.

!!! note "Off by default"
    Until an administrator sets it up and turns it on, nothing is sent to any model and the chat button does not appear.

---

## Turning it on (administrators)

Go to **Settings → Assistant**.

1. **Answer with AI**: turn it on.
2. **Provider**: who runs the model.
    - **OpenAI (ChatGPT)**, **Google (Gemini)**, **Mistral** or **Anthropic (Claude)**: a company's model, reached over the internet with an API key.
    - **Local or compatible model**: a model your centre runs on its own server. Write its **Address** (for example `http://gpu-server:11434/v1`). Nothing leaves the centre.
3. **Key**: the provider's API key. It is stored encrypted on the server and never shown again, not even to administrators.
4. **Model**: load the models the key can use and pick one, or write its name.
5. **Try it**: asks the model one short question with these settings before you save them.

### Who can use it

Only people whose role has the permission **Ask the AI assistant** (Settings → Roles). Administrators always have it.

### What it may do

- **Only read and answer**: it reads and explains, nothing more.
- **Also propose actions, which the person confirms**: it can offer cards to act on the project (see below).

Extra options, all off by default:

- **Propose deleting protocols.** Deleting cannot be undone, so the card lists everything that would be lost, and the person must type the protocol's number to confirm. It never deletes projects, running protocols, or protocols whose depending protocols have results.
- **Explain failed protocols.** When a protocol fails, the explanation (likely cause and what to change) is added to the failure notice. This costs one question to the model per failure.
- **Summarize finished sessions.** When an acquisition session ends, its notice gets a summary of how much was acquired, how CTF, drift, dose and picking look, and what to watch. The model gets only figures, never people's names.

### Limits and cost

**Questions per person and day** caps how much each person can ask (50 by default; 0 or empty means no limit, for a model your centre runs). The panel also shows the questions asked today and in the last 30 days.

- With a **paid** provider, each question costs money. Small, fast models cost very little.
- With a **free tier** (for example, a Gemini key without billing), there is no cost, but everyone shares the key's own limit per minute and per day. When it runs out, the assistant answers with a quota error until the quota resets. The limit is per provider project, not per key: several keys in the same project share it.

!!! warning "Free tiers and your data"
    On free tiers, some providers may use what is sent to them to improve their products. For real user data, prefer a paid plan or a local model.

---

## Using it

Open the chat from the help button. Inside a project, the assistant works on **that project**. To work on another one, name it in your question ("in project 3, …"). Outside a project, say which project you mean.

It always acts with **your** permissions, never more. It sees only what you can see.

### What you can ask

Some examples:

- "Why did protocol 124 fail?"
- "Compare protocol 111 with 137."
- "What resolution did the last refinement reach?"
- "Which protocol should I run after the 2D classification?"
- "How busy are the machines? Which GPUs are free?"

### Actions it can propose

When proposing is on, the answer may include cards such as:

- relaunch or continue a protocol, with other threads, MPI processes, GPUs or in a queue;
- copy a protocol with other parameters, or stop one;
- open the form of the next step, already linked to the right input;
- make a subset (for example, "the first 200 particles sorted by score");
- join several outputs into one;
- import data into an existing project;
- tag, rename or schedule protocols;
- get a message when a protocol ends;
- clean the temporary files of finished protocols;
- mark an output as a **final result**, and get a report and the workflow file that led to it;
- run a **custom operation**: a short script for something no protocol does, for example making a circular mask.

When the assistant needs you to choose (which output, which option), it shows the choices as buttons.

Nothing runs until you press **Apply** on the card.

### What it never does

It never deletes projects, changes a protocol's inputs, touches users, roles or settings, or runs commands on the server. It has no tools for those, so nothing it reads can make it do them.

Custom operations are the only scripts it writes. The script is checked before it runs and runs as a normal protocol in your project, with its log like any other. Where the server allows it, the script runs in an isolated sandbox that can only touch its own folder. Machines without it run the script without the sandbox, and the protocol's log says so.

---

## Troubleshooting

| What you see | What it means |
|---|---|
| No chat button | The assistant is off, not set up, or your role lacks the permission. Ask an administrator. |
| A quota or limit error | The provider's quota (free tier) or your daily question limit is used up. Try again later or the next day. |
| "The model gave no answer" | The model replied with nothing. Ask again, or try a larger model. |
| It looks at the wrong project | Name the project in your question. |
