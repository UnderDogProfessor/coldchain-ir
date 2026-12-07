# Lab 10: The new admin, domain-wide

**Level:** 2, A small company
**Time:** about 90 minutes
**You need:** the five machines at their **rimeport-ready** snapshot, your
Kali VM, and your notes from [Lab 3](../level-1/03-a-new-account-appeared.md)
and [Lab 8](08-moving-sideways.md)

> **Not yet tested.** This lab is written but hasn't been run on the real
> network yet. Where it says what a record "should" show, that comes from
> Microsoft's, NetExec's and EvtxECmd's documentation and from the Lab 3 and
> Lab 8 runs. If yours differs, write down what you saw.

## The story

Rimeport reset Luis's password after Lab 9. A few days later, Priya looks at
who's in **Domain Admins**, the group that controls every machine in the
domain. There's a name she doesn't know: **svc-backup2**. It looks like
something IT would make. Nobody in IT made it.

She asks:

> "Who made it, when, and from which sign-in? And has anyone used it yet?"

In Lab 3 you answered the same question on one PC. This time the account
belongs to the whole domain.

How the intruder got an administrator's password is a story for a later lab.
Here you play that part yourself at DC01's keyboard, the way Lab 3 had you
play it on Dana's PC. Then the attacker on Kali tries the new account.

## What you'll learn

- A domain account's records are written on the **domain controller**, not
  on the PC where someone might look first.
- **4720** says an account was made. **4728** says it was added to a
  **global** group, such as Domain Admins. Lab 3's 4732 was a **local**
  group.
- How to follow the **Logon ID** from those records back to the sign-in that
  made them.
- What an administrator's sign-in from Kali looks like: `Pwn3d!` on Kali, and
  a **4672** next to the **4624** on each machine.

## Words you'll see

| Word | What it means |
|---|---|
| **Domain Admins** | A group in the domain. Its members are administrators on every Rimeport machine. |
| **4720** | "A user account was created." |
| **4728** | "A member was added to a security-enabled global group." Domain Admins is a global group. |
| **4732** | "A member was added to a security-enabled local group." You met it in Lab 3. |
| **4722**, **4724**, **4738** | "A user account was enabled", "An attempt was made to reset an account's password", "A user account was changed." They often come with a 4720. |
| **4672** | "Special privileges assigned to new logon." Written with a sign-in that gets powerful rights, such as an administrator's. |
| **Logon ID** | A number for one sign-in. Records made during that sign-in carry the same number, so you can follow them back to it. |
| **Subject** | In these records, the account that *did* the action. |

> **Before you start,** read [Things to remember](quick-reference.md#things-to-remember)
> in the quick reference. Each item there came from a real run going wrong.

## Keep notes like a responder

Copy the [Level 2 notes template](notes-template.md) into
`Documents\Rimeport notes\level-2\lab-10\`. Write the time, its time zone and
the machine for every step, including every command you run as the intruder
and on Kali. If you run a command again, write it down again. Number
screenshots `lab10-1.png`, `lab10-2.png`, and so on, and **save each one as a
file** on your real computer as you take it.

## Which account, where

| When you're | On | Sign in as |
|---|---|---|
| Setting up and investigating | DC01, FS01, WS-DSP-01, WS-IT-01 | `RIMEPORT\responder` |
| Playing the intruder (Part 2 only) | DC01 | `RIMEPORT\Administrator` |
| Being the attacker | Kali | your own Kali account |

This is the one lab where `RIMEPORT\Administrator` is used outside setup, so
that the intruder's records and yours are easy to tell apart. Its password is
in your password list. On every sign-in screen, choose **Other user** and
type the full name, with `RIMEPORT\` and a backslash. Check with `whoami`.

> **Stay safe.** Kali works **only** while it's on the **Rimeport** LAN
> segment, never on NAT or bridged. Everything here stays inside your own lab.

> **Don't clear the Security log on DC01.** Part 4 follows the new account
> back to the sign-in that made it. In Lab 3, clearing the log erased that
> sign-in.

---

## Part 1: Get ready (10 minutes)

1. Revert **all five** Windows machines to **rimeport-ready**, then start them
   in order: DC01, then FS01, then the three PCs.
2. Run the readiness check on each, as `RIMEPORT\responder`:

   ```
   powershell -ExecutionPolicy Bypass -File \\DC01\NETLOGON\Test-Rimeport.ps1
   ```

3. Put Kali on Rimeport at `10.20.99.50`, as in
   [Put Kali on Rimeport](quick-reference.md#put-kali-on-rimeport-from-lab-7),
   and check with `ping -c 3 10.20.10.10`.

### Is DC01 recording account changes?

As in Lab 3, making accounts and changing groups are two separate audit
settings. The readiness check doesn't look at either. On **DC01**, as
`RIMEPORT\responder`, in **Windows PowerShell (Admin)**:

```
whoami
auditpol /get /subcategory:"User Account Management"
auditpol /get /subcategory:"Security Group Management"
```

Each should say **Success** or **Success and Failure**. If one says **No
Auditing**, turn it on, and write down that you did and when:

```
auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable
auditpol /set /subcategory:"Security Group Management" /success:enable /failure:enable
```

📸 **Screenshot 1:** both settings on DC01. Save it as `lab10-1.png`.

Write down the time. That's your **starting line**. Sign `responder` out of
DC01.

## Part 2: Play the intruder (10 minutes)

On **DC01**, choose **Other user** and sign in as `RIMEPORT\Administrator`.
Open **Windows PowerShell (Admin)**. Write down the time before each command.

```
whoami
net user svc-backup2 "Lab-Only-2026!" /add /domain
net group "Domain Admins" svc-backup2 /add /domain
net group "Domain Admins" /domain
```

`whoami` should say `rimeport\administrator`. The first `net` line makes the
account in the domain. The second puts it in Domain Admins. The third lists
Domain Admins, so you can see it worked.

> This account is for the lab only, and its password means nothing. Going
> back to **rimeport-ready** removes it. Never do this on a network that
> isn't yours.

📸 **Screenshot 2:** the Domain Admins list with **svc-backup2** in it. Save it
as `lab10-2.png`.

Sign Administrator out of DC01.

## Part 3: The attacker tries it (5 minutes)

On **Kali**, write down the time (`date`), then try the new account on the
two servers:

```
nxc smb 10.20.10.10 10.20.10.20 -u svc-backup2 -p 'Lab-Only-2026!'
```

In Lab 8, Luis's account got `[+]` and no `Pwn3d!`. Note what NetExec
prints for each server this time.

📸 **Screenshot 3:** NetExec's answer for both servers. Save it as
`lab10-3.png`.

You're done being the attacker. Leave Kali running, but don't run anything
else on it.

## Part 4: Who made it? (20 minutes)

Sign in to **DC01** as `RIMEPORT\responder` and write down the time. In Event
Viewer, filter the Security log for **4720,4728**.

### The account: 4720

Find the **4720** for `svc-backup2`. Note:

- the time
- under **Subject**: **Account Name** and **Logon ID**
- under **New Account**: **Account Name** and **Security ID**

📸 **Screenshot 4:** the 4720. Save it as `lab10-4.png`.

### The group: 4728

Find the **4728** that put it in **Domain Admins**. Under **Member**, the
**Account Name** is written out in full, like
`CN=svc-backup2,CN=Users,DC=corp,DC=rimeport,DC=internal`. Check its
**Security ID** matches the one in the 4720. Note the **Group Name** and the
**Subject**'s **Logon ID**.

📸 **Screenshot 5:** the 4728 for Domain Admins. Save it as `lab10-5.png`.

You may see another 4728 for a different group at the same time. Read its
**Group Name** before you count it.

### Everything else in that minute

Change the filter to **4720-4740**. Which other records did DC01 write for
`svc-backup2` in the same minute? Lab 3's run on Dana's PC found a 4722, a
4738 and a 4724 next to the 4720. Compare.

### Back to the sign-in

Every one of these records has the same **Logon ID** under **Subject**. Find
the sign-in that started it: filter for **4624**, click the top record, use
**Find...**, and search for that Logon ID (for example `0x3E2A1C`). In the
4624 it's under **New Logon**. Note:

- the time, the **Account Name** and the **Logon Type**
- **Source Network Address**

📸 **Screenshot 6:** the 4624 with the matching Logon ID. Save it as
`lab10-6.png`.

## Part 5: Has it been used? (15 minutes)

Still on **DC01**, filter for **4624,4672**, then search for `svc-backup2`.
Then sign in to **FS01** as `RIMEPORT\responder` and do the same.

For each sign-in by `svc-backup2`, note:

- the time, **Logon Type**, **Authentication Package** and **Source Network
  Address**
- **Elevated Token**
- whether a **4672** sits next to it in the same second, with the same
  **Logon ID**

📸 **Screenshot 7:** a 4624 for `svc-backup2` on FS01 from `10.20.99.50`. Save
it as `lab10-7.png`.

📸 **Screenshot 8:** the 4672 that goes with it. Save it as `lab10-8.png`.

Compare with Luis's sign-in to FS01 in Lab 8. What's different?

### And on Dana's PC?

In Lab 3, the new account was on Dana's PC. Sign in to **WS-DSP-01** as
`RIMEPORT\responder` and filter its Security log for **4720,4728,4732**.
Is there anything for `svc-backup2`?

## Part 6: Same answer, another tool (15 minutes)

On **DC01** and **FS01**, as `RIMEPORT\responder`, open **Windows PowerShell
(Admin)** and collect the Security log. **Write down each hash.**

```
whoami
$dir = "$env:USERPROFILE\Documents\Evidence"
New-Item -ItemType Directory $dir -Force | Out-Null
wevtutil epl Security "$dir\$env:COMPUTERNAME-Security-lab10.evtx" /ow:true
Get-FileHash "$dir\$env:COMPUTERNAME-Security-lab10.evtx"
Copy-Item "$dir\$env:COMPUTERNAME-Security-lab10.evtx" \\FS01\Evidence\
```

If `wevtutil` says **Access is denied**, see the
[quick reference](quick-reference.md#quick-fixes).

On **WS-IT-01**, as `RIMEPORT\responder`:

```
New-Item -ItemType Directory C:\Cases\lab10 -Force | Out-Null
Copy-Item \\FS01\Evidence\DC01-Security-lab10.evtx, \\FS01\Evidence\FS01-Security-lab10.evtx C:\Cases\lab10\
Get-FileHash C:\Cases\lab10\*.evtx
$evtx = (Get-ChildItem C:\Tools -Recurse -Filter EvtxECmd.exe | Select-Object -First 1).FullName
& $evtx -d C:\Cases\lab10 --csv C:\Cases\lab10\csv --csvf lab10-security.csv
$tle = (Get-ChildItem C:\Tools -Recurse -Filter TimelineExplorer.exe | Select-Object -First 1).FullName
Start-Process $tle
```

Check each hash matches the one you wrote down. In Timeline Explorer, open
`C:\Cases\lab10\csv\lab10-security.csv`. The name `svc-backup2` sits in a
different column for each kind of record, so filter the one column that
holds the whole record:

1. Click **Edit Filter** at the bottom right and add **Payload**,
   **Contains**, `svc-backup2`.
2. Click **Time Created** to sort by time.
3. Drag **Computer** up to the grouping bar, then **Event Id**.

You now have the account's whole life in one list: made, added to Domain
Admins, then signing in from Kali, grouped by machine. **Time Created** is
in UTC.

📸 **Screenshot 9:** Timeline Explorer with `svc-backup2`'s records grouped by
computer. Save it as `lab10-9.png`.

---

## Questions

Write your answers in your notes, and say where you found each one: which
machine, which record.

1. Was DC01 recording account changes and group changes before you started?
2. Who made `svc-backup2`, and when? Which record says so?
3. Which sign-in made it? Give its Logon Type, the account and where it came
   from.
4. Which record says it was given admin rights, and in which group? Why is it
   a 4728 here when Lab 3's was a 4732?
5. Which other records did DC01 write for the new account in the same
   minute?
6. Has the account been used? Where, when, from which address, and what did
   NetExec print?
7. How is `svc-backup2`'s sign-in to FS01 different from Luis's in Lab 8?
8. Did Dana's PC record anything about `svc-backup2`? Why or why not?
9. In two sentences for Priya: who made the account, when, and has it been
   used? What should Rimeport do first?

📸 For any answer that isn't already in a screenshot, capture the record that
proves it and number it from 10 on.

<details>
<summary><strong>Hints</strong> (open if you're stuck)</summary>

- In Event Viewer, **Find...** searches only the records the filter shows, and
  only down from the record you've selected. Click the top record first.
- A Logon ID is only unique on one machine, for as long as it's running. Match
  it on DC01 only.
- In a 4720 or 4728, **Subject** is who did it. **New Account** or **Member**
  is who it was done to.
- If something doesn't line up, check the time zone on Kali and on each
  machine.

</details>

<details>
<summary><strong>Answers explained</strong> (try first)</summary>

This lab hasn't been run on the real network yet. These answers come from
Microsoft's, NetExec's and EvtxECmd's documentation and from the Lab 3 and
Lab 8 runs. Wherever yours differs, yours is the evidence: write it down.

**1. Most likely User Account Management yes; Security Group Management,
check.** Microsoft's audit policy recommendations list User Account
Management as on (Success) by Windows default, and give no default for
Security Group Management. On the Lab 8 run, DC01's log already held the
4720, 4722, 4724 and 4738 from when Luis's account was made in setup, so the
first was on then. If you had to turn one on in Part 1, say so: anything
before that moment would be missing.

**2. `RIMEPORT\Administrator`, at the time of your first `net user` line.**
The 4720's **Subject** is who made it, and **New Account** is the account
made. Microsoft lists 4720 as "A user account was created."

**3. Not yet tested. Expect Administrator's own sign-in at DC01's keyboard.**
Microsoft says the Logon ID helps "correlate this event with recent events"
that carry the same number. Follow it from the 4720 to a 4624 on DC01 whose
**New Logon** has that Logon ID. Microsoft's Logon Type 2 is "Interactive":
a user signed in at this computer. Through VMware's console, that's what an
intruder at the keyboard looks like. Write down the type yours shows.

**4. The 4728 for Domain Admins.** Microsoft lists 4728 as "A member was
added to a security-enabled global group." Domain Admins is a global group
in the domain, so DC01 writes a 4728. In Lab 3, Administrators was a local
group on one PC, so Dana's PC wrote a 4732. Microsoft's page for these group
records names **domain admins** among the "critical" groups to watch. The
**Member**'s **Security ID** is what proves it's the same account as the
4720.

**5. Not yet tested. Expect the same family as Lab 3:** a 4722 (enabled), a
4724 (password set) and one or more 4738s (changed), all with the same
Subject Logon ID. Microsoft's Events to Monitor list rates a 4724 as Medium,
and the others as Low.

**6. Not yet tested. Expect yes: on DC01 and FS01, from `10.20.99.50`, a
minute or so after it was made.** A member of Domain Admins is an
administrator on every machine, so NetExec should print `Pwn3d!` for both.
NetExec's documentation says `Pwn3d!` means the account is most likely a
local administrator. Each machine should show a 4624, Logon Type 3, from
`10.20.99.50`, and a **4672** with the same Logon ID. Microsoft says a 4672
is written when a new sign-in is given sensitive privileges. An ordinary
account like Luis's doesn't get one.

**7. The rights.** Both came from `10.20.99.50`. Luis's sign-in in Lab 8 had
no `Pwn3d!` and no 4672. `svc-backup2`'s should have both. Write down
**Elevated Token** for each too: Lab 8 left open why DC01 said **Yes** for
Luis. Compare what yours says now.

**8. Most likely nothing.** The account belongs to the domain, so the domain
controller made it and wrote the records. In Lab 3, the account was made on
Dana's PC itself. If a responder only looked at the PC, they'd find nothing,
and could wrongly think nothing happened.

**9. Something like:** "Someone signed in to the domain controller as
Administrator at [time] and made `svc-backup2`, put it in Domain Admins, and
a minute later the computer at `10.20.99.50` signed in with it to the
domain controller and the file server as an administrator. Disable
`svc-backup2` and change the Administrator password first, then find out how
someone got that password." Your times come from your notes.

**What these logs don't show:** how the intruder got Administrator's password,
and what `svc-backup2` did on each machine after it signed in.

</details>

---

## When you're done

- Check every time in your notes has its time zone, and every screenshot is
  saved as a file.
- **Kali:** shut it down. Before you put it back on NAT, go back to its
  **kali-nat** snapshot.
- **The Windows machines:** `svc-backup2` stays in Domain Admins until you go
  back to **rimeport-ready**. Do that before the next lab.

## What you learned

- A domain account's records are on the **domain controller**: **4720** when
  it's made, **4728** when it joins a global group like Domain Admins.
- The **Logon ID** under Subject leads back to the sign-in that did it.
- An administrator's sign-in comes with a **4672**, and NetExec prints
  `Pwn3d!`. An ordinary account's doesn't.
- Looking only at a PC would have missed all of it.

**Compare notes:** Shreyas's notes from his own run will be linked here once
he's run it.

**Tool bench:** add your comparison to the [tool bench](../tool-bench.md).

**Next:** Lab 11: Reconstruct the night, coming next. It puts several
machines' logs into one timeline.

## Sources

- Microsoft, "4720(S): A user account was created" (Subject, New Account,
  Attributes): <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4720>
- Microsoft, Appendix L, Events to Monitor (4728 "A member was added to a
  security-enabled global group"; 4720, 4722, 4738 and 4672 Low, 4724
  Medium): <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor>
- Microsoft, "4732(S): A member was added to a security-enabled local group"
  (Member Account Name is a distinguished name; domain admins among the
  critical groups to monitor): <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4732>
- Microsoft, "4722(S): A user account was enabled":
  <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4722>
- Microsoft, "4724(S, F): An attempt was made to reset an account's password":
  <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4724>
- Microsoft, "4738(S): A user account was changed":
  <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4738>
- Microsoft, "4672(S): Special privileges assigned to new logon" (written
  when a new sign-in gets sensitive privileges):
  <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4672>
- Microsoft, "4624(S): An account was successfully logged on" (Logon Type 2
  Interactive, 3 Network; Logon ID correlates with other records):
  <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4624>
- Microsoft, "Audit User Account Management" (4720, 4722, 4724, 4738 and
  others): <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-user-account-management>
- Microsoft, "Audit Security Group Management" (4728 among the global-group
  records): <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-security-group-management>
- Microsoft, audit policy recommendations (User Account Management on by
  Windows default; no default listed for Security Group Management):
  <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/audit-policy-recommendations>
- Microsoft, net user (`/add` with `/domain` makes the account in the
  domain): <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/net-user>
- Microsoft, Net group (`/add`, `/domain`):
  <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc754051(v=ws.11)>
- Microsoft, auditpol get and set: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol-get>,
  <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol-set>
- NetExec wiki, using credentials (`Pwn3d!` means most likely local admin):
  <https://www.netexec.wiki/getting-started/using-credentials>
- EvtxECmd's maps for 4720, 4728, 4624 and 4672 (each puts the account in a
  different column): <https://github.com/EricZimmerman/evtx/tree/master/evtx/Maps>
- Eric Zimmerman's tools (Timeline Explorer filters, groups and sorts):
  <https://ericzimmerman.github.io/>
- EvtxECmd on GitHub (`-d`, `--csv`, `--csvf`): <https://github.com/EricZimmerman/evtx>
