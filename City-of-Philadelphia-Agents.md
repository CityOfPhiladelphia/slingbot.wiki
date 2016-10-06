# (Scenario) Feedback to Slack

<img width="394" alt="screen shot 2016-10-06 at 5 22 03 pm" src="https://cloud.githubusercontent.com/assets/2152151/19171214/9d48120a-8be9-11e6-8ec1-edbf8ec0b2bd.png">

## Agents

### 1. Feedback from JotForm

### 2. Fix Encoded Fields from Jotform

### 3. Sanitize Feedback from JotForm

Replace personally identifiable information in feedback submissions from JotForm with asterisks.

### 4. Route Feedback
  - 4a. Route `property` feedback to `#property` channel
  - 4b. Route all other feedback to `#general` channel

### 5. Send Feedback to Slack
  - 5a. Property Feedback -> `#property`
  - 5b. General Feedback -> `#general`

---

**Note:** Any time you edit this agent in any way, you'll have to reformat the newlines in the JavaScript code.

  1. Edit the slack agent and scroll down to the *Options* box
  2. Click the *Toggle View* link
  3. In the `"message"` value, make sure there's a `\n` anywhere a newline belongs (not a `\\n`, not a `/n`)
  4. Save the agent

**TODO: Add an Huginn issue about escape characters being changed.**
