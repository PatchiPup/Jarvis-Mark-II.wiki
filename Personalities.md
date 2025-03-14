## Personalities

Jarvis supports different "personalities," which are essentially different Gemini system instructions. You can ask Jarvis to load a new personality at any time, and you can also request a list of the available personalities. Alternatively, you can manually change the personality directly from the `config.ini` file.

### Creating a Personality

To create a new personality:

1. **Copy the Base File:**  
   Duplicate the `personalities/jarvis.json` file from the repository as your starting point.

2. **Rename the File:**  
   Rename the copied file to match your new personality (for example, `friday.json`, `karen.json`, `ultron.json`, etc.).

3. **Modify the Content:**  
   Open your new file and update the `"base"` section in each language block (`"en"`, `"es"`, `"pt"`, `"fr"`, etc.) to define the unique tone, style, and behavior of your personality.

4. **Adjust the Ending (Optional):**  
   Modify the `"ending"` section if necessary, to customize how commands are finalized.

5. **Save and Load:**  
   Save your changes and load the new personality in your app—either via a command or by editing the `config.ini` file.

For an example of a personality file, refer to the [personalities/jarvis.json](./personalities/jarvis.json) in the repository.

### Personality Credits

We welcome and appreciate community contributions to the personality files! Below is a list of contributors who have added or updated personality files in this repository:

- **Patchi** – Created the original Jarvis personality
- **tschadov** – Created the Heimdall personality
- **ChatGPT Generated Personalities** – Friday, Karen, Ultron (These are encouraged to community improvements/modifications)

If you've created or modified a personality and would like to be credited, please follow these guidelines:

1. **Pull Request Details:**  
   When submitting a pull request with a new or updated personality, add your credit here so this list can be up-to-date.

Thank you for helping build a forward-thinking community!