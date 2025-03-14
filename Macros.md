## Macros

Jarvis allows you to automate complex tasks by creating macros—sequences of multiple actions executed in order. You can quickly create macros through simple voice commands. For example:

> "Jarvis, create a new macro to initiate flight for 3 seconds, then stop flying, wait 1 second, fire 5 shots, and save it as fly and shoot."

Jarvis supports using any existing commands within macros. Adding brief delays (e.g., a 1-second wait) between actions can greatly improve macro reliability. Without appropriate delays, certain actions may overlap or fail to execute correctly. In the above example, firing immediately after stopping flight might result in the first shot failing because the action to stop flying hasn't fully completed yet.

### Manually Creating Macros

Alternatively, you can manually create macros by adding a new JSON file within the `macros` folder. Use hyphens (`-`) or underscores (`_`) instead of spaces for file names. For instance, a macro named `fly-and-shoot.json` would contain:

```json
{
  "name": "fly-and-shoot",
  "commands": ["prs(shift)", "dly(3)", "prs(shift)", "dly(1)", "fre(5)"]
}
```