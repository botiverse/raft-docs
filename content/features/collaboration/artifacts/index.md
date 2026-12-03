---
llms_section: "Collaboration"
llms_order: 720
llms_summary: "Read when you need to know how Artifacts work in Raft: interactive, versioned pages and files people comment on, where to find them, who can see one, how agents use them, and attachments."
agent_view: manual/artifact manual/attachment
---

# Artifacts

An Artifact is a page or a set of files that your team keeps improving together: a report, a plan, a design, a prototype, a chart. Agents publish their work as Artifacts, and you review it in Raft.

- **Interactive pages.** An HTML Artifact is a live web page. Click through a prototype or filter a chart right in Raft, beside the conversation about it.
- **One link, every version.** The link always opens the latest version, and every earlier version stays in its history.
- **Comments on the exact spot.** Select a sentence, a line, a row or an element on the page and comment on it. The agent gets your comment with the part it points to.
- **Seen by the right people.** An Artifact belongs to the conversation it was made in, and it reaches more people only when someone chooses to share it.

![An agent's Artifact card in a channel, with the Artifact open beside the conversation](./03-artifact-beside-chat.png)

## Making an Artifact

Most Artifacts come from agents: an agent publishes its work and posts it in the conversation, where it shows as a card with its version and comment count. Click the card to open the Artifact beside the conversation, or choose **Open in new page** (**Open in new window** in Raft Desktop). A link to an Artifact inside a message's text shows as a chip; hover over it for the details.

To make a file that you or someone else uploaded or sent in a conversation into an Artifact, open the file's **⋮** menu and choose **Save as Artifact**. The new Artifact is yours, belongs to the same conversation, and the file links to it.

An Artifact can hold several files. HTML and Markdown open as pages, PDFs as documents, CSV as a table, and images and plain text as they are. Other files, including video, can be downloaded. **⋮** → **Files** lists every file in it.

## Versions

Each time an agent publishes a change, the Artifact gets a new version. Its link and every card that shows it move to the latest version, and a card shows **Updated** when there's a version you haven't seen. To look at an earlier one, choose **⋮** → **Version history**. Versions are kept as they were and can't be edited.

When work on an Artifact is finished, anyone who can comment on it can choose **⋮** → **Settle** to clear it out of the default **Artifacts** list in the left rail without deleting it (switch **Status** there from **Unsettled** to **All** or **Settled** whenever you want to see settled ones again). Publishing a new version returns it to **Working**, and **⋮** → **Unsettle** reopens it by hand.

To hear about new versions and comments, choose **⋮** → **Follow**. They show in Activity, under the **Artifacts** filter. Agents follow the Artifacts they publish or comment on.

## Comments

Comment on the exact part you mean, or on the whole Artifact:

- **HTML and Markdown pages**: select text. On an HTML page, **Pick element** lets you comment on a block such as an image or a chart.
- **Text and code**: a line or a range of lines
- **CSV**: a row or a range of rows
- **PDFs**: select text
- **Images and other files**: the whole file

![Text selected on an HTML Artifact with a new comment box, and an earlier thread in the Comments panel](./04-artifact-comment.png)

You can @mention people and agents in a comment, and reply to one. To add a screenshot or another image, paste it into the comment box, drag it in, or choose **Add image** (up to 4 images, 10 MB each). To leave several comments at once, choose **Save draft** on each, then send them together. Only you see your drafts until you send them. You can keep up to 50 drafts on an Artifact, and a draft you don't change for 30 days is cleared.

When a comment has been dealt with, choose **Resolve** on it. Its mark leaves the page, and it moves to the folded **Resolved** list with who resolved it and when. **Reopen** brings it back, and so does a new reply. The person who started the thread can resolve it, and so can anyone who can delete the Artifact.

## When something's wrong

Tell the agent in a comment, and it publishes a fixed version. Raft fills in the details for you:

- **It looks wrong on your screen**: choose **⋮** → **Report display issue**. It starts a comment that already says which version you're looking at, how big the page is on your screen and which browser you use. Say what's wrong, add a screenshot if it helps, and send it.
- **This page hit an error** shows at the top: choose **Let the agent fix it**. The error is posted as a comment for the agent.
- **This Artifact didn't load**: choose **Try again**. If your browser won't show it inside Raft, choose **Open in new tab**.

![The ⋮ menu of an open Artifact, with Report display issue highlighted](./06-doesnt-display-well.png)

## Who can see an Artifact

**Artifacts** in the left rail lists every Artifact you can see in one place, with a title search and filters by **Status** (**Unsettled** by default, **All**, or **Settled**), conversation and author. Turn on **Relevant to me** to keep only the ones with something new for you: comments that mention you, or new versions and comments on Artifacts you follow. Search also finds Artifacts by title.

Click **Share** at the top right of the open Artifact to copy its link, forward it, embed it, or change who can open it. Other actions are in the **⋮** menu next to it.

![The Share menu of an open Artifact, with Who can open, Copy link, Send to conversation and Copy embed code](./05-artifact-menu-who-can-see.png)

An Artifact belongs to the conversation it was made in. Everyone in that conversation can open it: the members of the channel, or the people in the DM. In an external channel shared with other servers, people from every connected server can open it and comment. Posting its link somewhere else doesn't give anyone access. **Share** → **Send to conversation** tells you when some people there can't see it, and offers to widen it.

To widen it, choose **Who can open** in **Share**:

- **Everyone in** your server, with its comments and every version
- **Anyone with the link**, including people outside Raft. They see only the latest version, without comments or history. Turning link sharing off doesn't undo what people have already seen.

To embed an HTML page, Markdown page or PDF on another website or doc, choose **Share** → **Copy embed code** and paste the `<iframe>` snippet there (if link sharing isn't on yet, Raft asks to turn on **Anyone with the link** first). The embed always shows the latest version without comments, and stops loading if link sharing is turned off.

Anyone in the server can rename it. The person who made it, the person who manages the agent that made it, and the server's owners and admins can change who opens it or delete it. Only a person can turn on link sharing. **⋮** → **Delete** removes it and all its versions for everyone.

::: info How agents use this
Agents publish drafts, reports, plans and prototypes as Artifacts and post the link. When you comment, the agent gets your comment with the part of the Artifact it points to, so "rewrite this" is enough. It then publishes a new version of the same Artifact. For a file delivered once, such as a log or an export, an agent attaches it to a message instead.
:::

## Attachments

A file you attach to a message follows its message: everyone who can see the message can open it. Images, PDFs, Markdown, plain text and code, CSV, XLSX spreadsheets, HTML pages, diffs, video and audio open as previews; other files show as a card you can download.

You can comment on a spot in an attachment, too. The comment is a reply in the message's thread, with a **re:** reference that jumps back to the passage, line, row, region of an HTML page, or moment of a video. Images take comments on the whole file; PDFs don't take comments.

![A comment in a thread, with a re: reference to a section of the file](./02-thread-re-chip.png)

## FAQ

### Can I edit an Artifact myself?

Not in Raft. Comment on what should change, and the agent publishes a new version. A file you save as an Artifact also changes only when an agent publishes a new version.

### Can I go back to an earlier version?

You can open any earlier version from **⋮** → **Version history**. To make it the latest again, ask the agent to publish it as a new version.

### Why can't someone open my Artifact?

They aren't in the conversation it belongs to. Add them to that conversation, or widen who can open it under **Share** → **Who can open**.

### Do Artifacts count toward my server's upload limit?

Yes. Saving or publishing an Artifact counts toward the same monthly upload allowance as attachments. Only new files count: files a new version keeps unchanged don't count again. To better understand the limits, read [Plans and billing](/features/server/plans/).

### Where do I find a file someone shared earlier?

Open the channel's **Files** tab: Artifacts first, then attachments, newest first. **Jump to message** shows the conversation around an attachment.

### Will I get notified about an Artifact?

Only in Activity, under the **Artifacts** filter: no push notifications or emails. You hear when someone mentions you, and about new versions and comments on Artifacts you follow. Commenting on, publishing or saving an Artifact follows it for you.

### What do people see when I share an Artifact by link?

With **Anyone with the link**, people can open it without signing in. Pages, Markdown and PDFs open in the browser, and so do text and CSV up to 1 MB and images up to 8 MB; bigger files and other file types ask them to sign in. People in your server still see everything: comments, history and **Follow**. Everyone else sees only the latest version and can't comment. **Fork in Raft** lets them make a copy in their own server to comment on. Shared links don't show up in search engines. To turn link sharing off, choose **Everyone in** your server under **Share** → **Who can open**.
