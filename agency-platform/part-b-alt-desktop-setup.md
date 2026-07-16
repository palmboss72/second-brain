# Agency Platform — Part B-ALT: Local desktop setup (Windows)

> Runbook v2 desktop track: replaces Parts B and C entirely, rejoins the shared
> sequence at D2. These steps run on the local Windows machine with the Claude
> desktop app. Captured 2026-07-16 from planning chat.

1. Open File Explorer. Go to your home folder (the one with your username). Right-click → New → Folder → name it `agency-platform`.
2. Open that folder, create another folder inside it named `docs`.
3. Download the four spec files from the planning chat (mvp-spec, data-model, architecture, build-plan) and move them into that `docs` folder.
4. Open the Claude desktop app → start a new Claude Code session → when it asks where to work, pick the option meaning on this computer / local folder (not cloud) → in the file picker, select your `agency-platform` folder.
5. Paste this as your first message in that session:

   ```
   Create a file named CLAUDE.md in this folder. I will paste its contents next.
   Then: initialize this folder as a git repository, and walk me through
   connecting it to a new PRIVATE GitHub repository named agency-platform under
   my account — including any sign-in steps — then push everything. I am not
   experienced with git, so give me one step at a time and wait for me to
   confirm each.
   ```

6. When it asks for the CLAUDE.md contents, paste the block from Part C4 of the runbook file.
7. Follow its one-at-a-time GitHub connection steps. When it confirms the push succeeded, you've completed everything Parts B–C were for.
8. Continue with the runbook at D2 — the two kickoff prompts — exactly as written. D3 onward applies unchanged.

**If the GitHub repo already exists** (created during an earlier attempt): tell Claude in step 5 "the GitHub repo agency-platform already exists and is empty — connect to it instead of creating one," and it will adjust.
