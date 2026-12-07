# My notes: Lab 9, Who touched the files

> ⚠️ Spoilers. Try [the lab](../../labs/level-2/09-who-touched-the-files.md) first.

**Date done:** 2026-12-06
**Machines:** FS01 (Windows Server 2025, build 26100), WS-DSP-01, WS-IT-01,
and my Kali Linux VM (the 2026.2 VMware image) at `10.20.99.50` on the
Rimeport LAN segment, with DC01 and WS-FIN-01 running

> **At a glance**
>
> - **The goal:** turn on file share auditing on FS01, then find out which
>   files the attacker touched with Luis's account.
> - **Auditing was off.** Every Object Access setting on FS01 said **No
>   Auditing** until I turned on File Share and Detailed File Share.
> - **What the attacker did:** listed Dispatch, copied the route plan and the
>   reefer checks, left `test.txt`, and was refused at Finance.
> - **One record per thing touched.** A 5145 names the file and what was
>   asked for: ReadData for the two copies, WriteData for `test.txt`, and
>   **Not granted** at Finance.
> - **NetExec leaves its own mark.** Every command opened the `svcctl` pipe to
>   check whether Luis was an administrator. Dana's visit didn't.
> - **Lab 8 stays a mystery.** Auditing only records from when it's turned on.

Screenshots are numbered in the order the lab asks for them. Each one sits
under the part where the lab first asks for it. Times are Eastern (EST):
Timeline Explorer's UTC times are five hours ahead of Event Viewer's for the
same records. Kali's clock lined up with the Windows machines.

---

## Part 1: Get ready

I didn't write down times for Part 1. The first time in my notes is turning
on auditing on FS01.

## Part 2: Turn on file share auditing

| # | Machine | Signed in as | What I did | Time (EST) |
|---|---|---|---|---|
| 1 | FS01 | `RIMEPORT\responder` | Checked `auditpol`, turned on File Share and Detailed File Share | 9:15 to 9:16 PM |

`whoami` said `rimeport\responder`. Before: every Object Access setting said
**No Auditing**, including **File Share** and **Detailed File Share**. After
the two `/set` lines, both said **Success and Failure**.

![auditpol on FS01, before and after](images/lab9-1.png)
*Screenshot 1: `auditpol` on FS01. Every Object Access setting says No
Auditing, then File Share and Detailed File Share say Success and Failure.*

## Part 3: What normal looks like

| # | Machine | Signed in as | What I did | Time (EST) |
|---|---|---|---|---|
| 2 | WS-DSP-01 | `RIMEPORT\dana.reyes` | Opened `\\FS01\Dispatch`, opened `route-plan-north-yard.csv` in Notepad, closed it | 9:19 to 9:20 PM |

## Part 4: The attacker comes back

The Kali terminal was my `kali` account this time, not root. `date` said
9:20:58 PM EST.

| # | Machine | Signed in as | What I did | Time (EST) |
|---|---|---|---|---|
| 3 | Kali | `kali` | `--share Dispatch --dir` | 9:21:18 PM |
| 4 | Kali | `kali` | `--get-file` the route plan and the reefer checks | 9:21:26 PM |
| 5 | Kali | `kali` | `--put-file test.txt` | 9:23:10 PM |
| 6 | Kali | `kali` | `--share Finance --dir` | 9:23:21 PM |
| 7 | Kali | `kali` | `--put-file test.txt`, again | 9:23:51 PM |
| 8 | Kali | `kali` | `--share Finance --dir`, again | 9:23:55 PM |

I only wrote down three Kali steps as I went. The times above come from
FS01's records, which logged six commands: I ran the upload and the Finance
attempt twice, and Screenshot 3 shows the second run of each.

### What's in Dispatch?

```
nxc smb 10.20.10.20 -u luis.ferreira -p 'Rimeport2026!' --share Dispatch --dir
```

Two files, 117 bytes each: `reefer-checks.csv`, last written October 29, and
`route-plan-north-yard.csv`, last written November 4 at 8:43 PM.

### Take a copy

Both files downloaded, and `cat` showed the three trucks in the route plan.

![NetExec on Kali: the Dispatch list and the two downloads](images/lab9-2.png)
*Screenshot 2: the Dispatch file list, then both files copied to Kali.*

### Can they write, and Finance

```
echo "write test" > test.txt
nxc smb 10.20.10.20 -u luis.ferreira -p 'Rimeport2026!' --share Dispatch --put-file test.txt test.txt
nxc smb 10.20.10.20 -u luis.ferreira -p 'Rimeport2026!' --share Finance --dir
```

NetExec printed `Created file test.txt on \\Dispatch\test.txt`, then for
Finance: `Error enumerating '*': STATUS_ACCESS_DENIED`.

![NetExec on Kali: the upload and the Finance attempt](images/lab9-3.png)
*Screenshot 3: `test.txt` created in Dispatch, and Finance refused with
STATUS_ACCESS_DENIED.*

## Part 5: Who opened the share?

On FS01, filtered for 5140: **16** records.

| Time (EST) | Account | From | Share |
|---|---|---|---|
| 9:19:11 PM | `dana.reyes` | `10.20.20.11` | `IPC$`, and Dispatch |
| 9:19:46 PM | `dana.reyes` | `10.20.20.11` | one more |
| 9:21:18 PM | `luis.ferreira` | `10.20.99.50` | `IPC$`, and Dispatch |
| 9:21:26 PM | `luis.ferreira` | `10.20.99.50` | three |
| 9:23:10 PM to 9:23:55 PM | `luis.ferreira` | `10.20.99.50` | two for each of the last four commands, Finance among them at 9:23:21 |

Every 5140 said Accesses: ReadData (or ListDirectory).

![A 5140 for luis.ferreira from 10.20.99.50](images/lab9-4.png)
*Screenshot 4: one of `luis.ferreira`'s 5140s at 9:21:18 PM, from
`10.20.99.50`, for `IPC$`.*

## Part 6: What did they touch?

On FS01, filtered for 5145: **33** records by 9:44 PM.

Dana's route plan at 9:19:54 PM asked for READ_CONTROL, SYNCHRONIZE, ReadData
(or ListDirectory), ReadEA and ReadAttributes, all granted.

The attacker's route plan at 9:21:26 PM asked for ReadData (or ListDirectory)
only, Access Mask `0x1`, granted.

![The 5145 for the route plan from 10.20.99.50](images/lab9-5.png)
*Screenshot 5: the 5145 for `route-plan-north-yard.csv` at 9:21:26 PM, from
`10.20.99.50`, asking for ReadData only.*

![The 5145 for test.txt](images/lab9-6.png)
*Screenshot 6: the 5145 for `test.txt` at 9:23:10 PM, WriteData (or AddFile),
granted.*

![The refused attempt on Finance](images/lab9-7.png)
*Screenshot 7: the 5145 at 9:23:21 PM, Audit Failure, Finance, ReadData and
ReadAttributes both Not granted.*

`test.txt` was still in Dispatch. `Get-Content` showed `write test`.

## Part 7: Same answer, another tool

| # | Machine | Signed in as | What I did | Time (EST) |
|---|---|---|---|---|
| 9 | FS01 | `RIMEPORT\responder` | Hashed `test.txt` | 9:48 PM |
| 10 | FS01 | `RIMEPORT\responder` | Exported the Security log and hashed it | 9:49 PM |
| 11 | WS-IT-01 | `RIMEPORT\responder` | Copied it over, checked the hash, EvtxECmd, Timeline Explorer | by 10:00 PM |

I couldn't find **Remote Host** in the grid, even scrolling all the way
across. The CSV did have it, filled in (`10.20.20.11:49710` for Dana), so I
set the filter with **Edit Filter** instead:
`[Event Id] = 5145 And [Remote Host] Contains 10.20.99.50`. That left 15
rows, grouped by **Payload Data2**:

| Payload Data2 | Count | When (UTC) |
|---|---|---|
| `Object: test.txt` | 4 | two at 02:23:10, two at 02:23:51 |
| `Object: svcctl` | 6 | one per command, 02:21:18 to 02:23:55 |
| `Object: route-plan-north-yard.csv` | 1 | 02:21:26 |
| `Object: reefer-checks.csv` | 1 | 02:21:26 |
| `Object: \` | 3 | 02:21:18, 02:23:21, 02:23:55 |

**Payload Data3** said `Unknown code` with raw codes wherever a record asked
for more than one thing, like `%%1541 | %%4416 | %%4423` for Dana's folder.
Event Viewer showed the names.

![Timeline Explorer, the attacker's 5145s grouped by file](images/lab9-8.png)
*Screenshot 8: Timeline Explorer, `5145` and Remote Host `10.20.99.50`,
grouped by Payload Data2: 15 rows.*

### Compare the two methods

| Method | Same answer? | Time it took | What was easy | What was annoying |
|---|---|---|---|---|
| Event Viewer, on FS01 | Yes | Not recorded | Every access by name, and **Not granted** plain to see | 33 5145s to page through, one at a time |
| EvtxECmd + Timeline Explorer, grouped by file | Yes, and it showed more | About 11 minutes from the export to Screenshot 8 | One row per thing touched, with a count: the `svcctl` checks and the repeated commands stood out at once | **Remote Host** wasn't in the grid; Payload Data3 said `Unknown code` |

---

## Questions

**1. What did FS01 write down about shared folders before Part 2? What
changed after?**

Nothing. On FS01, `auditpol` showed **No Auditing** for File Share, Detailed
File Share and every other Object Access setting. After the two `/set`
lines, both said **Success and Failure** (Screenshot 1, 9:16 PM).

**2. Can the new records tell me what the attacker did in Lab 8? Why or
why not?**

No. Auditing was off during Lab 8, and Windows only writes a record if the
setting is on when the thing happens. Whatever was opened in Dispatch in
Lab 8 is gone for good.

**3. How many 5140s did `luis.ferreira` make from `10.20.99.50`, for which
shares, and which command made each?**

Thirteen. FS01 had 16 5140s, and the three at 9:19 PM were Dana's. Each of
the six commands made two, `IPC$` and the share it used (Dispatch, or Finance
at 9:23:21 and 9:23:55), except the download at 9:21:26, which made three.
So it isn't once per session: one command, one session, three records.

**4. Which files did the attacker take? Which records show it, and what do
their Accesses say?**

`route-plan-north-yard.csv` and `reefer-checks.csv`, at 9:21:26 PM. One 5145
each on FS01, from `10.20.99.50`, Access Mask `0x1`, **ReadData (or
ListDirectory)**, granted (Screenshot 5). The record says the account asked
to read and Windows said yes. Kali's screen is what says the whole file was
copied (Screenshot 2).

**5. Did the attacker change anything in Dispatch? Which record shows it,
and what can't that record tell me?**

Yes, it added `test.txt`. The 5145 at 9:23:10 PM asked for **WriteData (or
AddFile)**, `0x2`, granted (Screenshot 6), and there are two more from the
second upload at 9:23:51. The record can't say what was written. The file
can: `write test`, SHA-256 `6CDFDD84...EEEFF`, which is exactly what Kali's
`echo` writes. The only records for the route plan and the reefer checks
are the two reads at 9:21:26.

**6. What happened when the attacker tried Finance? Which event ID, and
which part of the record says it was refused?**

NetExec got `STATUS_ACCESS_DENIED`. On FS01, a **5145** at 9:23:21 PM,
**Keywords: Audit Failure**, Share Name `\\*\Finance`, Relative Target Name
`\`. **Access Check Results** says **Not granted** for ReadData and
ReadAttributes (Screenshot 7). There was a 5140 for Finance at the same
second, so the share connection itself was logged. The refusal is the 5145.
The second try at 9:23:55 was refused the same way.

**7. How was Dana's visit different from the attacker's?**

The address: `10.20.20.11`, her PC, against `10.20.99.50`. What was asked
for: Notepad asked for five rights on the route plan, NetExec only for
ReadData. And the pipe: Dana's `IPC$` records were `srvsvc`, the attacker's
were `svcctl`, once per command. That's NetExec asking the Service Control
Manager for full access after each sign-in to see if Luis is an
administrator. File Explorer doesn't do that.

**8. Did Event Viewer and Timeline Explorer show the same files and counts?**

Yes. The records I opened in Event Viewer (9:21:26, 9:23:10, 9:23:21) are
the same rows in Timeline Explorer at 02:21:26, 02:23:10 and 02:23:21 UTC.
Timeline Explorer showed more at a glance: 15 of FS01's 33 5145s were the
attacker's, and grouping showed the six `svcctl` checks and the commands I'd
run twice. Event Viewer was clearer for each record, since it names every
access.

**9. Two sentences for Priya: what did the attacker do with Luis's account
this afternoon, and what should Rimeport do now?**

> Between 9:21 and 9:24 PM, a computer that isn't ours (`10.20.99.50`) used
> Luis's account to list the Dispatch folder, copy the route plan and the
> reefer checks, and leave a file called `test.txt`, and it was refused at
> Finance twice. Reset Luis's password now, keep `test.txt` and FS01's log as
> evidence, and treat the route plan and reefer checks as in someone else's
> hands.

## What stood out

- 5145 was a lot noisier than 5140: 33 against 16, for a few minutes of
  activity.
- The attacker's tool asked for exactly one right per file. Notepad asked
  for five. The fewer rights, the less it looked like a person.
- The `svcctl` check is NetExec's own fingerprint. It's how NetExec decides
  whether to print `Pwn3d!`, and it left a record on every command.

## Still open

- `route-plan-north-yard.csv` was last written November 4 at 8:43 PM, the
  evening of my Lab 6 run. I don't know what wrote it then, and with
  auditing off, FS01 can't say.

## What I'd do differently next time

- Write down every Kali command as I run it, including repeats. I ran two
  commands twice and only found out from FS01's records.
- Count the 5140s by time, not from the first impression: my first count was
  14, and it's 13.
- Write down the times in Part 1, and the source address next to every
  record I copy into my notes.

## What didn't match the lab page

- **Remote Host** wasn't in Timeline Explorer's grid. **Edit Filter** worked.
- Payload Data3 said `Unknown code` when a record listed several accesses.
- The lab expected one 5140 per session. The download made three.
- The lab expected Finance's refusal might be a 5140. The 5140 was there,
  but the refusal was a 5145 with **Not granted**.

## Evidence files

The log stays in `C:\Cases\lab9` on WS-IT-01, and `test.txt` stays in
Dispatch on FS01.

| File | From | SHA-256 when collected | SHA-256 after copying | Match? |
|---|---|---|---|---|
| `FS01-Security-lab9.evtx` | FS01 | `37FA50B2C597D9EE7D3F4BC72E14B3A2819DA155D4D1549956C07342CF0D5656` | `37FA50B2C597D9EE7D3F4BC72E14B3A2819DA155D4D1549956C07342CF0D5656` | Yes |
| `test.txt` | FS01, `C:\Shares\Dispatch` | `6CDFDD8426669AFF5BF2A3A547DC9EE411FA18489979AF390ADEE5AA5C0EEEFF` | not copied | |

## Screenshots

| # | File | Lab part | What it shows |
|---|---|---|---|
| 1 | `lab9-1.png` | Part 2 | `auditpol` on FS01 before and after |
| 2 | `lab9-2.png` | Part 4 | NetExec: the Dispatch file list and the two downloads |
| 3 | `lab9-3.png` | Part 4 | NetExec: `test.txt` uploaded, Finance refused |
| 4 | `lab9-4.png` | Part 5 | A 5140 for `luis.ferreira` from `10.20.99.50`, `IPC$` |
| 5 | `lab9-5.png` | Part 6 | The 5145 for the route plan, ReadData only |
| 6 | `lab9-6.png` | Part 6 | The 5145 for `test.txt`, WriteData |
| 7 | `lab9-7.png` | Part 6 | The Finance refusal, Audit Failure, Not granted |
| 8 | `lab9-8.png` | Part 7 | Timeline Explorer, the attacker's 5145s grouped by file |
