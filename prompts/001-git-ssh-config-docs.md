<objective>
Create a comprehensive technical reference guide (README.md) that documents a multi-account Git and SSH configuration setup. This setup enables using separate GitHub accounts for personal and work projects, with automatic configuration switching based on directory location.

The documentation should serve as a complete reference for understanding how the configuration works and for reproducing the setup on new machines.
</objective>

<context>
You are creating documentation for a Git multi-account configuration system. The user has:

1. **SSH Configuration** (`~/.ssh/config`):
   - Personal account: Host alias `github.helladarion` using key `~/.ssh/id_ed25519-rafa`
   - Work account: Host alias `github.rdprog` using key `~/.ssh/id_ed25519`
   - Both point to `github.com` with `IdentitiesOnly yes`

2. **Git Configuration** (`~/.gitconfig`):
   - Uses `includeIf` directives to conditionally load configs based on directory
   - Personal projects: `~/Nextcloud/mac/projects/` → `~/Nextcloud/mac/projects/.gitconfig`
   - Work projects: `~/Documents/work/` → `~/Documents/work/.gitconfig`
   - Password store: `~/.password-store/` → personal config
   - Global excludes file and default branch set to `main`

3. **Directory-specific Git configs**:
   - Personal: User `helladarion`, email `helladarion@gmail.com`
   - Work: User `rdprog`, email `rrogerio@e-xact.com`, plus Git LFS filter and custom aliases

4. **Git Remote Usage**:
   - Example: `git remote set-url origin git@github.helladarion:helladarion/repo.git`
   - The SSH host alias determines which key is used

Reference the existing @PROMPT.txt for the exact configuration details.
</context>

<requirements>
Create a technical reference README.md that includes:

1. **Overview section**: Brief explanation of what this configuration achieves

2. **SSH Configuration section**:
   - Explain the purpose of SSH host aliases
   - Show the complete `~/.ssh/config` entries with annotations
   - Explain each directive (Hostname, User, IdentityFile, IdentitiesOnly)

3. **Git Configuration section**:
   - Explain the `includeIf` pattern matching mechanism
   - Show the main `~/.gitconfig` with line-by-line explanations
   - Show each directory-specific `.gitconfig` file
   - Explain how the conditional inclusion works

4. **Git Remote Setup section**:
   - Explain how to set remotes using SSH aliases
   - Provide examples for both personal and work repos
   - Show the complete workflow: `git remote add`, `git branch -M`, `git push`

5. **How It Works section**:
   - Describe the flow: directory → gitconfig → SSH alias → SSH key
   - Include a decision tree or flow diagram in text/ASCII format

6. **Quick Reference section**:
   - Summary of all paths, emails, usernames, and aliases
   - Template commands for quick copy-paste

7. **Verification section**:
   - Commands to verify the setup works (testing SSH, checking git config)

Use proper Markdown formatting with:
- Code blocks with syntax highlighting (bash, ini)
- Section headers (##, ###)
- Bullet points and numbered lists where appropriate
- Inline code for commands and paths
- Clear separation between sections
</requirements>

<implementation>
- Write clear, technical explanations suitable for future reference
- Include the exact configuration from @PROMPT.txt
- Add brief annotations where helpful, but keep it concise
- Do not include installation/automation scripts (per user's "reference guide" choice)
- Focus on accuracy and completeness over tutorial-style hand-holding
- Use relative paths for any files created: `./README.md`
</implementation>

<output>
Create the following file:
- `./README.md` - Complete technical reference documentation
</output>

<verification>
After creating the README, verify:
- All configuration details from @PROMPT.txt are accurately included
- SSH aliases and paths match exactly
- Email addresses and usernames are correct
- All sections are present and complete
- Markdown formatting renders properly
- Code examples are syntactically correct
</verification>

<success_criteria>
- README.md is created in the project root
- Documentation fully explains the multi-account setup
- All configuration values are accurate
- The document serves as a complete reference for reproducing the setup
- Technical tone is maintained throughout
- Formatting is clean and professional
</success_criteria>
