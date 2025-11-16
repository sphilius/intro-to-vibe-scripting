# CLAUDE.md - AI Assistant Guide

**Repository:** intro-to-vibe-scripting
**Purpose:** Educational platform for "Vibe Scripting" - Python automation with UV and AI assistance
**Last Updated:** 2025-11-16

---

## Overview for AI Assistants

This document provides comprehensive guidance for AI assistants (like Claude, ChatGPT, etc.) working on this codebase. Follow these conventions, understand the structure, and maintain consistency with the project's philosophy.

### Project Philosophy: "Vibe Scripting"

**Core Concept:** Rapid Python automation through:
1. **Self-contained scripts** - All dependencies declared inline (PEP 723)
2. **AI-assisted generation** - Natural language → working code
3. **Immediate utility** - Scripts solve real problems without complex setup
4. **Educational focus** - Code should teach while it works

**Key Principle:** Every script should be runnable with a single command: `uv run script.py`

---

## Codebase Structure

### Directory Layout

```
intro-to-vibe-scripting/
│
├── assets/                          # Static resources and sample data
│   ├── financial-data.csv          # Sample stock data (30 days)
│   ├── trip-options.csv            # Sample trip planning data
│   ├── financial_report.pdf        # Example output (generated)
│   ├── stock_report.pptx           # Example output (generated)
│   ├── math_visualizations.png     # Example output (generated)
│   ├── nasa_*.jpg                  # NASA APOD images (examples)
│   ├── Halos_Around_the_Ring_Nebula.jpg  # Sample image
│   └── prompt_one_shot_uv_scripts.md     # AI prompt template
│
├── notebooks/                       # Educational Jupyter notebooks
│   ├── one-shot-scripting-with-uv-and-ai.ipynb   # Main tutorial (975 cells)
│   ├── one-shot-scripting-with-uv-and-ai.md      # Markdown version
│   ├── python-fundamentals-intro.ipynb           # Python basics (1003+ lines)
│   ├── data.csv                    # Practice data for tutorials
│   ├── people.csv                  # Practice data for tutorials
│   ├── my_trip_plan.csv           # Generated during tutorial
│   └── output.txt                  # Practice output file
│
├── scripts/                         # Example Python scripts
│   ├── ai_script_generator.py      # Voice-to-code demo (392 lines)
│   ├── dashboard_analytics.py      # Financial dashboard (55 lines)
│   ├── organize_downloads.py       # File organizer (91 lines)
│   ├── sample_script_nasa.py       # NASA image fetcher (77 lines)
│   ├── generated_script.py         # Enhanced NASA selector (304 lines)
│   ├── report_finances.py          # PDF generator (84 lines)
│   └── table_to_powerpoint.py      # CSV to PPT (85 lines)
│
├── .python-version                  # Python 3.13
├── pyproject.toml                   # UV project configuration
├── uv.lock                          # Dependency lockfile (1654 lines)
├── setup.sh                         # Linux/macOS setup script
├── setup.ps1                        # Windows PowerShell setup script
├── main.py                          # Simple hello world entry point
├── README.md                        # User-facing documentation
├── UPDATES.md                       # Project status report
└── CLAUDE.md                        # This file
```

---

## Technology Stack

### Core Technologies

**Python 3.13**
- Required minimum version
- Specified in `.python-version` and `pyproject.toml`
- Use modern Python features (3.13+)

**UV - Package Manager & Script Runner**
- Primary tool for dependency management
- Enables inline script dependencies (PEP 723)
- Commands:
  - `uv run <script>` - Run scripts with automatic dependency installation
  - `uv add <package>` - Add project dependency
  - `uv add --dev <package>` - Add development dependency
  - `uv init` - Initialize new project
  - `uv sync` - Sync dependencies from lockfile

**JupyterLab**
- Interactive notebook environment
- Used for educational content
- Launch with: `uv run jupyter lab`

### Key Dependencies

**AI Integration:**
- `anthropic>=0.52.2` - Claude AI API client
- `openai>=1.83.0` - OpenAI API (GPT, Whisper)

**Data Science:**
- `pandas>=2.2.3` - Data manipulation and analysis
- `numpy>=2.2.6` - Numerical computing
- `matplotlib>=3.10.3` - Data visualization

**Additional Libraries (used in scripts):**
- `dash`, `plotly` - Interactive dashboards
- `reportlab` - PDF generation
- `python-pptx` - PowerPoint generation
- `Pillow` (PIL) - Image processing
- `requests` - HTTP client
- `pyaudio` - Audio recording
- `rich` - Terminal formatting

---

## Development Workflows

### 1. Creating New Scripts

**Always follow UV one-shot script format (PEP 723):**

```python
#!/usr/bin/env python3
"""
Script Title - Brief Description
Usage: uv run script_name.py
"""
# /// script
# requires-python = ">=3.11"
# dependencies = [
#     "package1>=version",
#     "package2>=version",
# ]
# ///

import package1
import package2

def main():
    # Script logic here
    pass

if __name__ == "__main__":
    main()
```

**Required Elements:**
1. Shebang line: `#!/usr/bin/env python3`
2. Docstring with description and usage
3. PEP 723 inline metadata block
4. Proper imports
5. `main()` function
6. `if __name__ == "__main__":` guard

**Best Practices:**
- Specify minimum Python version (>=3.11 or >=3.13)
- Use version constraints for dependencies (>=x.y.z)
- Keep scripts focused on single tasks
- Add helpful docstrings and comments
- Include error handling
- Make scripts educational (comment the "why")

### 2. Running Scripts

**Single script execution:**
```bash
uv run scripts/script_name.py
```

**From within JupyterLab:**
```python
!uv run scripts/script_name.py
```

**Testing a script:**
```bash
# UV will automatically install dependencies first time
uv run --refresh scripts/script_name.py
```

### 3. Working with Notebooks

**Launch JupyterLab:**
```bash
uv run jupyter lab
```

**Notebook naming conventions:**
- Use descriptive, hyphenated names
- Include topic in filename
- Example: `python-fundamentals-intro.ipynb`

**Notebook structure:**
1. Title and overview in first markdown cell
2. Table of contents for long notebooks
3. Section headers using markdown cells
4. Code cells with explanatory comments
5. Output cells showing expected results
6. Practice exercises where appropriate

**When editing notebooks:**
- Keep educational flow logical
- Test all code cells before committing
- Include expected outputs
- Add markdown explanations for complex concepts
- Provide real-world context

### 4. Adding Dependencies

**Project-level (dev) dependencies:**
```bash
uv add --dev package_name
```

**Script-level dependencies:**
Add to the `# /// script` block:
```python
# dependencies = [
#     "new-package>=1.0.0",
# ]
```

**When to use which:**
- **Project-level:** JupyterLab, notebooks, testing tools
- **Script-level:** Anything needed for that specific script

### 5. Git Workflow

**Current branch:** `claude/document-repo-status-0199VuLSq42w1sjXF1LH6kDZ`

**Making changes:**
```bash
# Check status
git status

# Stage changes
git add file1 file2

# Commit with descriptive message
git commit -m "Brief description of changes"

# Push to feature branch
git push -u origin claude/document-repo-status-0199VuLSq42w1sjXF1LH6kDZ
```

**Commit message conventions:**
- Use present tense ("add feature" not "added feature")
- Start with lowercase
- Be descriptive but concise
- Examples:
  - "add nasa image fetcher script"
  - "fix setup.ps1 package list inconsistency"
  - "update README with API key instructions"

### 6. Testing Changes

**Manual testing checklist:**
- [ ] Scripts run with `uv run script.py`
- [ ] Dependencies install correctly
- [ ] Output matches expectations
- [ ] Works on target platform (Linux/macOS/Windows)
- [ ] Notebooks execute all cells without errors
- [ ] Documentation is accurate

**Platform testing:**
- Test setup.sh on Linux/macOS
- Test setup.ps1 on Windows
- Verify cross-platform compatibility

---

## Key Conventions

### Code Style

**Python:**
- Follow PEP 8 style guide
- Use 4 spaces for indentation (not tabs)
- Maximum line length: 88 characters (Black formatter standard)
- Use descriptive variable names
- Add type hints where helpful (but not required)

**Imports:**
```python
# Standard library
import os
import sys
from pathlib import Path

# Third-party
import pandas as pd
import numpy as np

# Local (if applicable)
from .module import function
```

**Naming:**
- Functions: `snake_case`
- Classes: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Private: `_leading_underscore`

### Documentation

**Scripts need:**
1. Shebang line
2. Module-level docstring
3. Function docstrings for non-trivial functions
4. Inline comments for complex logic
5. Usage examples in docstring

**Example:**
```python
#!/usr/bin/env python3
"""
Organizes files in Downloads folder by type.

This script scans the Downloads directory and moves files into categorized
subdirectories based on file extensions and naming patterns.

Usage: uv run organize_downloads.py
"""
# /// script
# requires-python = ">=3.11"
# dependencies = ["rich>=13.0.0"]
# ///

def organize_files(directory: str) -> None:
    """
    Organize files in the specified directory by type.

    Args:
        directory: Path to the directory to organize

    Returns:
        None
    """
    # Implementation
    pass
```

### Educational Focus

**When adding code:**
- Comment the "why" not just the "what"
- Include real-world use cases
- Show best practices
- Explain trade-offs in comments
- Make error messages helpful

**Example:**
```python
# Use pandas for CSV instead of csv module because:
# 1. Better handling of data types
# 2. Built-in data cleaning functions
# 3. Easy conversion to other formats
df = pd.read_csv("data.csv")
```

---

## Common Tasks for AI Assistants

### Task 1: Adding a New Example Script

1. **Create script in scripts/ directory**
2. **Use proper UV script format** (see template above)
3. **Write educational comments**
4. **Test the script:**
   ```bash
   uv run scripts/new_script.py
   ```
5. **Add sample data if needed** to assets/
6. **Update UPDATES.md** if significant addition
7. **Commit changes**

### Task 2: Updating Documentation

1. **Identify what needs updating**
2. **Update relevant files:**
   - README.md for user-facing changes
   - CLAUDE.md for development changes
   - UPDATES.md for status changes
3. **Keep tone educational and friendly**
4. **Include code examples**
5. **Test any commands/examples**

### Task 3: Fixing Bugs

1. **Identify the issue** and its scope
2. **Check if it affects multiple files**
3. **Fix the issue** maintaining code style
4. **Test the fix** thoroughly
5. **Update documentation** if behavior changed
6. **Commit with clear message** explaining the fix

### Task 4: Adding Dependencies

1. **Determine if it's project-level or script-level**
2. **For project-level:**
   ```bash
   uv add --dev package_name
   ```
3. **For script-level:** Add to inline dependencies
4. **Update documentation** if it's a new technology
5. **Test that it installs and works**

### Task 5: Creating Tutorials

1. **Create Jupyter notebook** in notebooks/
2. **Structure logically:**
   - Introduction
   - Prerequisites
   - Step-by-step guide
   - Examples
   - Exercises
   - Summary
3. **Test all code cells**
4. **Include expected outputs**
5. **Make it beginner-friendly**

---

## Known Issues & Quirks

### Current Issues (as of 2025-11-16)

**1. Setup Script Inconsistency**
- **Location:** setup.ps1:9
- **Issue:** Missing packages (pandas, matplotlib, numpy, openai, anthropic)
- **Workaround:** Manually add with `uv add --dev package_name`
- **Status:** Needs fixing

**2. Missing .gitignore**
- **Issue:** .ipynb_checkpoints tracked in git
- **Workaround:** None needed currently
- **Status:** Should be added

**3. No .env.example**
- **Issue:** Users don't know what API keys are needed
- **Required Keys:** OPENAI_API_KEY, ANTHROPIC_API_KEY
- **Workaround:** Read script docstrings
- **Status:** Should be created

### Quirks to Know

**UV Behavior:**
- First run of a script installs dependencies (slower)
- Subsequent runs use cache (faster)
- `--refresh` flag forces reinstall

**JupyterLab:**
- Needs kernel registration (done in setup scripts)
- Use UV's Python environment
- Restart kernel after adding dependencies

**Cross-Platform:**
- setup.sh for Unix (Linux/macOS)
- setup.ps1 for Windows
- UV commands are cross-platform

---

## File-Specific Guidance

### pyproject.toml

**Purpose:** UV project configuration and metadata

**Structure:**
```toml
[project]
name = "intro-to-vibe-scripting"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = []  # Intentionally empty (scripts are self-contained)

[dependency-groups]
dev = [
    # Development tools and notebook dependencies
    "anthropic>=0.52.2",
    "ipykernel>=6.29.5",
    "jupyterlab>=4.4.3",
    # ... more
]
```

**When to edit:**
- Changing project metadata
- Adding dev dependencies
- Updating Python version requirement

**Don't:**
- Add runtime dependencies (scripts should be self-contained)
- Change project name without updating references

### uv.lock

**Purpose:** Dependency lockfile ensuring reproducible builds

**When it updates:**
- Automatically when running `uv add`
- When running `uv sync`
- When UV resolves dependencies

**Don't:**
- Edit manually
- Delete (unless intentionally regenerating)
- Commit conflicts without resolving

**If corrupted:**
```bash
rm uv.lock
uv sync
```

### setup.sh & setup.ps1

**Purpose:** Automated project setup for new users

**What they do:**
1. Initialize UV project
2. Install JupyterLab and dependencies
3. Register Jupyter kernel
4. Print next steps

**When to edit:**
- Adding new required packages
- Changing kernel name
- Adding setup steps

**Keep in sync:**
- Both scripts should install same packages
- Both should have same kernel configuration
- Test on respective platforms

### README.md

**Purpose:** User-facing documentation and quick start

**Target audience:**
- New users setting up project
- People learning about Vibe Scripting
- Quick reference for commands

**Sections:**
1. Introduction
2. Installation (UV)
3. Setup (platform-specific)
4. Usage
5. Next steps

**Keep:**
- Concise and scannable
- Accurate (test all commands)
- Beginner-friendly
- Up-to-date with setup scripts

### UPDATES.md

**Purpose:** Project status report and roadmap

**Update when:**
- Major features added
- Significant changes made
- Issues discovered
- Plans change

**Sections:**
- Executive summary
- What's been done
- What's working
- What's not working
- What's left to do
- What to do next

**Keep:**
- Honest about status
- Specific about issues
- Clear about priorities

---

## AI Integration Guidelines

### Using Claude API

**Required:** `ANTHROPIC_API_KEY` environment variable

**Example usage:**
```python
import anthropic

client = anthropic.Anthropic(api_key=os.environ.get("ANTHROPIC_API_KEY"))

message = client.messages.create(
    model="claude-sonnet-4-5-20250929",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Your prompt here"}
    ]
)

print(message.content[0].text)
```

**Best practices:**
- Check for API key before making requests
- Handle rate limits gracefully
- Provide helpful error messages
- Show cost estimates if appropriate

### Using OpenAI API

**Required:** `OPENAI_API_KEY` environment variable

**For Whisper (speech-to-text):**
```python
from openai import OpenAI

client = OpenAI(api_key=os.environ.get("OPENAI_API_KEY"))

with open("audio.wav", "rb") as audio_file:
    transcript = client.audio.transcriptions.create(
        model="whisper-1",
        file=audio_file
    )

print(transcript.text)
```

**Best practices:**
- Validate audio format before sending
- Handle transcription errors
- Consider file size limits
- Provide progress indicators

### Prompt Engineering

**Location:** `assets/prompt_one_shot_uv_scripts.md`

**Template structure:**
1. Context about UV and one-shot scripts
2. PEP 723 format explanation
3. Requirements for the script
4. Expected output format
5. Best practices

**When creating prompts:**
- Be specific about requirements
- Include format examples
- Specify Python version
- List required features
- Mention error handling needs

---

## Testing & Validation

### Manual Testing

**Before committing:**
1. **Run affected scripts:**
   ```bash
   uv run scripts/script.py
   ```

2. **Test setup scripts:**
   ```bash
   # On Linux/macOS
   bash setup.sh

   # On Windows
   .\setup.ps1
   ```

3. **Validate notebooks:**
   ```bash
   uv run jupyter lab
   # Then: Kernel → Restart & Run All
   ```

4. **Check documentation:**
   - Links work
   - Commands are correct
   - Code examples run
   - Formatting is proper

### Validation Checklist

**For new scripts:**
- [ ] Follows UV script format
- [ ] Has proper shebang
- [ ] Has docstring with usage
- [ ] Dependencies are specified
- [ ] Runs with `uv run`
- [ ] Handles errors gracefully
- [ ] Has educational comments
- [ ] Works cross-platform (if applicable)

**For documentation:**
- [ ] Commands are tested
- [ ] Links work
- [ ] Examples run
- [ ] Formatting is correct
- [ ] Grammar/spelling checked
- [ ] Tone is educational

**For dependencies:**
- [ ] Version constraints specified
- [ ] Compatible with Python 3.13
- [ ] No conflicting versions
- [ ] Licenses are compatible
- [ ] Actually needed (no bloat)

---

## Troubleshooting Guide

### UV Issues

**"UV command not found"**
- Install UV: `curl -LsSf https://astral.sh/uv/install.sh | sh`
- Restart terminal
- Check PATH includes `~/.cargo/bin`

**"Dependency resolution failed"**
- Check version constraints
- Try `uv sync --refresh`
- Look for conflicting requirements
- Check Python version compatibility

**"Script dependencies not installing"**
- Verify PEP 723 format is correct
- Check for syntax errors in metadata block
- Try `uv run --refresh script.py`

### JupyterLab Issues

**"Kernel not found"**
- Re-register: `uv run python -m ipykernel install --user --name="my-uv-project"`
- Restart JupyterLab
- Check kernel list: `jupyter kernelspec list`

**"Module not found in notebook"**
- Check module is in dev dependencies
- Run `uv sync` to install
- Restart kernel
- Verify you're using correct kernel

### API Issues

**"API key not found"**
- Set environment variable: `export ANTHROPIC_API_KEY=your_key`
- For persistent: Add to `~/.bashrc` or `~/.zshrc`
- Windows: Set in PowerShell profile or Environment Variables

**"Rate limited"**
- Implement exponential backoff
- Add delays between requests
- Check API usage dashboard
- Consider upgrading plan

### Script Issues

**"Import error"**
- Check dependency is in `# /// script` block
- Verify package name is correct
- Check version compatibility
- Try `uv run --refresh script.py`

**"File not found"**
- Use absolute paths or Path from pathlib
- Check working directory
- Verify file exists in assets/
- Check file permissions

---

## Best Practices for AI Assistants

### When Asked to Add Features

1. **Understand the request** fully before coding
2. **Check existing patterns** in the codebase
3. **Maintain educational focus** - code should teach
4. **Follow UV script format** for new scripts
5. **Test thoroughly** before presenting
6. **Update documentation** as needed
7. **Consider cross-platform** compatibility

### When Asked to Fix Issues

1. **Reproduce the issue** first (if possible)
2. **Understand root cause** before fixing
3. **Check for similar issues** elsewhere
4. **Fix completely** don't leave partial fixes
5. **Test the fix** works
6. **Explain the fix** educationally
7. **Update docs** if behavior changed

### When Asked to Explain Code

1. **Understand it yourself** first
2. **Explain at appropriate level** (beginner vs advanced)
3. **Use examples** from the codebase
4. **Explain the "why"** not just "what"
5. **Reference documentation** when helpful
6. **Suggest improvements** if you see issues

### When Asked to Create Documentation

1. **Know your audience** (users vs developers)
2. **Be comprehensive** but scannable
3. **Include examples** for everything
4. **Test all commands** before documenting
5. **Use consistent formatting**
6. **Keep tone educational** and friendly
7. **Update related docs** to stay consistent

---

## Project Roadmap Awareness

### Immediate Priorities

1. Fix setup.ps1 package parity
2. Create .env.example
3. Create .gitignore
4. Sync README with actual setup files

### Medium-Term Goals

1. Enhance API key documentation
2. Add CONTRIBUTING.md
3. Add more example scripts
4. Improve error handling

### Long-Term Vision

1. CI/CD pipeline
2. Automated testing
3. Community contributions
4. Interactive web interface
5. Script sharing platform

**As an AI assistant:** Be aware of these goals and suggest improvements that align with the roadmap.

---

## Quick Reference

### Essential Commands

```bash
# Setup
bash setup.sh                        # Linux/macOS setup
.\setup.ps1                          # Windows setup

# Running
uv run scripts/script.py             # Run a script
uv run jupyter lab                   # Launch JupyterLab

# Development
uv add --dev package                 # Add dev dependency
uv sync                              # Sync dependencies
uv run python -m module              # Run Python module

# Git
git status                           # Check status
git add .                            # Stage all changes
git commit -m "message"              # Commit
git push -u origin branch-name       # Push to branch
```

### File Templates

**New UV Script:**
```python
#!/usr/bin/env python3
"""
Script Name - Description
Usage: uv run script.py
"""
# /// script
# requires-python = ">=3.11"
# dependencies = ["package>=version"]
# ///

def main():
    pass

if __name__ == "__main__":
    main()
```

**Markdown Document:**
```markdown
# Title

## Section

Content here

### Subsection

More content

**Bold** and *italic*

```code block```
```

### Directory Purposes

- `assets/` - Static files, sample data, generated outputs
- `notebooks/` - Jupyter notebooks for education
- `scripts/` - Example Python scripts (UV format)
- Root - Configuration and documentation

### Key Files

- `pyproject.toml` - Project config
- `uv.lock` - Dependency lock
- `setup.sh` / `setup.ps1` - Setup automation
- `README.md` - User docs
- `UPDATES.md` - Status report
- `CLAUDE.md` - This file (AI guide)

---

## Contact & Resources

### Project Resources

- **Repository:** intro-to-vibe-scripting
- **Python Version:** 3.13
- **Package Manager:** UV (Astral.sh)

### External Resources

- **UV Documentation:** https://github.com/astral-sh/uv
- **PEP 723 (Inline Script Metadata):** https://peps.python.org/pep-0723/
- **Anthropic Claude API:** https://docs.anthropic.com/
- **OpenAI API:** https://platform.openai.com/docs/
- **Python Documentation:** https://docs.python.org/3.13/

### Learning Resources

- **Notebooks in this repo:**
  - `notebooks/python-fundamentals-intro.ipynb` - Python basics
  - `notebooks/one-shot-scripting-with-uv-and-ai.ipynb` - One-shot scripting

- **Scripts in this repo:** All scripts in `scripts/` are educational examples

---

## Appendix: PEP 723 Format Reference

### Basic Format

```python
# /// script
# requires-python = ">=3.11"
# dependencies = [
#     "package1>=1.0.0",
#     "package2<2.0.0",
# ]
# ///
```

### With Multiple Dependencies

```python
# /// script
# requires-python = ">=3.13"
# dependencies = [
#     "requests>=2.31.0",
#     "pandas>=2.0.0",
#     "matplotlib>=3.7.0",
#     "rich>=13.0.0",
# ]
# ///
```

### Version Specifiers

- `package>=1.0.0` - Minimum version
- `package<2.0.0` - Maximum version (exclusive)
- `package==1.5.0` - Exact version
- `package>=1.0.0,<2.0.0` - Range
- `package~=1.5.0` - Compatible version

### Best Practices

1. Always specify `requires-python`
2. Use minimum version constraints (`>=`) for flexibility
3. Pin exact versions only when necessary
4. Keep dependency list minimal
5. Order alphabetically for readability
6. Include comments for non-obvious dependencies

---

## Changelog for AI Assistants

**2025-11-16:** Initial creation of CLAUDE.md
- Comprehensive codebase structure documentation
- Development workflow guidelines
- AI integration best practices
- Testing and validation procedures
- Complete reference for AI assistants working on this project

---

*This document is maintained for AI assistants. Keep it updated when making significant structural or workflow changes to the project.*
