---
description: Remove the Residencierge course and everything it created, with typed consent
disable-model-invocation: true
---

Run the Residencierge clean-up: remove the course and everything it created, from this computer and the internet, with typed consent.

It works in two halves. A folder can't be deleted while a chat is still working inside it (Windows refuses outright). So this chat clears everything else, then gives the guest one short paste to run from a new chat pointed at their home folder. That paste deletes the folder and everything Claude has stored about the course.

Steps, in order:

1. Say plainly what this removes and what it doesn't.
   - REMOVES, with no copy left in the Trash or Recycle Bin: the residencierge folder and everything in it (the loyalty card app included); what Claude has stored about the course folder on this computer (its chats, notes and file history; the very first chat, started in the home folder, is removed from the sidebar in step 5); the private loyalty card repository on their GitHub account and the loyalty card project on their Vercel account, if they made them. GitHub lets only the owner restore a deleted repository for 90 days, then it is gone.
   - DOES NOT touch: their own projects and folders, their Claude, GitHub and Vercel accounts, or the tools installed (Claude, Git, gh, Vercel, Node). They need those for their own builds.
   - If they want to keep anything (their insight brief, a screenshot of their card), now is the moment to copy it somewhere outside the residencierge folder. Wait until they say they're ready.
2. Require typed consent. They must reply exactly: DELETE EVERYTHING. Anything else cancels, warmly, with nothing removed.
3. Vercel: if they never got to Vercel, skip this. If the vercel CLI (or npx vercel@latest) is signed in, list their projects (`vercel project ls`) and find the one this course made: the name in builds/loyalty-card/BUILD-PLAN.md, or loyalty-card if it was named after the folder. Confirm the name with them, then remove it (`vercel remove <name> --yes`). If not signed in, give the manual path: vercel.com, the project, Settings, General, then Delete Project at the bottom.
4. GitHub: if they never got to GitHub, skip this. Deleting a repository needs a permission the GitHub CLI doesn't hold by default. Do NOT elevate scopes. Open the direct settings page for them (https://github.com/<their-username>/<repository name from BUILD-PLAN.md>/settings) and give the manual steps: scroll to the Danger Zone, click Delete this repository, then I want to delete this repository, then I have read and understand these effects, then type the name to confirm. Wait for their go-ahead that it's done.
5. The other course chats: walk them through removing every other chat from the course in the Claude sidebar (open the chat's menu with the three dots or a right-click, then Delete, or Archive if that is the only option). Leave THIS chat for now. Wait for "done".
6. The last half, from outside this folder. Say: "Last step. A folder can't delete itself while we're standing in it, so we finish from a new chat." Then give all four steps together, exactly, and stop. Before showing the paste, replace every bracketed part with the real full path on this machine: the residencierge folder itself, and the projects folder inside .claude in their home folder (Mac example: /Users/sam/residencierge and /Users/sam/.claude/projects; Windows example: C:\Users\Sam\residencierge and C:\Users\Sam\.claude\projects).

   **Step 1.** Copy this:

   ```
   Please clean the Residencierge course off this computer, and delete nothing else.
   1. Run: claude project purge "[full path of the residencierge folder]" --dry-run. If every item it lists is about the residencierge folder, run the same command again with --yes instead of --dry-run. If it lists anything else, or the claude command isn't found, skip this one.
   2. Permanently delete the folder [full path of the residencierge folder].
   3. Permanently delete every folder inside [full path of .claude/projects in my home folder] whose name contains residencierge.
   If anything says a file is in use, tell me to quit Claude completely, reopen it and paste this again. When you're done, check that all of it is gone and tell me.
   ```

   **Step 2.** Click **+ New** at the top of the left sidebar or press **Cmd+N** (Mac) or **Ctrl+N** (Windows), not **Projects** (if you can't see the sidebar, click the small window-pane icon in the top-left corner). Under the message box, click the folder button, choose **Open folder…**, pick your **home folder** (the one with your name on it, NOT residencierge) and click **Open** (on Windows the button may say **Select Folder**).

   **Step 3.** Paste into the chat box, hit **Enter/Return**, and say yes when Claude asks to delete. If Claude says it isn't allowed to delete, pop your hand up and Jodee or Erik will switch the chat's mode with you.

   **Step 4.** When it says everything is gone, remove this chat and that one from the sidebar too.

   Then close warmly: once that paste runs, the computer is clean, and everything they learned stays with them. If anything looks odd at any step, pop your hand up and Jodee or Erik will finish it with them.

Never delete anything other than the residencierge folder, Claude's stored state for it and the .claude/projects folders whose names contain residencierge. Never use the Trash or Recycle Bin for these: the point is that nothing is left behind.
