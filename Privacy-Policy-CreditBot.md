# CreditBot Privacy Policy

**Last Updated: December 20, 2026**

CreditBot is a bot built for the Root platform. It gives community members a virtual credits balance that they can earn with a daily reward, send to other members, compare on a ranking, and spend in a tools store (a 30-day license for a developer-made tool). Credits are a virtual points system with no real-world monetary value.

By installing or using CreditBot, you acknowledge the practices described in this Privacy Policy.

---

## 1. Scope

This policy covers information handled by CreditBot inside a Root community where it is installed. Root may separately collect and process information under its own terms and privacy policy.

---

## 2. Information We Handle

### 2.1 Member information

- Root user ID
- Username (shown by Root, saved when a member uses `/daily`)
- Credits balance
- Number of `/daily` claims, current daily streak, and the time of the last claim
- Date the account was created in CreditBot
- Whether the member is still in the community (used to hide former members from rankings)
- The date a member joined the community (read from Root to apply the 7-day rule for `/send` and `/daily`)

### 2.2 Tool purchases

When a member buys a tool with `/cb buy`, CreditBot saves the purchase (member ID, tool, price, time, and status). To activate the tool, CreditBot sends the following to the developer's license service (see section 5):

- Root user ID and community ID
- The tool purchased, the number of days purchased, and a purchase number
- When a member uses `/cb link`, the activation code they typed

When the tool itself is activated and checked, the license service also keeps a one-way fingerprint (a SHA-256 hash) of the device it runs on, linked to the member's Root user ID, so that a license works on one device at a time. The fingerprint cannot be turned back into the device's identifiers.

### 2.3 Transfer history

When a member sends credits, CreditBot saves the sender ID, receiver ID, amount, and time.

### 2.4 Community information

- Community ID and name
- Member count
- Selected bot language
- Totals shown to the owner by `/stats` (accounts, daily claims, total credits, transfers)

### 2.5 Messages

CreditBot receives channel messages through Root but only acts on its own commands: `/credit`, `/send`, `/daily`, `/profile`, `/top`, `/help`, `/cb`, `/settings`, and `/stats`. The content of other messages is not read for any purpose and is not saved.

### 2.6 Diagnostic logs

CreditBot writes technical logs, such as command names, user IDs, channel IDs, community ID and name, amounts, and errors. Logs do not contain message text.

### 2.7 What we do not collect

Passwords, payment or bank details, government ID, email addresses, phone numbers, or real-world financial information.

---

## 3. How We Use Information

- Show and update credit balances
- Give the daily reward and calculate the daily streak
- Process transfers and keep a transfer history
- Show profiles and the ranking of the richest members
- Prevent abuse, such as repeated claims and new accounts farming rewards
- Sell and activate tool licenses that members buy with credits
- Show community statistics to the community owner
- Diagnose problems and keep the bot reliable

**We do not sell personal information, and we do not use it for advertising.**

---

## 4. Who Can See What

- Any member can see another member's balance, profile, and ranking by using the commands.
- The `/top` list shows usernames and balances of the richest members.
- Only the community owner can use `/settings` and `/stats`.
- The developer can view technical logs in the Root Developer Portal.

---

## 5. Storage and Sharing

CreditBot stores its data in the database provided by Root for the community. Each community has its own separate data, and data from one community is not shown in another.

**Tools store.** CreditBot does not send community or member data to servers outside Root, with one exception: when a member buys a tool or activates it with `/cb link`, CreditBot sends the information listed in section 2.2 to a license service operated by the developer (hosted on Cloudflare). The service uses it only to keep track of who bought a license, when it ends, and which device it is activated on (by that fingerprint), and to let the tool check that a license is valid. The developer may receive a copy of each purchase notice, which contains the tool, the Root user ID, the community ID, and the license end date. This information is not sold or shared with other third parties. The tools store is off unless the developer has set up the license service.

---

## 6. Retention

Data is kept while the bot is installed in the community, so that balances and history continue after updates and restarts. Information held by the license service is kept while a license is active and for a reasonable period afterwards for support and fraud prevention. What happens to stored data when the bot is removed from a community is governed by Root's platform and policies.

---

## 7. Security

- Credit changes are processed on the server, not in the member's browser or app.
- The identity of the member who sends a command comes from Root, not from the text of the message.
- Transfers and purchases cannot exceed a member's balance, and a daily reward cannot be claimed twice within 24 hours.
- Requests from CreditBot to the license service are digitally signed, and activation uses single-use codes.
- Owner-only commands are checked on the server.

No online service can be guaranteed to be completely secure.

---

## 8. Member Choices and Requests

Using CreditBot is voluntary. Members may stop using it or leave the community at any time. Members who leave are hidden from rankings, but their balance is not deleted and returns if they rejoin.

To ask a question or make a data request, contact the developer through the Root community where the bot is available.

---

## 9. Children's Privacy

CreditBot is not directed toward children. Use it only if you meet the minimum age required by Root.

---

## 10. Changes to This Policy

We may update this policy when CreditBot's features or data practices change. The **Last Updated** date at the top will change when we do.

---

## 11. Contact

**CreditBot**
Developer contact: [@1_k / amenayari226@gmail.com]
