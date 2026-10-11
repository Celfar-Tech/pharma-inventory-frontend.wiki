Here's a polished version. I grounded the feature names and the sign-up steps in what the app actually does (the OTP flow, the role picker, the password policy, the Google path, and the real authenticated pages: Dashboard, Inventory, Order Book, New Billing, Invoices), so nothing in the transcript promises something the product doesn't have.

## Title options

Pick one, or mix:

1. **Pharma Connect — Sign Up in Under a Minute (Email or Google)**
2. **How to Sign Up on Pharma Connect | Pharmacy Management Made Simple**
3. **Introducing Pharma Connect: Sign-Up Walkthrough + Why I Built It**
4. **Pharma Connect Sign-Up Tutorial (Email OTP & Google) + Feature Overview**
5. **From Chaos to Control: Why I Built Pharma Connect (Full Sign-Up Guide)**

If you want the search-friendly variant, lead with #1 or #2 and put the story in the thumbnail text ("Why I built it").

---

## Polished transcript

**[INTRO]**

Hey everyone, and welcome back to the channel.

In this video, I'm going to walk you through how to sign up on **Pharma Connect** — the pharmacy management platform I've been building. But before we get into the clicks and buttons, I want to take a minute to talk about *why* I built this, because the sign-up screen is honestly the least interesting part of what's here.

**[WHY I BUILT IT]**

If you've ever worked in or around a pharmacy, you know the reality: stock counts living in a notebook, expiry dates discovered only when a customer is standing at the counter, billing done by hand, and no clear picture of what's actually selling. Every one of those problems costs money — and some of them cost something more important than money.

So I built Pharma Connect to put all of that in one place: inventory, batches, suppliers, billing, invoices, and analytics — in a single dashboard that a pharmacist can actually use during a busy shift, not just in a training video.

A few things it does today:

- **Inventory management** — live stock levels with batch tracking, so you always know what's on the shelf and what came from where.
- **Order Book** — a running record of orders in and out.
- **Billing and invoicing** — build an invoice with line items, discounts, and a full GST breakdown, then print it or download it as a PDF.
- **Dashboard analytics** — revenue insights, top-selling medicines, and alerts for low stock and upcoming expiries, so you catch problems *before* they cost you.

And underneath all of it, there's role-based access — Pharmacist, Doctor, or Admin — so the right people see the right things. *(If you'd rather skip the story and just see the sign-up, jump to the chapter on email sign-up.)*

**[THE TWO WAYS TO SIGN UP]**

Alright, let's create an account. And here's the good news: there are only **two paths**, and both of them take less than a minute.

The first is the classic **email and password** route — you register with your email, verify it with a one-time code, and fill in a few details about yourself.

The second is **Sign up with Google** — if you already have a Google account, this is by far the fastest option.

Let me show you both.

**[PATH 1 — EMAIL AND PASSWORD]**

So on the sign-up screen, I'm going to choose the email option and enter my details.

One thing I want to point out here: the app enforces a real password policy as you type. You need at least **eight characters, one uppercase letter, one number, and one special character**. There's a live strength meter and a checklist right below the field, so you're never guessing whether your password is going to be accepted — it tells you exactly what's missing, in real time. Small detail, but it saves a lot of frustration.

Once I submit, Pharma Connect sends a **six-digit verification code** to my email. Let me grab that and paste it in.

*(Cut here — pull the code from your inbox.)*

If the code doesn't arrive, there's a **resend option with a 60-second countdown**, so you can't spam yourself into an email limit.

Code verified. Now I fill in the basics — my **full name**, a **username**, and my **role**, which is Pharmacist, Doctor, or Admin. I'll go with Pharmacist. Confirm the password, hit create, and that's it.

**[PATH 2 — SIGN UP WITH GOOGLE]**

Now let me show you the faster route. I'll head back to the sign-up screen and click **Sign up with Google**.

A pop-up appears — I select the Google account I want to use, and I grant access to my **name and email address**. That's the only information Pharma Connect receives; you're not handing over your inbox or your contacts.

And that's it. No verification code, no password to remember, no form to fill out. Two clicks and you're in.

**[LANDING IN THE DASHBOARD]**

And here we are — the dashboard.

This is home base, and from here everything is one click away in the sidebar:

- **Dashboard** — your KPIs, revenue trends, top-selling medicines, and the warning tables for low stock and expiring batches.
- **Inventory** — search, sort, and page through your stock, and add new inventory entries.
- **Order Book** — your running order record.
- **New Billing** — where you build an invoice, apply discounts, and see the GST breakup.
- **Invoices** — the full history, where you can view, print, or download any invoice as a PDF.

Notice the sidebar also shows the account you're signed in as, along with your role — and the collapse button shrinks it down to icons if you want more screen space. On a phone, it becomes a slide-out drawer.

*(Optional: click through each page for a couple of seconds as you name it.)*

**[OUTRO]**

So that's signing up for Pharma Connect — email with a verification code, or Google in two clicks. Either way, you land straight in the dashboard and you're ready to go.

If you found this useful, hit like and subscribe — I'll be putting out a video walking through inventory and billing next, which is where things get really interesting.

Thanks for watching, and I'll see you in the next one.

---

### Suggested chapters (paste into the description)

```
00:00 – Intro
00:25 – Why I built Pharma Connect
01:30 – What the platform does (features overview)
02:45 – Two ways to sign up
03:05 – Sign-up with email + OTP verification
05:00 – Sign-up with Google
05:45 – Tour of the dashboard
07:00 – What's next
```

### Two small notes

- I used `[brackets]` for the two spots only you can fill in: your genuine motivation for building it, and your on-screen cut for retrieving the OTP. Everything else is written to be read aloud as-is.
- Unrelated to the video, but I noticed `notes` in the repo root contains a plaintext username and password. If that file is tracked by git, you'll want to rotate that credential and remove it from the repo history — say the word if you'd like guidance on that separately.