# Connect Memoria to Windsurf (now called Devin Desktop)

Windsurf's agent starts every conversation empty. With Memoria connected, one conversation can save a decision and a new one can look it up later, with a signed receipt for each memory.

You will connect Windsurf to Memoria, save one memory, find it again from a fresh conversation, and check its receipt.

**Tested with:** Windows 11, Devin Desktop 3.18.2, Memoria server 0.5.4, on 23 December 2026. The macOS and Linux paths below come from the vendor's docs and were not tested.

## Read this first: Windsurf has a new name

Windsurf became **Devin Desktop** on 2 June 2026. It is the same editor from the same company. Three things changed that make older Windsurf guides fail:

| Older guides say | What is true now |
| --- | --- |
| Download Windsurf | `windsurf.com/download` sends you to `devin.ai/download`. The app is called **Devin**. |
| Ask Cascade | Cascade no longer starts new conversations. The local agent is now **Devin Local**. |
| Edit `~/.codeium/windsurf/mcp_config.json` | Devin Local's own file is `%APPDATA%\devin\mcp_config.json` on Windows, and `~/.config/devin/mcp_config.json` on macOS and Linux. |

## What you need

- Devin Desktop from [windsurf.com/download](https://windsurf.com/download), signed in. The Free plan exists, but the agent does not run without an account.
- A Memoria API key from [memoriaagent.site](https://www.memoriaagent.site). It starts with `mem_`.
- Node.js 20 or newer, only for checking the receipt in step 6.

## Step 1: Save your key in its own file

The config in step 2 points to this file, so the key itself is never in the config. You can show or share the config safely.

**Windows, in PowerShell.** Paste your key when asked. It is not shown on the screen or kept in the command history.

```powershell
New-Item -ItemType Directory -Force "$HOME\.memoria" | Out-Null
$k = Read-Host "Paste your Memoria key" -AsSecureString
[Net.NetworkCredential]::new('', $k).Password.Trim() | Set-Content "$HOME\.memoria\key.txt" -Encoding ascii
```

Keep `-Encoding ascii`. Windows PowerShell's `utf8` option adds hidden characters at the start of the file. Windsurf then sends them as part of the key, and Memoria refuses it.

**macOS or Linux (not tested):**

```bash
mkdir -p ~/.memoria && read -rs K && printf '%s' "$K" > ~/.memoria/key.txt && chmod 600 ~/.memoria/key.txt; unset K
```

## Step 2: Add Memoria to Windsurf

**Windows, in PowerShell.** This uses the command line tool that comes with the app:

```powershell
$devin = "$env:LOCALAPPDATA\Programs\Devin\resources\app\extensions\windsurf\devin\bin\devin.exe"
& $devin mcp add -s user -H 'Authorization: Bearer ${file:~/.memoria/key.txt}' memoria https://www.memoriaagent.site/mcp
& $devin mcp get memoria
```

Keep the single quotes around `Authorization`, or PowerShell will change the text. You should see:

```text
✓ Added MCP server 'memoria' to user config
memoria

  Source   ~\AppData\Roaming\devin\mcp_config.json
  URL      https://www.memoriaagent.site/mcp
  Headers  Authorization: <redacted>
```

**Or edit the file yourself.** Open `mcp_config.json` from the table above and add:

```json
{
  "mcpServers": {
    "memoria": {
      "url": "https://www.memoriaagent.site/mcp",
      "transport": "http",
      "headers": {
        "Authorization": "Bearer ${file:~/.memoria/key.txt}"
      }
    }
  }
}
```

If the file already has servers, add only the `memoria` part inside `mcpServers`.

**Use the address with `www`.** `https://memoriaagent.site/mcp` redirects to the `www` address, and Windsurf does not send your key again after the redirect. The connection then fails with `Auth required`, even though your key is right.

## Step 3: Check the connection

1. Open Devin Desktop. In the **Agents** view, click the **Customizations** icon near the bottom left.
2. Click **MCPs**. Under **On this machine**, `memoria` should say **Connected**. If it is not there, click **Refresh**.
3. Click `memoria` to see its address and tools. **Open config file** shows the file from step 2.

![The config file in Devin Desktop. It holds the address and a reference to the key file, not the key](screenshots/01-config.png)

![The memoria server page: Connected, with its tools](screenshots/02-tools.png)

Memoria server 0.5.4 offers 18 tools. This guide uses four: `save_memory`, `find_memory`, `get_receipt` and `get_balance`.

## Step 4: Save a memory

Go to **Home**, click **Choose a folder**, and pick an empty folder. If the app says **Restricted Mode**, trust the folder first. The vendor's docs say the agent needs a trusted folder. Then send:

> Use the memoria tool save_memory. Note: "Project Kestrel's preview server runs on port 4173." Reason: "Port 3000 is already used by the docs site." Topic: "kestrel/preview-port". Project: "kestrel". Then show me the memory id and the verification status.

Windsurf asks before it runs a Memoria tool. Check that it is `save_memory`, then allow it.

My result: Windsurf called `save_memory` and returned `mem-77bd0e1f77ff9a82950e303d81d56bbd` with the status `verified`. Keep your own memory id for step 6.

![Windsurf calls save_memory and shows the memory id and the status verified](screenshots/03-save.png)

## Step 5: Find it from a fresh conversation

To be sure the answer comes from Memoria and not from the old chat or a file:

1. Close Devin Desktop completely.
2. Open it again in a **different** empty folder.
3. Start a new conversation and send:

> Use the memoria tool find_memory. Which port does Kestrel's preview server use, and why? Show me the memory id and the verification status.

The answer should be port 4173, because port 3000 is used by the docs site, with the same memory id as in step 4.

My result: Windsurf called `find_memory` and gave port 4173, the right reason, the same id `mem-77bd0e1f77ff9a82950e303d81d56bbd` and the status `verified`. The app had been fully restarted, and both folders were empty.

`verified` means that the signature is valid. The answer also says that the memory has no source. That is only a hint: you can add a link or file name when you save, so that readers can check where the fact came from.

![A new conversation in another folder finds the same memory with find_memory](screenshots/04-fresh-recall.png)

## Step 6: Check the receipt

Memoria adds new memories to its on-chain batch a few minutes past each hour. Wait for the next one, then send this in the same conversation, with your own memory id:

> Use the memoria tool get_receipt for mem-YOUR_ID. Save the exact JSON it returns as receipt.json in this folder. Do not change, shorten or reformat any value. Then run `npx -y memoria-agent receipt verify receipt.json` in this folder and show me the full output.

Windsurf asks before it runs `get_receipt` and the `npx` command. Allow both. It wrote the file without asking.

The agent copies the receipt itself, so run the check once more in your own terminal, in that folder:

```bash
npx -y memoria-agent receipt verify receipt.json
```

A complete result has `ok` lines for `content`, `memoria`, `leaf`, `proof` and `chain`, and ends with `Every check passed.` If you check before the batch, only `content` and `memoria` are listed, and the last line says what is still waiting.

My result: all five checks passed inside Windsurf, and again when I ran the command myself. The batch came less than half an hour after saving.

![Windsurf calls get_receipt, writes receipt.json and runs the check. Every check passed](screenshots/05-receipt.png)

The [receipt](evidence/receipt.json) and the [full output](evidence/receipt-verified.txt) are included, so you can run the same check without a Memoria account.

## What it costs

| Tool | Free actions used |
| --- | --- |
| `save_memory` | 1, or 2 for a note over 1,000 characters |
| `find_memory` | 1 |
| `get_receipt`, `get_balance`, connecting | 0 |

This guide uses 2 actions.

## If something goes wrong

I caused each of the first five problems on purpose with Devin Desktop 3.18.2.

| What you see | Cause | Fix |
| --- | --- | --- |
| `connection failed ... Auth required`, and the address has no `www` | The key is lost in the redirect | Use `https://www.memoriaagent.site/mcp` |
| `connection failed ... Auth required`, and the address is right | The key is wrong or not complete | Repeat step 1 with the full key |
| `failed to read file for interpolation ... cannot find the file` | `key.txt` is missing or in another folder | Repeat step 1. `~` means your home folder |
| `failed to read file for interpolation ... valid UTF-8`, or `Auth required` with a key you know is right | `key.txt` was saved in another text format | Repeat step 1 with `-Encoding ascii` |
| `Too many wrong API keys from your address` | After several wrong tries, Memoria refuses every key from your address for a short time, also the right one | Wait about two minutes, then refresh the server list |
| `Attempting unauthenticated ... connection` in the log | This is normal. It only means that no OAuth sign-in is used | Look for `connected successfully` after it |
| `Restricted Mode` at the top of the window | The folder is not trusted yet, and the vendor's docs say the agent needs that | Click **Manage**, trust the folder, then start a new conversation |

## Remove it

```powershell
& $devin mcp remove -s user memoria
Remove-Item "$HOME\.memoria\key.txt"
```

Your memories stay in your Memoria account.

## Sources

- [Devin Desktop FAQ](https://docs.devin.ai/desktop/devin-desktop-faq): the new name
- [Devin Local customizations](https://docs.devin.ai/desktop/devin-local/customizations): the MCPs page
- [MCP configuration](https://docs.devin.ai/cli/extensibility/mcp/configuration): the config file. It describes `${file:...}` only for OAuth fields. I tested that it also works in `headers`.
- [Memoria docs](https://www.memoriaagent.site/docs)

Written by Radzshinwoo. MIT License.
