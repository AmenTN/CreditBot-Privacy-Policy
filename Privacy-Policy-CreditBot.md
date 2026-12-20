# CreditBot Privacy Policy

**Last Updated: December 20, 2026**

CreditBot is a bot built for the Root platform. It gives the members of a community a virtual credits balance that they can earn, send to each other, compare on a ranking, and spend in a tools store. This policy explains how CreditBot works and what information it handles.

By installing or using CreditBot, you acknowledge the practices described here.

---

## 1. How CreditBot Works

**Credits are virtual.** They are points inside a community. They have no real-world monetary value, they cannot be bought with real money, and they cannot be exchanged for money.

**What members can do:**

| Command | What it does |
|---|---|
| `/daily` | Gives a random reward between 10$ and 100$, once every 24 hours. The top amounts are rare. Claiming on consecutive days (within 48 hours of the last claim) improves the chances of a bigger reward. The reward never exceeds 100$. |
| `/credit` and `/credit @member` | Shows your balance or another member's balance. |
| `/send <amount> @member` | Sends credits to another member. CreditBot does not set a maximum amount. |
| `/profile` and `/profile @member` | Shows a member's name, balance, rank in the community (for example Top #10), number of `/daily` claims, and daily streak. |
| `/top` | Shows the 10 members with the most credits. |
| `/cb buy 1500 root finder` | Spends 1,500$ to buy a 30-day license for **Root Finder**, a desktop program made by the developer of CreditBot. Root Finder is not part of Root. |
| `/cb link <code>` | Activates the license on the member's computer (see section 5). |
| `/help` | Lists the commands. |

**Rules that protect the community:**

- Members who joined the community less than 7 days ago cannot use `/daily`, `/send`, or `/cb buy`. They can still receive credits.
- A balance can never go below zero, a member cannot send credits to themselves, and a daily reward cannot be claimed twice within 24 hours.
- Members who leave the community are hidden from `/top` and from rankings. Their balance is kept and returns if they rejoin.

**For the community owner only:**

- `/settings` changes the language of CreditBot's replies (English, French, or Arabic).
- `/stats` shows the community's totals: number of members, accounts, `/daily` claims, total credits, and transfers.

---

## 2. Information We Handle

### 2.1 Member information

- Root user ID
- Username (saved when the member uses `/daily`)
- Credits balance, number of `/daily` claims, current daily streak, and time of the last claim
- When the member's CreditBot account was created
- Whether the member is still in the community
- The date the member joined the community (read from Root to apply the 7-day rule)

### 2.2 Transfers and purchases

- **Transfers:** sender ID, receiver ID, amount, and time.
- **Purchases:** member ID, tool, price, time, and status.

### 2.3 Community information

Community ID and name, member count, and the language chosen by the owner.

### 2.4 Messages

CreditBot receives channel messages through Root, but it only acts on its own commands (listed in section 1). The text of other messages is not read for any purpose and is not saved.

### 2.5 Diagnostic logs

CreditBot writes technical logs: command names, user IDs, channel IDs, community ID and name, amounts, and errors. Logs do not contain the text of chat messages.

### 2.6 License information (tools store only)

When a member buys or activates a tool, CreditBot sends information to the license service described in section 5, and the service keeps:

- The member's Root user ID and the community ID
- The tool purchased, the number of days purchased, and a purchase number
- The date the license ends
- The activation code the member typed with `/cb link` (single-use, expires after 10 minutes)
- A one-way fingerprint (SHA-256 hash) of the computer where the tool is activated

### 2.7 What we do not collect

Passwords, payment or bank details, government ID, email addresses, phone numbers, addresses, or real-world financial information.

---

## 3. How We Use Information

- Keep and update credit balances, daily rewards, and streaks
- Process transfers and purchases and keep their history
- Show profiles, rankings, and community statistics
- Sell and activate tool licenses, and check that a license is valid
- Prevent abuse, such as repeated claims and new accounts farming rewards
- Diagnose problems and keep CreditBot reliable

**We do not sell personal information, and we do not use it for advertising or to train AI models.**

---

## 4. Who Can See What

- Any member can see another member's balance, profile, and rank with the commands, and the 10 richest members with `/top`.
- Only the community owner can use `/settings` and `/stats`.
- The developer can view technical logs and the records held by the license service, to give support and prevent abuse.

---

## 5. Storage and Sharing

**Community data stays on Root.** CreditBot stores balances, history, and settings in the database Root provides for the community. Each community has its own data, and data from one community is not shown in another.

**License service.** CreditBot sends data outside Root in only one case: when a member buys a tool with `/cb buy` or activates it with `/cb link`, the member is asking for a license, and CreditBot sends the information in section 2.6 to a license service operated by the developer. The service is hosted on Cloudflare, which acts as the developer's service provider and may process the data in several countries.

- The service uses the data only to record who bought a license, when it ends, and which computer it is activated on, and to answer the question "is this license valid?" when the tool starts.
- Requests from CreditBot to the service are digitally signed, so nobody else can create licenses.
- **Root Finder itself** contacts the license service and sends only the device fingerprint. It receives no community data.
- The data is not sold or shared with anyone else.
- If the license service is not set up, the tools store is off and CreditBot sends nothing outside Root.

CreditBot does not send data to messaging apps, analytics services, or advertising services.

---

## 6. Retention and Removal

- **Inside Root:** data is kept while CreditBot is installed in the community, so balances and history continue after updates and restarts. If the community removes CreditBot, Root deletes the community's CreditBot data, and balances and history are not recoverable. A new installation starts from zero.
- **License service:** CreditBot cannot tell the license service that it was removed. Records stay there until the license has ended and the developer deletes them, or until a member or community owner asks for deletion (section 8). Removing CreditBot from a community does not cancel licenses members already bought.

---

## 7. Security

- Credit changes, transfers, and purchases are processed on the server, not on the member's device.
- The identity of the member who sends a command comes from Root, not from the text of the message.
- Transfers and purchases cannot exceed a balance, and the deduction and the record happen together, so credits are not lost or duplicated. If a purchase cannot be completed, the credits are returned.
- Activation codes are single-use and expire after 10 minutes. A license works on one computer at a time, and the license is checked every time Root Finder starts.
- Owner-only commands are checked on the server.

No online service can be guaranteed to be completely secure.

---

## 8. Member and Community Choices

Using CreditBot is voluntary. A member may stop using it or leave the community at any time.

A member or community owner may ask the developer to **delete** the records held by the license service, or to give information about them. To ask, contact the developer (section 11) with the Root user ID and community. After deletion, a license that was bought stops working.

---

## 9. Children's Privacy

CreditBot is not directed toward children. Use it only if you meet the minimum age required by Root.

---

## 10. Changes to This Policy

We may update this policy when CreditBot's features or data practices change. The **Last Updated** date at the top will change when we do.

---

## 11. Contact

**CreditBot**
Developer contact: [add your Root community link or username here]
