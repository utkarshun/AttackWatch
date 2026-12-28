# Bank of Maharashtra cyber fraud (December 2026)

*Based on public reports as of 28 December 2026. The investigation is ongoing and details may change.*

## What happened
According to police, ₹92.54 crore moved through 1,113 transactions to accounts at 57 banks between 14 and 17 December 2026.

## How it came to light
An account holder noticed an unauthorised debit of about ₹4.5 lakh and reported it. Police say a check of the bank's server then found an unfamiliar file.

## How (alleged)
Large payments use two people: a **maker** who creates and a **checker** who approves.

Reports say the attackers accessed the bank's database, created a user called TMPOS and changed user permissions, including the maker and checker split.

## What is not confirmed
- How the attackers first got in
- What the unfamiliar file did
- Who is responsible

## Money
The bank says it has credited back ₹90.06 crore to the two main affected accounts.

## What a SOC could watch for
| Alert | Why |
|---|---|
| New user or permission change without an approved request | Reports describe a new user and changed permissions |
| Sudden burst of bulk transfers | It may differ from the normal pattern |

## My takeaway
Two-person approval is not enough if the system enforcing it can be changed. The rules need monitoring too.

## Sources
- [PSU Connect: what we know so far](https://www.psuconnect.in/bank-news/bank-of-maharashtra-cyber-fraud-what-we-know-so-far)
- [The Tech Bag: police account and the TMPOS user](https://www.thetechbag.com/blog/bank-of-maharashtra-92-crore-theft-mahapay-1113-transfers)
- [Outlook Money: maker-checker and OTP controls](https://www.outlookmoney.com/banking/bank-of-maharashtra-fraud-maker-checker-otp-controls-manipulated-in-rs-9254-crore-heist)
- [The420: restored amount and detection](https://the420.in/bank-of-maharashtra-cyber-heist-4-5-lakh-debit-tmpos/)
