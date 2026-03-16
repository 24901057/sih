# Deep Learning Based Organizational Chatbot
### NAME: THEJASHREE S
### REG NO: 212224240175

# 1. Problem Statement 

Develop a chatbot using **Deep Learning and Natural Language Processing (NLP)** to answer queries from employees in a large public sector organization.

The chatbot responds to questions related to:

* HR Policies
* IT Support
* Company Events
* Organizational Information

The chatbot also supports:

* Document processing
* Two Factor Authentication (2FA)
* Bad language filtering
* Multi-user support (minimum 5 users)
* Response time less than **5 seconds**

---

# 2. Objectives

The main objectives of the chatbot are:

* Understand employee queries using **NLP techniques**
* Provide automatic responses for **HR, IT, and company-related questions**
* Process uploaded documents for **summarization and keyword extraction**
* Enable **Two Factor Authentication (2FA)** using email OTP
* Filter **inappropriate language**
* Handle **multiple users simultaneously**
* Maintain **response time < 5 seconds**

---

# 3. System Architecture

## 3.1 User Interface

Employees interact with the chatbot through a **web interface or chat window** where they can:

* Ask questions
* Upload documents
* Receive responses

---

## 3.2 Authentication Module

Security is implemented using **Email-based Two Factor Authentication (2FA)**.

Process:

1. User enters email ID
2. System sends OTP to email
3. User enters OTP
4. Access to chatbot is granted

---

## 3.3 Natural Language Processing Module

This module processes user queries.

Steps involved:

* **Tokenization** – breaking text into words
* **Stopword removal** – removing unnecessary words
* **Intent detection** – identifying user query type
* **Entity recognition** – extracting important keywords

Example:

Query:

> How many casual leaves can I take?

Intent detected:

> HR Policy

---

# 4. Deep Learning Model

The chatbot uses deep learning models such as:

* **LSTM (Long Short-Term Memory)**
* **RNN (Recurrent Neural Network)**
* **BERT**

The model classifies queries into categories:

* HR Policy
* IT Support
* Events

The chatbot then retrieves the appropriate response from the **knowledge base**.

---

# 5. Knowledge Base

The knowledge base stores organizational information.

## HR Policies

* Leave rules
* Salary policy
* Promotion rules

## IT Support

* Password reset
* VPN setup
* Software installation

## Company Events

* Meetings
* Workshops
* Training programs

Data can be stored in:

* JSON files
* Databases

---

# 6. Document Processing Module

Employees can upload an **8–10 page document**.

The chatbot performs:

## Document Summarization

Generates a short summary of the document using NLP models.

Example:

Input:
10-page policy document

Output:
Short paragraph summary.

---

## Keyword Extraction

Extracts important keywords from the document.

Example keywords:

* employee benefits
* travel reimbursement
* leave policy
* security rules

---

# 7. Bad Language Filtering

The chatbot checks user input using a **predefined dictionary of offensive words**.

If inappropriate language is detected, the chatbot responds:

> Please use appropriate language while interacting with the chatbot.

---

# 8. Scalability and Multi-User Support

The chatbot architecture supports **multiple users simultaneously** using:

* API-based backend
* Parallel request handling

The system ensures:

* Minimum **5 users simultaneously**
* Response time **< 5 seconds**

---

# 9. Technologies Used

### Programming Language

* Python

### Libraries

* NLTK
* Scikit-learn
* Transformers

### Frameworks

* FastAPI / Flask

### Deep Learning

* TensorFlow
* PyTorch

### Database

* MySQL / MongoDB

### Authentication

* Email OTP using SMTP

---

# 10. Implementation Code

```python
from fastapi import FastAPI
from pydantic import BaseModel
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression

app = FastAPI()

# Training Data
sentences = [
    "leave policy",
    "how many leaves",
    "reset password",
    "vpn issue",
    "company meeting",
    "annual event"
]

labels = [
    "HR",
    "HR",
    "IT",
    "IT",
    "EVENT",
    "EVENT"
]

responses = {
    "HR": "Employees are allowed 12 casual leaves per year.",
    "IT": "Please contact the IT helpdesk or reset your password.",
    "EVENT": "The annual company meeting will be held next month."
}

vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(sentences)

model = LogisticRegression()
model.fit(X, labels)

class Query(BaseModel):
    message: str

bad_words = ["stupid", "idiot"]

def bad_language(text):
    words = text.lower().split()
    for w in words:
        if w in bad_words:
            return True
    return False

@app.post("/chat")
def chatbot(query: Query):

    if bad_language(query.message):
        return {"response": "Please use appropriate language."}

    vec = vectorizer.transform([query.message])
    intent = model.predict(vec)[0]

    return {"response": responses[intent]}
```

---

# 11. Example Output

### User Query

```
What is the leave policy?
```

### Chatbot Response

```
Employees are allowed 12 casual leaves per year.
```

---

### User Query

```
My VPN is not working
```

### Chatbot Response

```
Please contact the IT helpdesk or reset your password.
```

---

# 12. Advantages

* Provides **instant answers** to employees
* Reduces workload of **HR and IT departments**
* Improves employee productivity
* Automates document analysis


# 13. Conclusion

The proposed chatbot uses **Deep Learning and NLP techniques** to provide automated assistance to employees in an organization. It supports **query handling, document analysis, security authentication, and multi-user interaction**, making it an efficient solution for organizational support systems.

---
