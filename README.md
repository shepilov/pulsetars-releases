# Use PulseTARS

**Ask an AI agent on your Mac about your health, and it answers from Apple Health on your iPhone.** You need no programming. An agent is an AI program on your Mac that can use other programs, such as Claude Desktop, Claude Code, Codex or Gemini CLI.

**It works on a Mac.** Linux and Windows do not work yet.

> **Not there yet:** PulseTARS is not in the App Store yet. Until it is, only somebody with access to our private source code can build and install the app on your iPhone. If the app no longer opens after seven days, it has to be installed again. It is an early version. We tried the installation only on a Mac with an Apple processor and macOS 27. On a real iPhone, nobody has tried it with Claude Desktop yet, or tried **Revoke access** and **Unpair**.

**Your data:** an agent gets only what you allow on the iPhone. If its AI model runs in the cloud, the company behind it gets the values too. For Claude, that is Anthropic. An agent can keep what it got.

## 1. Install PulseTARS

You need an AI agent on this Mac, such as Claude Desktop. Open it once before you go on. An agent on the web or on a phone cannot use PulseTARS.

- **On the iPhone:** download PulseTARS from the App Store, as soon as it is there. You need an iPhone XR, XS or later with iOS 16.4 or later and a passcode.
- **On the Mac:** you need macOS 13 or later. Press Command-Space, type `Terminal` and press Return. Copy this line, paste it there and press Return:

  ```bash
  curl -fsSL https://github.com/shepilov/pulsetars-releases/releases/latest/download/install.sh | bash
  ```

  It downloads PulseTARS and puts it into the folder `.pulsetars` in your home folder. Finder hides this folder, and you never have to open it.

The iPhone and the Mac use the same Wi-Fi, or [Tailscale](#use-tailscale).

## 2. Add PulseTARS to your agent

1. The command asks you about each agent that it finds, for example `Add PulseTARS to Claude Desktop? [y/N]`. Type `y` and press Return for each agent that may use PulseTARS.
2. Quit these agents completely and open them again. For Claude Desktop, choose **Claude > Quit Claude**.

If you use another agent, the command ends with what to enter in its settings for MCP servers. MCP is the way in which agents use other programs. If an agent ran the command for you, it could not answer. Tell it where to add PulseTARS.

## 3. Connect your iPhone

1. Ask your agent: **“Use PulseTARS. How many steps did I take each day?”** If the agent asks whether it may use PulseTARS, allow it. A window with a code opens on the Mac. If this Mac was connected to another iPhone before, [end that connection](#end-the-connection-on-the-mac) first.
2. Open PulseTARS on the iPhone and tap **Connect to Mac**. Allow the camera and the local network, and scan the code.
3. Compare the four groups of characters on both screens. Click **Codes match** on the Mac only if they are all the same.

## 4. Allow the agent

1. The iPhone shows which agent asks and for what. Switch off what it should not read, and tap **Allow**.
2. iOS then asks what PulseTARS may read. Allow at least what you left on in step 1. Runs are called **Workouts** there. iOS lists all seven metrics, except those it asked about before, but the agent gets only what you left on in PulseTARS. From iOS 27 on, iOS also asks how much of your history PulseTARS may see. The agent gets nothing older.
3. Ask your agent again. It now tells you your steps of the last seven days.

You can also ask about active energy, heart rate, resting heart rate, heart rate variability, sleep and runs. If the agent needs one that you have not allowed, the iPhone shows **Review request**. Tap it, switch the metric on and tap **Allow**. After a no, the iPhone does not ask again for now. If you change your mind, [change the access yourself](#change-or-stop).

## Every day

Open PulseTARS on the iPhone, then ask. The agent can read only while PulseTARS is open and the iPhone is unlocked.

Claude Desktop and other Mac apps need no new code and no new **Allow**. An agent that runs in Terminal needs a new **Allow** each time you start it.

## Change or stop

On the iPhone, tap the connection at the top of the main screen.

| You want to | Do this |
|---|---|
| Change what an agent may read | Open the agent on the Mac, then tap **Change access** on the iPhone. If the agent has no access, the button is called **Review access** |
| Stop for a while | Tap **Pause**, and later **Resume** |
| End the access of one agent | Tap **Revoke access** |
| Update PulseTARS | Update the app. On the Mac, run the command from [step 1](#1-install-pulsetars) again and answer `y` for each agent that uses PulseTARS. Quit all of these agents completely, then open them again. While one stays open, the old version keeps running for all of them. The connection stays |
| Add or remove an agent | Open **Terminal** on the Mac and run `bash ~/.pulsetars/connect-iphone.sh add`, or `remove` in place of `add`. Answer `y` for each agent that you mean. Quit it completely and open it again |
| End the connection with this Mac | Tap **Unpair**. Then [end it on the Mac too](#end-the-connection-on-the-mac) |
| Delete PulseTARS | End the connection on both first, because iOS keeps it when you delete the app. [Remove PulseTARS from your agents](#change-or-stop) and quit them. If you added it to another agent yourself, remove `pulsetars` from its settings there. Close the window with the code if it is open. After three minutes, delete the app. On the Mac, run `rm -r ~/.pulsetars ~/Library/"Application Support"/PulseTARS` in Terminal, which deletes the program and what it saved. If you used Claude Desktop, a copy of its old settings stays, and it can hold keys of other programs. `rm -f ~/Library/"Application Support"/Claude/claude_desktop_config.json.before-pulsetars` deletes it. Files that you exported on the iPhone go away with the app, so copy them first |

## If something does not work

Your agent tells you what to do in most cases.

| What you see | What to do |
|---|---|
| The agent does not know PulseTARS | Run `bash ~/.pulsetars/connect-iphone.sh add` in Terminal and answer `y` for this agent. Then quit it completely and open it again. If there is no question about Claude Desktop, open Claude Desktop once and run the command again |
| The iPhone does not connect after the scan | Use the same Wi-Fi for both, or switch on Tailscale on both if you use it. A guest Wi-Fi often keeps devices apart. On the iPhone, allow PulseTARS in **Settings > Privacy & Security > Local Network**. If the firewall of the Mac is on, allow `local-answers` in **System Settings > Network > Firewall** |
| **Code expired** | Click **New code** on the Mac and scan again. A code works for two minutes |
| **Mac offline** | Wake the Mac and check that both use the same Wi-Fi, or Tailscale. Ask your agent for your steps, because that starts PulseTARS on the Mac. Then tap **Reconnect**. If you ended the connection on the Mac, tap **Unpair** on the iPhone and scan a new code |
| The agent cannot reach the iPhone | Open PulseTARS on the iPhone. If it is paused, tap **Resume** |
| The agent finds no values | Look at **Settings > Privacy & Security > Health > PulseTARS** on the iPhone. Switch on what the agent should read |
| Every answer fails | Set the clocks of both devices to automatic. If that does not help, [update PulseTARS](#change-or-stop) on both |

## More details

### Use Tailscale

With [Tailscale](https://tailscale.com) on both devices, they do not need the same Wi-Fi. On the Mac, use Tailscale from its website, not from the App Store. In its **Settings**, under **CLI integration**, choose **Show me how** and then **Install Now**. This adds the [`tailscale` command](https://tailscale.com/kb/1080/cli) that PulseTARS needs.

Tell every agent that uses PulseTARS: “In your settings for the MCP server `pulsetars`, replace `wifi` with `tailscale`.” In Claude Desktop, do it yourself: **Claude > Settings… > Developer > Edit Config** shows you the file. Open it with TextEdit, replace `wifi` with `tailscale` in the part `pulsetars`, and save it. An update keeps this choice, and an agent that you add later gets it too. If the iPhone is already connected, end the connection on both. Then quit the agents, open them again and scan a new code. The way back to `wifi` is the same.

### End the connection on the Mac

Open **Terminal** on the Mac, paste this line and press Return. If you lost your iPhone, this alone is enough.

```bash
bash ~/.pulsetars/connect-iphone.sh unpair
```
