# Student setup

Claude Code instructions for your Rails project (`CLAUDE.md` and the `.claude/` folder).

## Add them to your project

1. Create your app with the Le Wagon template, as usual, and go into its folder:

   ```bash
   cd my_app
   ```

2. Copy and paste this command (don't type it by hand):

   ```bash
   curl -fsSL https://github.com/Anubliss-0/Student-setup/archive/refs/heads/main.tar.gz | tar -xzf - --strip-components=1 Student-setup-main/CLAUDE.md Student-setup-main/.claude
   ```

3. Check that it worked:

   ```bash
   [ -f CLAUDE.md ] && [ -f .claude/settings.json ] && [ -d .claude/rules ] && echo "OK: Claude files are installed" || echo "ERROR: Claude files are missing. Are you in your project folder?"
   ```

   You should see `OK: Claude files are installed`.

4. Commit and push:

   ```bash
   git add .
   git commit -m "Add Claude instructions"
   git push
   ```

5. Start Claude. If it was already open, restart it so it reads the new `CLAUDE.md`.

In a group project, only the person who created the app does this. Your teammates get the files when they clone the repo.
