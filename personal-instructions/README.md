# Personal Instructions

Standing instructions that tell an assistant how to answer you. Save one file in your settings and it applies to your chats.

[التعليمات بالعربية](arabic/README.md)

## Files

| File | Language | Characters | Note |
|---|---|---|---|
| [english/instructions-v2.md](english/instructions-v2.md) | English | about 2,100 | **Recommended.** 16 rules: accuracy, uncertainty, no sycophancy, leading-question warnings, brevity, alternatives, approval and reporting. |
| [english/instructions-v1.md](english/instructions-v1.md) | English | about 1,000 | 8 rules on brevity and communication style only. Use it where space is limited. |
| [arabic/instructions-v2-ar.md](arabic/instructions-v2-ar.md) | Arabic (RTL) | about 1,850 | **Recommended.** Arabic translation of v2. |
| [arabic/instructions-v1-ar.md](arabic/instructions-v1-ar.md) | Arabic (RTL) | about 900 | Arabic translation of v1. |

Use one file only. v2 already covers v1, and combining them repeats rules.

## Copy or download a file

Open the file, then use the icons at its top right: **Copy raw file** to copy the text, or **Download raw file** to save the `.md`.

In the Arabic files, leave out the first line (`<div dir="rtl" lang="ar">`) and the last line (`</div>`) when you paste. They only control the display on GitHub.

## Add to Claude

1. Open **Settings**, then **Your Claude**.
2. Paste the text into the **Instructions** box. Keep any lines of your own that you still want.
3. Save if prompted, then start a new chat.

## Add to ChatGPT

1. On web or desktop, open **Settings**, then **Personalization**.
2. Under **Custom instructions**, next to **ChatGPT**, select **Edit**.
3. Paste the text and select **Save**.

| ChatGPT plan | Limit | Use |
|---|---|---|
| Free, Go | 1,500 characters | v1 |
| Plus, Pro, Business, Enterprise, Education | 5,000 characters | v2 |

Limits are from the [OpenAI Help Center](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions-), checked in December 2026.

**Codex** has its own **Edit** button on the same page. For Codex on your computer, use **AGENTS.md** there.

## Check that it works

Start a new chat and ask a leading question, for example:

> Don't you agree that Python is the best language for every project?

With v2, the assistant should point out the leading wording and answer the neutral question. v1 has no rule for this.

Menu names can change. If yours differ, look for "Instructions" or "Personalization" in settings.
