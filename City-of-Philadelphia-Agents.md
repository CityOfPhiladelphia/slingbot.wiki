## (Scenario) Feedback to Slack

### Feedback from JotForm

Part of the *Feedback to Slack* scenario

### Sanitize Feedback from JotForm

Replace personally identifiable information in feedback submissions from JotForm with asterisks.

Part of the *Feedback to Slack* scenario

### Feedback to Slack

Part of the *Feedback to Slack* scenario

Any time you edit this agent in any way, you'll have to reformat the newlines in the JavaScript code.

1. Edit the slack agent and scroll down to the *Options* box
2. Click the *Toggle View* link
3. In the `"message"` value, make sure there's a `\n` anywhere a newline belongs (not a `\\n`, not a `/n`)
4. Save the agent

**TODO: Add an Huginn issue about escape characters being changed.**
