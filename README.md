# IT Support Ticket Router

This project automatically reads an IT support message and sends it to the right team. Instead of a person reading every ticket manually, the program predicts which department should handle the issue and shows how confident it is in that choice.

## What It Does

When someone types in an IT problem, the app sorts it into one of four teams:

* **Cloud & Network:** Wi-Fi, VPN, servers, DNS, and cloud network issues.
* **Security & Access:** Locked accounts, password resets, two-factor login problems, and permissions.
* **Hardware & Devices:** Broken laptops, batteries, monitors, keyboards, chargers, and printers.
* **Billing & Licensing:** Software licenses, renewals, subscriptions, and cloud invoices.

It also includes a simple web interface (built with Gradio) where anyone can type a ticket or click an example to test it right away.

## How It Works

1. **Cleans the text:** Turns all words lowercase and removes extra punctuation and spaces so the text is easy to compare.
2. **Learns from examples:** Uses 120 sample support tickets (30 for each team). It trains on 96 tickets and keeps 24 aside to test how well it learned.
3. **Finds key words:** Uses TF-IDF and Logistic Regression (from Python's `scikit-learn` library) to spot which words and short phrases belong to each department.
4. **Shows the result:** Displays the top matching departments along with a confidence score for each one.

## Test Results

* **Accuracy:** **100%** on the 24 test tickets.
* **Note:** Because these 120 tickets are clean, single-topic practice examples, the score is very high. Real support tickets are messier and often mix two problems together, so accuracy on live company data would be lower.

## Tools Used

* **Python**
* **pandas** (for organizing the ticket data)
* **scikit-learn** (for text processing and prediction)
* **Gradio** (for the interactive demo screen)

## How to Run It

1. Open `IT_SUPPORT_TICKET_ROUTER.ipynb` using the **Open in Colab** button at the top of the notebook.
2. Click **Runtime → Run all** in the top menu.
3. Scroll to the bottom cell to try out the live ticket box.

## What I Want to Add Next
* **Manual review rule:** Send unclear tickets (where confidence is below 45%) to a human agent instead of guessing.
* **More realistic data:** Train the model on messier tickets with typos and mixed issues.
* **API setup:** Turn the notebook code into a small web service that can connect to real helpdesk tools.

* **Manual review rule:** Send unclear tickets (where confidence is below 45%) to a human agent instead of guessing.
* **More realistic data:** Train the model on messier tickets with typos and mixed issues.
* **API setup:** Turn the notebook code into a small web service that can connect to real helpdesk tools.
