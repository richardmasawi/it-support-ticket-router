IT Support Ticket Router

A small project that reads an IT support ticket and guesses which team should handle it.

You type something like "my laptop won't turn on" and it tells you the most likely department, with a score for each one.

Open In Colab:
https://colab.research.google.com/github/richardmasawi/it-support-ticket-router/blob/main/IT_SUPPORT_TICKET_ROUTER.ipynb



Click the button, then Runtime → Run all. At the bottom you'll get a small demo you can type tickets into.

<img width="1916" height="807" alt="image" src="https://github.com/user-attachments/assets/9655be25-b3fb-47cc-838a-97c02c40965b" />



The four departments
Cloud & Network – servers, VPN, wifi, databases
Security & Access – passwords, logins, permissions, suspicious emails
Hardware & Devices – laptops, screens, printers, headsets
Billing & Licensing – invoices, subscriptions, license keys
How it works
Clean the text. Make everything lowercase and remove symbols, but keep numbers (things like "403" and "2FA" matter in tickets).
Turn words into numbers. I used TF-IDF. Common words like "the" count less, and rare useful words count more.
Train a simple model. Logistic Regression learns which words go with which department.
Show it in a small app. I used Gradio so anyone can type a ticket and see the result.
Data

I used around [60] example tickets written in everyday language, with uneven numbers per department, like a real queue. They are sample tickets, not real company data.

Results
Score on a held-out test set: [your number]% (only [12] test tickets, so treat it as a rough number)
Average with 5-fold cross-validation: [your number]%

I'm not claiming it's ready for real use. With so little data, one ticket changes the score a lot.

What it gets wrong

I tested it by hand and it struggles when a ticket mixes two topics. For example, "invoice for my laptop fix" is a billing question, but it gets sent to Hardware because it leans on words like "laptop". It also has no "I don't know" option, so a random message still gets sent to one of the four departments.

What I'd do next
Try it on real ticket data
Add a "needs a human" answer when the model isn't sure
Try a model that understands meaning better than word counts, like sentence embeddings
Host it somewhere with a permanent link
Run it yourself

The easiest way is the Colab button at the top. To run it on your own computer:

bash
pip install scikit-learn pandas gradio

Then open IT_SUPPORT_TICKET_ROUTER.ipynb in Jupyter and run the cells in order.

Built with

Python, pandas, scikit-learn, Gradio
