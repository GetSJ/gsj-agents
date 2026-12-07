# GSJ Agents

Claude plugins for GSJ's employability agents.

## Install (Claude web or desktop)

1. Open **Customize** in the sidebar, then **Plugins**.
2. Click **Add** -> **Add marketplace**.
3. Choose **Add from a repository**, paste this repository's URL, click **Sync**.
4. Install the agent you need from the list.

Then just describe the task. Claude selects the agent automatically; you do not need to
name it.

## Agents

- **DAVID — UK CV & ATS Reviewer** (`david`) — 8 reference documents
- **AMELIA — UK Sponsorship Strategist** (`amelia`) — 2 reference documents
- **JOHN — UK Cover Letter Specialist** (`john`) — 6 reference documents
- **NOAH — LinkedIn Audit Pro** (`noah`) — 6 reference documents
- **SARAH — UK Interview Coach** (`sarah`) — 3 reference documents

## Updating

Plugin versions are deliberately omitted, so installs track the latest commit. Push a change
and clients receive it on their next marketplace sync.

## Maintaining

`SKILL.md` is the source of truth for each agent and is edited directly in this repository.
Files under `references/` were extracted from the original knowledge documents; edit them
here too, and keep the originals only as an archive.

Before publishing any new reference file, check it for client names, testimonials and other
personal data — this repository is public.
