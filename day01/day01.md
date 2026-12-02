Day 1: Windows User Accounts & Event Logs

Room: Advent of Cyber 2026, Day 1
Platform: TryHackMe
Focus: Blue Team – Finding suspicious user accounts on Windows

Overview

Today’s room was about finding a suspicious user account on a Windows computer, just like a SOC analyst does.

The main goal was to check user accounts, find who has admin access, review login activities, and identify anything unusual.

Concepts
1. Types of User Accounts
Standard User: Can use the computer, run apps, and manage personal files but cannot make major system changes.
Administrator: Has more control. Can install software, change system settings, and manage other user accounts.
2. User Groups
Users Group: Contains normal users with limited permissions.
Administrators Group: Contains users with higher permissions and almost full control over the system.

It is important to check who belongs to the Administrators group because unnecessary admin access can be a security risk.

3. Built-in Accounts
Administrator: A special account used for system management and recovery.
Guest: An account designed for temporary users.

These accounts are usually disabled or not used. If they suddenly become active, we should investigate them.

4. Tools Used
Local Users and Groups: Helps us see all user accounts on the computer, check their group membership, and find out whether an account is disabled.
Event Viewer: Helps us check system activity and login records.

We can filter Event Viewer using Event IDs to find specific activities quickly.

5. Important Event IDs
Event ID	Meaning
4720	A new user account was created
4624	A user successfully logged in
Investigation Steps
First, check all the user accounts on the Windows machine.
Check which users have administrator permissions.
Look for newly created accounts using Event ID 4720.
Check successful login activities using Event ID 4624.
Compare the findings with available information, such as messages or notices.
If an account looks suspicious, disable it instead of deleting it. This helps preserve evidence for further investigation.
Key Takeaways
Always check who has administrator access.
Keep an eye on newly created user accounts.
Check login activities to find anything unusual.
Disable suspicious accounts instead of deleting them.
Be careful while checking dates and timestamps because different formats can cause confusion.
Never guess during an investigation. Always check the evidence before making a decision.
My Learning

The most useful thing I learned today was how different Windows tools help in an investigation.

Local Users and Groups tells us which accounts exist and what permissions they have.

Event Viewer tells us what happened on the system and when it happened.

My biggest takeaway is that a good investigation requires patience, careful checking, and evidence.

Day 1 completed! 🎄
