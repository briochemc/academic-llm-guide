# GenAI at UNSW

::: info Checked on 8 September 2026
This page points to UNSW's own pages rather than copying them. If the two disagree, UNSW's page wins. Something wrong or out of date? [Tell us](mailto:b.pasquier@unsw.edu.au?subject=GenAI%20guide).
:::

## Tools UNSW provides

Use these before a personal account when the work involves unpublished research, personal information, or anything else you would not paste into a public tool. Personal ChatGPT, Claude, or Gemini accounts are not covered by any UNSW agreement.

| Tool | Who | Where to start |
|---|---|---|
| **ChatGPT Edu** | Staff now. HDR candidates and casual academics later <Badge type="warning" text="TBC" /> | Request a licence on the [AI@UNSW SharePoint](https://unsw.sharepoint.com/sites/AIUNSW) (staff login), then sign in to ChatGPT with your zID. |
| **Microsoft Copilot Chat** | All staff and students | [m365.cloud.microsoft/chat](https://m365.cloud.microsoft/chat), sign in with `zID@ad.unsw.edu.au`. [UNSW page](https://www.unsw.edu.au/myit/services/software-applications/using-copilot-chat). |
| **Scite** | Staff and students | Register through the [Library record](https://primoa.library.unsw.edu.au/permalink/61UNSW_INST/1m02euc/alma9951464954501731). See [Reading & writing](/papers). |
| **Scopus AI** and other Library database tools | Anyone with Library access | [Library guide to AI research tools](https://subjectguides.library.unsw.edu.au/science/ai-research). |
| **Adobe Firefly** | Staff <Badge type="warning" text="TBC" /> | [UNSW Firefly guide](https://www.teaching.unsw.edu.au/sites/default/files/upload-files/GUIDE_Adobe%20Firefly.pdf). |

The maintained list is on the staff-only [AI@UNSW SharePoint](https://unsw.sharepoint.com/sites/AIUNSW). The public [Teaching Gateway page](https://www.teaching.unsw.edu.au/ai/tools) is older and may still say ChatGPT is not endorsed.

## ChatGPT Edu

Details are in UNSW's [announcement](https://www.unsw.edu.au/newsroom/news/2025/09/unsw-sydney-inks-australias-biggest-chatgpt-edu-deal-with-openai), on [AI@UNSW on MyIT](https://www.unsw.edu.au/myit/emerging-technologies/ai) and recently instructions on [Using ChatGPT Edu](https://www.unsw.edu.au/myit/services/software-applications/using-chat-gpt). The points that matter for researchers:

- Sign in with your zID, not a personal account. OpenAI does not train on what you submit.
- The agreement does not override privacy, confidentiality, IP, or ethics rules.
- HDR candidates should talk to their supervisor before using it for their research.
- Codex is part of Edu plans; see [ChatGPT in VS Code](#chatgpt-in-vs-code) below for IDE setup.

### ChatGPT in VS Code

You can use OpenAI's Codex extension in VS Code with a UNSW **ChatGPT Edu** licence or a personal ChatGPT plan. The advantage with the extension is being able to use these tools in a setting you are already familiar with.

1. Open the Extensions view in VS Code (`Cmd+Shift+X` on macOS, `Ctrl+Shift+X` on Windows/Linux), search for **Codex** (`openai.chatgpt`), and install it.
2. Open the extension sidebar and click **Sign in with ChatGPT**.
3. In the browser window that opens, sign in with your UNSW account (`zID@ad.unsw.edu.au` via SSO) and select the **UNSW** Edu workspace (or sign in with a personal account if you are not using Edu).
4. Check in the extension that you are in the right workspace, and review the command approval setting before letting it run terminal commands.

::: tip If it signs you into a personal account
If your default browser is already logged into a personal ChatGPT account, sign out there (or use a separate browser profile) and sign in again from VS Code so it attaches to your UNSW Edu workspace.
:::

## What UNSW expects in research

*AI and the Responsible Conduct of Research at UNSW* ([PDF](https://www.unsw.edu.au/content/dam/images/unsw-wide/planning-assurance/websites/2026-05-21/ai-and-the-responsible-conduct-of-research-at-unsw.pdf), August 2026) applies to any tool, UNSW-provided or not. In short, though this may be obsolete by the time you read it, so check UNSW's official pages for up-to-date information:

- AI tools cannot be authors or inventors.
- Disclose AI use where it materially contributes to design, data, analysis, code, interpretation, or writing.
- Do not upload restricted data unless you are authorised and safeguards are in place.
- Funder (ARC, NHMRC) and publisher rules on AI still apply.
