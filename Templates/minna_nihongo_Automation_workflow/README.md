import pypandoc, os, textwrap

md = r"""# 🇯🇵 Minna no Nihongo – Daily Study Notes Automation

Hey! 👋

This workflow is made to help you study Japanese a little bit every day without manually opening the next video, copying its transcript, and making notes yourself.

The idea is simple:

**Every day at 10:00 AM, n8n picks the next video from your YouTube playlist, gets its transcript, asks Google Gemini to prepare study notes, updates your progress, and sends the notes to your email.** 📩

You can use it for a *Minna no Nihongo* playlist or adapt it for another learning playlist.

---

## ✨ What does this workflow do?

1. ⏰ **Schedule Trigger** – starts the workflow every day at 10:00 AM.
2. 📊 **Get Progress** – checks which playlist video you studied last.
3. ▶️ **Get Playlist Videos** – gets the videos from your YouTube playlist.
4. 📚 **Collect Videos** – combines the playlist items so the next video can be selected.
5. 🎯 **Pick Video** – selects the next video using the saved `next_index`.
6. 📝 **Get Transcript** – requests the selected video's transcript from Supadata.
7. 🤖 **Summarize Notes** – sends the transcript to Google Gemini and asks it to create Japanese study notes.
8. 💾 **Update Progress** – increases `next_index` so the next run selects the next video.
9. 📧 **Send a message** – emails the generated notes to you.

### What will you receive?

The Gemini prompt asks for notes in this format:

- Lesson topic
- Key vocabulary: Japanese, reading, and meaning
- Grammar points with examples
- A short recap

It also tells Gemini to use only the transcript and not invent lesson content. If the transcript is empty or unrelated, it should say so.

---

## 🧰 What you need before starting

Make sure you have:

- An n8n account or a self-hosted n8n instance.
- A YouTube playlist you want to study.
- YouTube OAuth2 credentials connected in n8n.
- A Supadata API key and an HTTP Header/Auth credential configured in n8n.
- Google Gemini API credentials connected in n8n.
- Gmail OAuth2 credentials connected in n8n.
- An n8n Data Table to store playlist progress.

Some of these services may have usage limits or paid plans, so check the current limits for your accounts before running it regularly.

---

## 🚀 Setup guide

### 1. Download and import the workflow

1. Download `minna_nihongo_daily_notes_public.json` from this repository.
2. Open your n8n instance.
3. Go to **Workflows**.
4. Choose **Import from File** (the wording may differ slightly by n8n version).
5. Select the downloaded JSON file.
6. Open the imported workflow.

The JSON is a public-safe template. It does **not** include your private API keys or OAuth tokens, so you need to connect your own credentials.

### 2. Create the progress Data Table

The workflow uses an n8n Data Table named `playlist_progress`.

Create a Data Table with these columns:

| Column | Type | Example |
|---|---|---|
| `playlist_key` | String | `minna_nihongo` |
| `next_index` | Number | `0` |

Add one starting row:

| playlist_key | next_index |
|---|---:|
| `minna_nihongo` | `0` |

Then open both **Get Progress** and **Update Progress** nodes and select your own Data Table.

> ⚠️ The workflow expects a matching row to already exist. If the row is missing, the progress lookup or update will not work as expected.

### 3. Connect your YouTube account

1. Open **Get Playlist Videos**.
2. Create or select your own YouTube OAuth2 credential.
3. Paste your playlist ID into the `playlistId` field.

A playlist ID is the value after `list=` in a YouTube playlist URL.

Example:

`https://www.youtube.com/playlist?list=YOUR_PLAYLIST_ID`

Use your own playlist ID if you want to study a different playlist.

### 4. Connect Supadata

1. Open **Get Transcript**.
2. Create or select the HTTP authentication credential supported by your Supadata setup.
3. Add your Supadata API key using the authentication method and header format specified in the current Supadata documentation.
4. Save the credential.

The node calls the Supadata YouTube transcript endpoint and passes the selected video's URL as a query parameter.

**Don't paste your API key directly into the workflow URL, query values, or a public GitHub file.** Keep it inside n8n Credentials.

### 5. Connect Google Gemini

1. Open **Google Gemini Chat Model**.
2. Create or select your Google Gemini API credential.
3. Save it and check that the model node is configured with a model available to your account.

The **Summarize Notes** node contains the prompt that tells Gemini how to prepare the study notes. You can edit that prompt if you want a different notes format.

### 6. Connect Gmail

1. Open **Send a message**.
2. Create or select your Gmail OAuth2 credential.
3. Replace `YOUR_EMAIL_ADDRESS` in the `sendTo` field with the email address where you want to receive your notes.
4. Save the node.

The email subject is set to **Minna no Nihongo - Daily Study Notes**.

### 7. Set the schedule

The Schedule Trigger is currently configured for **10:00 AM every day**.

Check your n8n instance's timezone settings so the workflow runs at the time you expect. Change the trigger if you prefer another hour.

---

## 🧪 Test it before turning it on

Don't enable the daily schedule immediately. First, test the workflow manually:

1. Confirm that the Data Table has the starting row with `next_index = 0`.
2. Check that all four credentials are connected.
3. Confirm that the playlist ID is correct and the playlist contains videos.
4. Run the workflow manually.
5. Open the execution and check each node's output.
6. Confirm that the email arrives and the Data Table's `next_index` increases to `1`.

Run it once more to check that it selects the next video.

When everything works, activate the workflow. 🎉

---

## 🔢 How does the next-video selection work?

The workflow uses `next_index` to remember its position in the playlist.

For example, if the playlist has 20 videos:

| Run | `next_index` before run | Selected video |
|---|---:|---:|
| 1 | 0 | Video 1 |
| 2 | 1 | Video 2 |
| 3 | 2 | Video 3 |
| 4 | 3 | Video 4 |
| ... | ... | ... |
| 20 | 19 | Video 20 |
| 21 | 20 | Video 1 |

The selection uses the modulo (`%`) operator, so after the last video it loops back to the first one.

---

## 🛠️ Common issues

| Problem | What to check |
|---|---|
| Progress node returns no item | Make sure the Data Table has a row where `playlist_key` is `minna_nihongo`. |
| YouTube node fails | Check the OAuth credential, playlist ID, and account access. |
| Transcript request fails | Check your Supadata credential, API usage, video URL, and transcript availability. |
| Gemini node fails | Check the API credential, model configuration, and account limits. |
| Email is not sent | Check Gmail OAuth access and the `sendTo` address. |
| Wrong video is selected | Check the Data Table's `next_index` and the playlist order. |

### A small but important note

The progress update happens **after Gemini generates the notes but before Gmail sends the email**. So if the email step fails, the progress may already have moved to the next video. Check the execution and Data Table before retrying, otherwise you might skip a video.

Also, this template assumes the transcript request returns a `content` field and that the playlist contains at least one video. If the API response format differs or the playlist is empty, you may need to adjust the workflow.

---

## 🔐 GitHub security

Before publishing or updating this workflow:

- Never commit API keys, OAuth tokens, passwords, or private credential exports.
- Keep credentials in n8n's Credentials section.
- Use placeholders for your email address and credential IDs.
- Review exported JSON files before pushing them to GitHub.
- If a real secret was ever pushed publicly, revoke or rotate it. Deleting it from the latest commit may not remove it from Git history.

---

## 💡 Ideas to improve it later

A few features you could add:

- 📱 Send notes to Telegram instead of, or as well as, Gmail.
- 📄 Save every lesson's notes in Google Docs or Notion.
- 🧠 Add a short quiz based on the transcript.
- 📈 Track completed lessons and study streaks.
- 🔔 Send a reminder if a lesson could not be processed.

---

## 🙌 That's it!

Import the workflow, connect your own accounts, set up the progress table, and test it once. After that, n8n can take care of picking the next lesson and sending your notes every day.

Hope this makes your Japanese learning routine a little easier. がんばって！ 🇯🇵✨

**Note:** This is a community workflow template, not an official n8n, YouTube, Supadata, Google, or Gmail product.
"""
out = "/mnt/data/README.md"
pypandoc.convert_text(md, "md", format="md", outputfile=out, extra_args=["--standalone"])
print(out, os.path.getsize(out))
