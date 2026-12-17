# Project 12: Simple Rule-Based Chatbot

## 1. Introduction

The Simple Rule-Based Chatbot is a beginner-friendly Python project that simulates a basic conversation between a user and a computer. It responds to messages using predefined rules, keywords, conditional statements, and a dictionary-based FAQ system.

## 2. Objectives

- Understand the basics of chatbot development
- Practice Python conditional statements, dictionaries, and loops
- Detect keywords in user messages
- Build a continuous conversation system

## 3. Features

- Welcomes the user and recognizes their name
- Responds to greetings and thank-you messages
- Answers frequently asked questions, including Python-related questions
- Uses keyword-based responses
- Continues chatting until the user exits
- Handles empty input
- Removes punctuation from messages
- Supports `bye`, `exit`, and `quit` as exit commands
- Responds to unknown questions with a fallback message

## 4. Technologies Used

- **Programming language:** Python
- **Code editor:** Visual Studio Code
- **Python module:** `string` (built-in)

No third-party packages are required.

## 5. Python Concepts Used

- Variables and data types
- Input and output
- Dictionaries
- `while` loops
- `if` / `elif` / `else` statements
- `break` and `continue`
- String methods and punctuation handling
- Keyword matching
- Built-in modules

## 6. Project Folder Structure

```text
Project_12_Simple_Chatbot/
├── chatbot.py
├── README.md
├── screenshots/
│   └── 01_complete_chatbot_output.png
└── report/
```

## 7. How to Run the Project

1. Install Python on your computer.
2. Open the project folder in Visual Studio Code.
3. Open the terminal in VS Code.
4. Run the program:

   ```bash
   python chatbot.py
   ```

5. Enter your name and start chatting. Type `bye`, `exit`, or `quit` to end the conversation.

## 8. Sample Conversation

```text
WELCOME TO PYTHON CHATBOT

Hello! What is your name? Samiran

Nice to meet you, Samiran!
I am your Simple Python Chatbot.

You: hello
Chatbot: Hello! How can I help you?

You: what is python
Chatbot: Python is a high-level programming language.

You: thank you
Chatbot: You're welcome!

You: bye
Chatbot: Goodbye, Samiran! Have a nice day!
```

## 9. Testing

The chatbot was tested with greetings, Python-related questions, FAQ questions, thank-you messages, unknown questions, empty input, and exit commands. The tested cases produced the expected responses.

## 10. Conclusion

This project demonstrates how to build a simple rule-based chatbot in Python. It provides practical experience with dictionaries, loops, conditional statements, string operations, and basic problem-solving.

## 11. Author

- **Name:** Sagarika Mukherjee
- **Department:** Computer Science and Engineering
- **College:** D.R. B.C. Roy Engineering College
