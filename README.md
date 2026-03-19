# Intelligent-Enterprise-Assistant

# AIM:
To develop a simple chatbot application for public sector services using Python and Gradio that can answer basic citizen queries such as government schemes, complaint procedures, required documents, and office hours.

# MATERIAL REQURIED:
Hardware:
Computer or Laptop
Internet connection
Software:
Python 3.x
Google Colab (for running the code online)
Python Library:
Gradio
Other Requirements:
Web browser (Chrome, Edge, etc.)

# PROCEDURE:
Step 1
Open Google Colab in your web browser.

Step 2
Create a new notebook.

Step 3
Install the required library by running the command:
```
!pip install gradio
```

Step 4
Import the required Python library:
```
import gradio as gr
```

Step 5
Create a function that processes the user message and returns the chatbot response based on predefined conditions.

Step 6
Define responses for common public sector queries such as:
Greetings
Government schemes
Complaint registration
Required documents
Office hours

Step 7
Create the chatbot interface using the Gradio Interface() function.

Step 8
Launch the application using:
app.launch()

Step 9
A public link will be generated, which opens the chatbot interface in a browser where users can interact with the chatbot.

# PROGRAM:
```
!pip install gradio
import gradio as gr
def public_sector_chatbot(message):
    msg = message.lower()

    if "hello" in msg or "hi" in msg:
        return "Hello! Welcome to the Public Service Helpdesk. How can I help you?"

    elif "scheme" in msg:
        return "You can visit the Government Schemes portal: https://www.india.gov.in"

    elif "complaint" in msg or "grievance" in msg:
        return "You can file complaints at the Public Grievance Portal: https://pgportal.gov.in"

    elif "documents" in msg:
        return "Common required documents are Aadhaar Card, Address Proof, and Application Form."

    elif "office hours" in msg:
        return "Government office hours are usually 9 AM to 5 PM, Monday to Friday."

    elif "contact" in msg:
        return "You can contact the helpdesk at 1800-000-000."

    else:
        return "Sorry, I couldn't understand. Please ask about schemes, complaints, documents, or office hours."

app = gr.Interface(
    fn=public_sector_chatbot,
    inputs="text",
    outputs="text",
    title="Public Sector Helpdesk Chatbot",
    description="Ask about government schemes, complaints, documents, or office hours."
)
app.launch()
```
# OUTPUT:
<img width="1640" height="573" alt="Screenshot 2026-03-16 140407" src="https://github.com/user-attachments/assets/c4a455cb-2492-49c3-a38f-13447a6a901b" />


# RESULT:
A working Public Sector Helpdesk Chatbot is created that can respond to basic citizen queries through a simple web interface.
