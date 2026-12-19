IT Support Ticket Router

Type in an IT support ticket and it guesses which team should handle it.

Open In Colab:
https://colab.research.google.com/github/richardmasawi/it-support-ticket-router/blob/main/IT_SUPPORT_TICKET_ROUTER.ipynb

Live test of the demo:
<img width="1741" height="622" alt="image" src="https://github.com/user-attachments/assets/95790624-e048-452b-92c8-5176124539bb" />



What it does

You type something like "my laptop won't turn on". It picks one of four teams and shows a score for each:

Cloud & Network: servers, VPN, wifi, databases
Security & Access: passwords, logins, permissions, scam emails
Hardware & Devices: laptops, screens, printers, headsets
Billing & Licensing: invoices, subscriptions, license keys
How it works
Clean up the text. Lowercase it and remove symbols, but keep numbers like "403" and "2FA".
Turn the words into numbers with TF-IDF, so common words count less and rare ones count more.
Train a Logistic Regression model on example tickets.
Put it in a small Gradio app so you can try it.
Data

60 sample tickets written in everyday language. They're not real company data. The number per team is uneven on purpose, because real queues aren't balanced.

How well does it work?

It got 58.3% on the test set, which is 7 out of 12 tickets right.

That's not great, and the test is tiny, so one ticket moves the score by about 8 points. I'm sharing the number as it is. This is a first version built on a very small dataset, and the main thing holding it back is the amount of data.

Where it fails
Tickets that mix two topics. "Invoice for my laptop fix" is a billing question, but it goes to Hardware because of the word "laptop".
It can't say "I don't know". Any message gets sent to one of the four teams, even when it isn't sure.
What's next
Try more data, ideally real tickets
Look at which tickets it gets wrong and fix those patterns
Add a "needs a human" answer when it isn't sure
Try a model that understands meaning, like sentence embeddings
Host the demo somewhere with a permanent link
Try it

Click the Colab button above, then Runtime → Run all. The demo shows up at the bottom.

To run it on your own computer, install the packages with pip install scikit-learn pandas gradio and open the notebook.

Built with Python, pandas, scikit-learn and Gradio.
