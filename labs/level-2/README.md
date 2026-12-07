# Level 2: A small company

In Level 1 you looked after one computer. In Level 2 you get Rimeport's small
network: a domain controller, a file server, two staff computers and a
computer of your own for investigating. From Lab 7, an attacker joins too. You
follow one person, then one attacker, across several machines, and merge
their logs into one story.

| Machine | What it is | Address |
|---|---|---|
| DC01 | Domain controller: every account, every password check | 10.20.10.10 |
| FS01 | File server: the shared folders | 10.20.10.20 |
| WS-DSP-01 | Dana's computer, the same VM as Level 1 | 10.20.20.11 |
| WS-FIN-01 | Owen's computer, in Finance | 10.20.20.12 |
| WS-IT-01 | Your computer, with the investigation tools | 10.20.20.30 |
| Kali | The attacker's machine, from Lab 7 | 10.20.99.50 |

They all run on a private VMware network called **Rimeport**, with no way to
the internet or your real network.

## The labs

The labs are numbered across the whole series, so Level 2 starts at 6.

| # | Lab | You'll learn | Status |
|---|---|---|---|
| 0 | [Before you start](00-setup.md) | Build Rimeport's network (once) | Ready, tested |
| 6 | [Meet the network](06-meet-the-network.md) | Where one sign-in gets written down: the computer, the domain controller and the file server | Ready, tested |
| 7 | [Password spraying over the network](07-password-spraying.md) | One password against every account from a machine nobody owns: what the file server and the domain controller each wrote down | Ready, tested |
| 8 | [Moving sideways](08-moving-sideways.md) | Follow one stolen account across machines: where it signed in, what it could see, and how it differs from a real Rimeport PC | Ready, tested |
| 9 | [Who touched the files](09-who-touched-the-files.md) | Turn on file share auditing, then find which files an attacker read, wrote and was refused, next to a real visit | Ready, tested |
| 10 | [The new admin, domain-wide](10-the-new-admin.md) | Lab 3 again, now on the domain controller: who made a new Domain Admin, from which sign-in, and where it has been used | Written, not yet tested |
| 11 | Reconstruct the night | Merge several machines' logs into one timeline | Planned |

Do them in order. Each lab is written after the one before has been run on
the real network, so the planned ones can still change.

**Writeups on my website:**
[Lab 6](https://cyberneticsintern.com/projects/lab-builds-and-writeups/coldchain-ir/level-2/lab-6/),
[Lab 7](https://cyberneticsintern.com/projects/lab-builds-and-writeups/coldchain-ir/level-2/lab-7/),
[Lab 8](https://cyberneticsintern.com/projects/lab-builds-and-writeups/coldchain-ir/level-2/lab-8/),
[Lab 9](https://cyberneticsintern.com/projects/lab-builds-and-writeups/coldchain-ir/level-2/lab-9/),
the [Level 2 page](https://cyberneticsintern.com/projects/lab-builds-and-writeups/coldchain-ir/level-2/), or the whole [COLD CHAIN series](https://cyberneticsintern.com/projects/lab-builds-and-writeups/coldchain-ir/).

**While the VMs run,** keep the [quick reference](quick-reference.md) open on
your real computer: addresses, accounts, start order and every command you
copy into a VM, on one page.

**Keep notes as you go.** Level 2 has its own [notes template](notes-template.md),
with columns for the machine and the account, and a table for evidence
fingerprints. You're in the logs too now, so write down every time you sign
in. Investigate as `RIMEPORT\responder`, never Administrator, so your own
records are easy to find.

**Before every lab,** read
[Things to remember](quick-reference.md#things-to-remember): a checklist of
everything that's gone wrong on a real run so far.

## Lessons from the first build

These came from the first build and run of Level 2. The guides now cover
each one, but they're worth knowing before you start.

- **Keep every password in one place.** Building Rimeport sets eight
  passwords. On the first build they were kept in each VM's description in
  VMware, and after a short break they were hard to remember. The setup guide
  now starts with a [password list](00-setup.md#keep-your-passwords-in-one-place).
- **Set the same time zone everywhere.** Two machines were left on Pacific
  time while the rest used Eastern, so the times written down while saving
  logs didn't line up. Check each machine with `Get-TimeZone`, and write the
  zone next to every time in your notes.
- **Know which account you're typing.** Joining the domain wants DC01's
  Administrator password, not the joining computer's own. And the sign-in
  screen offers the last account used, often Administrator. Choose **Other
  user** and type the full name, like `RIMEPORT\responder`.
- **Take screenshots from your real computer.** Copying a screenshot out of
  DC01 didn't work. Press **Ctrl + Alt**, then **Windows key + Shift + S** on
  your real computer, and drag a box around the VM window.

## Same answer, another tool

Wherever a second tool fits, a lab does the same task twice: once with
Windows' built-in tools, and once with a tool responders use, starting with
Eric Zimmerman's EvtxECmd and Timeline Explorer in Lab 6. You record whether
the answers match, how long each took, and what was easy or annoying. The
results go on the [tool bench](../tool-bench.md).

## Scripts

Level 2 uses three short PowerShell scripts in [`scripts/`](scripts/). Two set
up Rimeport's accounts and shared folders, instead of hundreds of clicks, and
`Test-Rimeport.ps1` checks that each machine is ready before a lab. They're
commented and plain. **Read a script before you run it**, every time,
including these.
