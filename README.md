# IT Support Ticket Router

Type in an IT support ticket and it guesses which team should handle it.

Open in collab: (https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/richardmasawi/it-support-ticket-router/blob/main/IT_SUPPORT_TICKET_ROUTER.ipynb)

Live screenshot of the demo:
<img width="1917" height="690" alt="image" src="https://github.com/user-attachments/assets/e3d1cd7c-bee0-43be-be33-42101d392ca1" />



## What it does

You type something like "my laptop won't turn on". It picks one of four teams and shows a score for each:

- **Cloud & Network**: servers, VPN, wifi, databases
- **Security & Access**: passwords, logins, permissions, scam emails
- **Hardware & Devices**: laptops, screens, printers, headsets
- **Billing & Licensing**: invoices, subscriptions, license keys

## How it works

1. Clean up the text. Lowercase it and remove symbols, but keep numbers like "403" and "2FA".
2. Turn the words into numbers with TF-IDF, so common words count less and rare ones count more.
3. Train a Logistic Regression model on example tickets.
4. Put it in a small Gradio app so you can try it.

## Data

About [60] sample tickets in everyday language. They're not real company data. The number per team is uneven on purpose, because real queues aren't balanced.

## How well does it work?

- Test score: **[X]%** (only [12] test tickets, so it's a rough number)
- 5-fold cross-validation average: **[X]%**

That's too small to trust much. One ticket can change the score a lot.

## Where it fails

Tickets that mix two topics. "Invoice for my laptop fix" is a billing question, but it goes to Hardware because of the word "laptop".

It also can't say "I don't know". Any message gets sent to one of the four teams.

## What's next

- Try real ticket data
- Add a "needs a human" answer when it isn't sure
- Try a model that understands meaning, like sentence embeddings
- Host the demo somewhere with a permanent link

## Try it

Click the Colab button above, then **Runtime → Run all**. The demo shows up at the bottom.

To run it on your own computer, install the packages with `pip install scikit-learn pandas gradio` and open the notebook.

Built with Python, pandas, scikit-learn and Gradio.
