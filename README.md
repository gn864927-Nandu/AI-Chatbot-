# AI-Chatbot
import random

responses = {
    "hello": ["Hello! How can I help you?", "Hi! Nice to meet you!"],
    "hi": ["Hi there!", "Hello!"],
    "how are you": ["I'm fine. How are you?", "I'm doing great!"],
    "your name": ["I am Python Chatbot."],
    "what is python": ["Python is a popular programming language."],
    "bye": ["Goodbye! Have a nice day!"]
}

print("🤖 Welcome to AI Chatbot!")
print("Type 'bye' to exit.")

while True:
    user = input("You: ").lower()

    if user == "bye":
        print("Bot:", random.choice(responses["bye"]))
        break

    found = False

    for key in responses:
        if key in user:
            print("Bot:", random.choice(responses[key]))
            found = True
            break

    if not found:
        print("Bot: Sorry, I don't understand. Please ask something else.")
