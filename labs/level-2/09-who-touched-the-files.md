# Lab 9: Who touched the files

**Level:** 2, A small company
**Time:** about 90 minutes
**You need:** the five machines at their **rimeport-ready** snapshot, your
Kali VM, and your notes from [Lab 6](06-meet-the-network.md) and
[Lab 8](08-moving-sideways.md)

> **Not yet tested.** This lab is written but hasn't been run on the real
> network yet. Where it says what a record "should" show, that comes from
> Microsoft's, NetExec's and EvtxECmd's documentation and from the Lab 6 to
> Lab 8 runs. If yours differs, write down what you saw.

## The story

At the end of Lab 8, you told Priya the logs couldn't say whether anything in
the Dispatch folder was opened or changed. Rimeport had never turned on file
share auditing.

Priya decides to watch for one afternoon before she resets Luis's password,
to learn what the attacker is after. It's a gamble: while you watch, they can
act. She asks:

> "Turn on file share auditing on FS01. If they come back, I want to know
> which files they touched."

They come back.

## What you'll learn

- How to turn on **file share auditing** with `auditpol`, and check it's on.
- What **5140** (a shared folder was opened) and **5145** (a file or folder
  in it was asked for) show: who, from where, which file, and what they
  wanted to do with it.
- What a normal visit to a shared folder looks like, so the attacker's
  stands out.
- What a refused attempt looks like in the log.
- What auditing **can't** do: tell you about anything that happened before
  it was turned on.

## Words you'll see

| Word | What it means |
|---|---|
| **Auditing** | Telling Windows which actions to write down in the Security log. `auditpol` shows and changes it. |
| **5140** | "A network share object was accessed." Someone opened a shared folder over the network. |
| **5145** | "A network share object was checked to see whether client can be granted desired access." One record for a file or folder someone asked for inside a share, and what they wanted to do with it. |
| **Relative Target Name** | In a 5145, the file or folder inside the share. |
| **Accesses** | In a 5145, what they asked to do. **ReadData (or ListDirectory)** is reading a file or listing a folder. **WriteData (or AddFile)** is writing to a file or making a new one in a folder. **DELETE** is deleting it. |
| **`IPC$`** | A special share Windows makes for its own connections between machines (Microsoft calls them named pipes), not for files. NetExec listed it in Lab 8. |
| **Audit Success** and **Audit Failure** | The two kinds of Security record: it worked, or it was refused. |

> **Before you start,** read [Things to remember](quick-reference.md#things-to-remember)
> in the quick reference. Each item there came from a real run going wrong:
> the wrong account, a typo in a command, a missing time zone, a screenshot
> that was never saved.

## Keep notes like a responder

Copy the [Level 2 notes template](notes-template.md) into
`Documents\Rimeport notes\level-2\lab-9\`. Write the time, its time zone and
the machine for every step, including every command you run on Kali and
every step you take as Dana. Number screenshots `lab9-1.png`, `lab9-2.png`,
and so on, and **save each one as a file** on your real computer as you take
it.

## Which account, where

| When you're | On | Sign in as |
|---|---|---|
| Setting things up and investigating | DC01, FS01, WS-IT-01 | `RIMEPORT\responder` |
| Being Dana | WS-DSP-01 | `RIMEPORT\dana.reyes` |
| Being the attacker | Kali | your own Kali account |

On every Windows sign-in screen, don't click the account it offers (often
Administrator). Choose **Other user** instead, and type the full name, with
`RIMEPORT\` and a backslash. To check, open PowerShell and run `whoami`.

> **Stay safe.** Kali works **only** while it's on the **Rimeport** LAN
> segment, never on NAT or bridged. Everything here stays inside your own lab.

---

## Part 1: Get ready (10 minutes)

1. Revert **all five** Windows machines to **rimeport-ready**, then start them
   in order: DC01, then FS01, then the three PCs.
2. Run the readiness check on **each** of the five, as `RIMEPORT\responder`,
   as in Lab 8 Part 1:

   ```
   powershell -ExecutionPolicy Bypass -File \\DC01\NETLOGON\Test-Rimeport.ps1
   ```

3. Going back to **rimeport-ready** put back Luis's old password, so give him
   the weak one again. On **DC01**, as `RIMEPORT\responder`, in an admin
   PowerShell window, run this and type `Rimeport2026!`:

   ```
   Set-ADAccountPassword luis.ferreira -Reset -NewPassword (Read-Host -AsSecureString 'New password for luis.ferreira')
   ```

   Write down the time. This is your own step, not the attacker's. If you
   didn't go back to **rimeport-ready** after Lab 8, his password is still
   `Rimeport2026!`, so skip this step.
4. Put Kali on Rimeport at `10.20.99.50`, as in
   [Put Kali on Rimeport](quick-reference.md#put-kali-on-rimeport-from-lab-7),
   and check:

   ```
   ip -4 address show
   ping -c 3 10.20.10.20
   ```

5. Write down the time. That's your **starting line**.

## Part 2: Turn on file share auditing (10 minutes)

On **FS01**, as `RIMEPORT\responder`, open **Windows PowerShell (Admin)**.

First, look at what FS01 writes down now about shared folders:

```
whoami
auditpol /get /category:"Object Access"
```

Find the two lines named **File Share** and **Detailed File Share**, and
write down what each says. If they say **No Auditing**, that's why Lab 8
couldn't answer Priya.

Now turn both on, for success and failure, and check again:

```
auditpol /set /subcategory:"File Share" /success:enable /failure:enable
auditpol /set /subcategory:"Detailed File Share" /success:enable /failure:enable
auditpol /get /subcategory:"File Share"
auditpol /get /subcategory:"Detailed File Share"
```

Both should now say **Success and Failure**. Write down the time: nothing
before it can be in the new records.

📸 **Screenshot 1:** the PowerShell window with the settings before and after.
Save it as `lab9-1.png`.

**File Share** writes a **5140** when someone opens a shared folder.
**Detailed File Share** writes a **5145** for each file or folder they ask
for in it. Microsoft says the second one can make a lot of records on a busy
file server. Rimeport's is quiet, so it's fine here.

## Part 3: What normal looks like (10 minutes)

To spot the attacker, first see what a real visit looks like. You'll do
what Dana did in Lab 6.

On **WS-DSP-01**, sign `responder` out if it's still signed in from Part 1.
Then choose **Other user** and sign in as `RIMEPORT\dana.reyes` (her password
is in your password list). Write down the time at each step.

1. Open File Explorer, type `\\FS01\Dispatch` in the address bar, and press
   Enter.
2. Right-click `route-plan-north-yard.csv`, choose **Open with**, then
   **Notepad**. Read it, then close Notepad.
3. Sign out.

## Part 4: The attacker comes back (15 minutes)

Everything in this part happens on **Kali**. Write down the time just before
each command, with its time zone (`date` prints both). Make a folder for
what you take, so it all lands in one place:

```
mkdir -p ~/lab9 && cd ~/lab9
date
```

### What's in Dispatch?

```
nxc smb 10.20.10.20 -u luis.ferreira -p 'Rimeport2026!' --share Dispatch --dir
```

`--share` picks the share, and `--dir` lists what's in it. Note each file's
name and size.

### Take a copy

```
nxc smb 10.20.10.20 -u luis.ferreira -p 'Rimeport2026!' --share Dispatch --get-file route-plan-north-yard.csv route-plan-north-yard.csv --get-file reefer-checks.csv reefer-checks.csv
cat route-plan-north-yard.csv
```

Each `--get-file` names the file on FS01, then the name to save it as on
Kali. The attacker now has Rimeport's route plan and reefer checks.

📸 **Screenshot 2:** the file list and the two downloads. Save it as
`lab9-2.png`.

### Can they write?

Attackers often check whether they can leave a file behind. Make a small one
on Kali, and put it in Dispatch:

```
echo "write test" > test.txt
nxc smb 10.20.10.20 -u luis.ferreira -p 'Rimeport2026!' --share Dispatch --put-file test.txt test.txt
```

`--put-file` names the file on Kali first, then the name to give it on FS01.

### Try Finance

```
nxc smb 10.20.10.20 -u luis.ferreira -p 'Rimeport2026!' --share Finance --dir
```

In Lab 8, NetExec said Luis had no access to Finance. Write down exactly what
it says this time.

📸 **Screenshot 3:** the upload and the Finance attempt. Save it as
`lab9-3.png`.

You're done being the attacker. Leave Kali running, but don't run anything
else on it.

## Part 5: Who opened the share? (10 minutes)

Sign in to **FS01** as `RIMEPORT\responder` and write down the time. In Event
Viewer, filter the Security log for **5140**.

You should find records for Dana's visit and for the attacker's. For each
one, note:

- the time
- **Account Name** (under Subject)
- **Source Address** (under Network Information)
- **Share Name** (under Share Information)

Match each one to a step in your notes. How many 5140s did `luis.ferreira`
make from `10.20.99.50`, and for which shares? You may also see records for
`IPC$`. Note them too.

📸 **Screenshot 4:** one of `luis.ferreira`'s 5140s from `10.20.99.50`. Save it
as `lab9-4.png`.

## Part 6: What did they touch? (15 minutes)

Still on **FS01**, filter for **5145**. Click the top record, then use
**Find...** to search for `10.20.99.50`.

For each of the attacker's 5145s, note:

- the time
- **Relative Target Name**: the file or folder
- **Accesses**: what they asked to do with it
- **Access Check Results**: whether Windows said yes

Line them up with your Kali commands. Which files did they read? What did
they write?

📸 **Screenshot 5:** a 5145 for one of the two files the attacker took. Save
it as `lab9-5.png`.

📸 **Screenshot 6:** the 5145 for `test.txt`. Save it as `lab9-6.png`.

Now find what happened at Finance. Open **Filter Current Log** again, clear
the event ID box, and under **Keywords** tick **Audit Failure**. Look at the
time of your Finance command. Which event ID is it, and what does it say?

📸 **Screenshot 7:** the refused attempt on Finance. Save it as `lab9-7.png`.

Last, look in the folder itself. In the PowerShell window on FS01, list
Dispatch, read `test.txt` and fingerprint it. **Write down the hash**: it's
evidence now, so read it rather than opening it in an editor.

```
Get-ChildItem C:\Shares\Dispatch
Get-Content C:\Shares\Dispatch\test.txt
Get-FileHash C:\Shares\Dispatch\test.txt
```

Is `test.txt` there, and when was it last written? The 5145 said a file was
written. Only the file itself says what's in it.

Then look at Dana's 5145s from `10.20.20.11` the same way. How many did her
one visit make, and for which files and folders?

## Part 7: Same answer, another tool (15 minutes)

On **FS01**, as `RIMEPORT\responder`, open **Windows PowerShell (Admin)** and
collect the Security log. **Write down the hash.**

```
whoami
$dir = "$env:USERPROFILE\Documents\Evidence"
New-Item -ItemType Directory $dir -Force | Out-Null
wevtutil epl Security "$dir\$env:COMPUTERNAME-Security-lab9.evtx" /ow:true
Get-FileHash "$dir\$env:COMPUTERNAME-Security-lab9.evtx"
Copy-Item "$dir\$env:COMPUTERNAME-Security-lab9.evtx" \\FS01\Evidence\
```

`whoami` should say `rimeport\responder`. If `wevtutil` says **Access is
denied**, see the [quick reference](quick-reference.md#quick-fixes).

You're in the logs too now. Copying into `\\FS01\Evidence` and, next, copying
it to WS-IT-01 open a shared folder, so FS01 will write 5140s and 5145s for
`responder`. They come after the export, so they aren't in this file.

On **WS-IT-01**, as `RIMEPORT\responder`:

```
New-Item -ItemType Directory C:\Cases\lab9 -Force | Out-Null
Copy-Item \\FS01\Evidence\FS01-Security-lab9.evtx C:\Cases\lab9\
Get-FileHash C:\Cases\lab9\*.evtx
$evtx = (Get-ChildItem C:\Tools -Recurse -Filter EvtxECmd.exe | Select-Object -First 1).FullName
& $evtx -d C:\Cases\lab9 --csv C:\Cases\lab9\csv --csvf lab9-security.csv
$tle = (Get-ChildItem C:\Tools -Recurse -Filter TimelineExplorer.exe | Select-Object -First 1).FullName
Start-Process $tle
```

Check the hash matches the one you wrote down. In Timeline Explorer, open
`C:\Cases\lab9\csv\lab9-security.csv`, then:

1. Type `5145` in the box under **Event Id**.
2. Type `10.20.99.50` in the box under **Remote Host**. It's off the right
   edge of the window at first: scroll right past **Map Description** and
   **User Name** to find it.
3. Drag **Payload Data2** up to the grouping bar. That column holds the file
   or folder, shown as `Object: ...`.

Each group is one thing the attacker touched, with a count. **Payload Data3**
shows what they asked to do, and **Payload Data1** the share. Then change
**Remote Host** to `10.20.20.11` to see Dana's visit the same way.

For these records, the account is in **User Name**. That's different from
the sign-ins in Labs 6 to 8, where the name was in **Payload Data1**: each
kind of record has its own map of columns. **Time Created** is in UTC.

📸 **Screenshot 8:** Timeline Explorer with the attacker's 5145s grouped by
file. Save it as `lab9-8.png`.

---

## Questions

Write your answers in your notes, and say where you found each one: which
machine, which record.

1. What did FS01 write down about shared folders before Part 2? What changed
   after?
2. Can the new records tell you what the attacker did in Lab 8? Why or why
   not?
3. How many 5140s did `luis.ferreira` make from `10.20.99.50`, for which
   shares, and which of your commands made each?
4. Which files did the attacker take? Which records show it, and what do
   their **Accesses** say?
5. Did the attacker change anything in Dispatch? Which record shows it, and
   what can't that record tell you?
6. What happened when the attacker tried Finance? Which event ID was it, and
   which part of the record says it was refused?
7. How was Dana's visit different from the attacker's? Compare the address,
   the number of records and what was touched.
8. Did Event Viewer and Timeline Explorer show the same files and counts?
9. In two sentences for Priya: what did the attacker do with Luis's account
   this afternoon, and what should Rimeport do now?

📸 For any answer that isn't already in a screenshot, capture the record that
proves it and number it from 9 on.

<details>
<summary><strong>Hints</strong> (open if you're stuck)</summary>

- In Event Viewer, **Find...** searches only the records the filter shows, and
  only down from the record you've selected. Click the top record first.
- Each NetExec command signs in again, as Lab 8 showed. Match records to
  commands by time.
- A 5145 can list more than one access in **Accesses**. Read them all.
- If something doesn't line up, check the time zone on Kali and on FS01.

</details>

<details>
<summary><strong>Answers explained</strong> (try first)</summary>

This lab hasn't been run on the real network yet. These answers come from
Microsoft's, NetExec's and EvtxECmd's documentation and from the Lab 8 run.
Wherever yours differs, yours is the evidence: write it down.

**1. Most likely No Auditing for both, then Success and Failure.** Lab 8's
answers took it that file share auditing was off, but nobody checked until
now. Microsoft's audit policy recommendations don't list a Windows default
for either, so what FS01 printed before Part 2 is your answer.

**2. No.** Windows writes a record when something happens, and only if the
setting is on at that moment. Auditing was off during Lab 8, so there's
nothing to find, and nothing can bring it back. What the attacker did in
Dispatch in Lab 8 stays unknown. That's why responders turn auditing on
before they need it.

**3. Not yet tested. Expect one for Dispatch for each of the three Dispatch
commands, and one for Finance, refused.** Microsoft's page for 5140 says it's
written "once per session", when the folder is first opened. Each NetExec
command is a new sign-in, so a new session. You may also see 5140s for
`IPC$`: Microsoft says Windows makes that share for connections to named
pipes. If your count is different, the same page also says the event is
written every time a share is accessed: write down what you see.

**4. `route-plan-north-yard.csv` and `reefer-checks.csv`.** Expect a 5145 for
each, from `10.20.99.50`, with **ReadData (or ListDirectory)** in
**Accesses**. For a file, Microsoft says that's the right to read its data.
Read the event's name carefully: a 5145 says the account **asked for** that
access and Windows said yes. It doesn't say how much was read. Your Kali
notes, and the copies on Kali, say the whole file was taken.

**5. Yes: it added `test.txt`.** Expect a 5145 for `test.txt` with **WriteData
(or AddFile)**. For a file, that's the right to write to it. For a folder,
it's the right to make a new file in it. The record doesn't say what was
written. Only the file does: it says `write test`. It's still in Dispatch,
so Rimeport should keep a copy as evidence before anyone deletes it.

**6. Not yet tested.** Look for an **Audit Failure** at the time of your
Finance command and write down its event ID. Microsoft says 5145 failures are
written only when access is refused at the **share** level, not by the
folder's own permissions. The shares script gives share access to Finance
only to Domain Admins and the Finance team, and Luis is in neither, so
Windows should refuse him at the share. The refusal shows in **Access Check
Results** for a 5145, and in the record's **Keywords** as Audit Failure.

**7. Not yet tested.** The address is the clearest difference: Dana's
records come from `10.20.20.11`, her PC, and the attacker's from
`10.20.99.50`. Then what was touched: Dana opened the folder and one file.
The attacker listed the folder, took two files, left a new one and tried
Finance. File Explorer may make more 5145s than you expect for one visit.
Count them, and note which files and folders it asked for.

**8. Expect yes.** Grouping by **Payload Data2** puts each file in one row
with a count, so it's quicker to see everything the attacker touched.
EvtxECmd's map for 5145 puts the share in **Payload Data1**, the file in
**Payload Data2**, and the accesses in **Payload Data3**.

**9. Something like:** "This afternoon, a computer that isn't ours
(`10.20.99.50`) used Luis's account to list the Dispatch folder, copy the
route plan and the reefer checks, and leave a file called `test.txt`, and it
was turned away from Finance. Reset Luis's password now, keep a copy of
`test.txt` as evidence, and treat the route plan as seen by someone outside
Rimeport." Your times and file names come from your notes and records.

**What these logs still don't show:** whether anything was opened in Lab 8,
before auditing was on, and where the copied files went after they left
FS01.

</details>

---

## When you're done

- Check every time in your notes has its time zone, and every screenshot is
  saved as a file.
- **Kali:** shut it down. Before you put it back on NAT, go back to its
  **kali-nat** snapshot.
- **The Windows machines:** going back to **rimeport-ready** turns file share
  auditing off again, and removes `test.txt`. Until then, Luis's password is
  still `Rimeport2026!`.

## What you learned

- **File Share** auditing writes a **5140** when a shared folder is opened.
  **Detailed File Share** writes a **5145** for each file or folder asked
  for.
- A 5145 says who, from where, which file and what they asked to do with it.
  It doesn't say what was in the file.
- A real visit and an attacker's look different by **address** and by what
  they touched.
- A refused attempt can show up as an **Audit Failure**.
- Auditing only records from when it's turned on. Anything before that is
  gone.

**Compare notes:** Shreyas's notes from his own run will be linked here once
he's run it.

**Tool bench:** add your comparison to the [tool bench](../tool-bench.md).

**Next:** Lab 10: The new admin, domain-wide, coming next. It's Lab 3 again,
now on the domain controller.

## Sources

- Microsoft, "Audit File Share" (events 5140 and others; high volume on file
  servers): <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-file-share>
- Microsoft, "5140(S, F): A network share object was accessed" (once per
  session, when first accessed; Subject, Source Address, Share Name):
  <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-5140>
- Microsoft, "Audit Detailed File Share" (event 5145, every time a file or
  folder is accessed; volume can be high):
  <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-detailed-file-share>
- Microsoft, "5145(S, F): A network share object was checked to see whether
  client can be granted desired access" (Relative Target Name, Accesses,
  Access Check Results; ReadData, WriteData and DELETE; failures only when
  refused at the share level):
  <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-5145>
- Microsoft, audit policy recommendations (no Windows default listed for
  either setting): <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/audit-policy-recommendations>
- Microsoft, auditpol set (`/subcategory`, `/success`, `/failure`):
  <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol-set>
- Microsoft, auditpol get (`/subcategory`, `/category`):
  <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol-get>
- Microsoft, "IPC$ share and null session behavior" (the IPC$ share exists
  for named pipe connections): <https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/inter-process-communication-share-null-session>
- Microsoft, Set-ADAccountPassword (`-Reset` with `-NewPassword`):
  <https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adaccountpassword>
- NetExec wiki, get and put files (`--get-file` takes the remote path first,
  `--put-file` the local path first): <https://www.netexec.wiki/smb-protocol/get-and-put-files>
- NetExec's SMB options in its source (`--share`, default `C$`; `--dir`;
  `--get-file`; `--put-file`): <https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/smb/proto_args.py>
- Kali, NetExec package (version 1.5.1, which has `--dir`):
  <https://www.kali.org/tools/netexec/>
- EvtxECmd's map for 5140 (account in User Name, address in Remote Host,
  share in Payload Data1): <https://github.com/EricZimmerman/evtx/blob/master/evtx/Maps/Security_Microsoft-Windows-Security-Auditing_5140.map>
- EvtxECmd's map for 5145 (share in Payload Data1, file in Payload Data2,
  accesses in Payload Data3): <https://github.com/EricZimmerman/evtx/blob/master/evtx/Maps/Security_Microsoft-Windows-Security-Auditing_5145.map>
- Eric Zimmerman's tools (Timeline Explorer filters, groups and sorts):
  <https://ericzimmerman.github.io/>
- EvtxECmd on GitHub (`-d`, `--csv`, `--csvf`): <https://github.com/EricZimmerman/evtx>
