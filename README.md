# DecodeLabs_week1
# Making Basic chatbot using python
responses = {
    "hello": "Hello! How can I help you?",
    "hi": "Hi! Nice to meet you.",
    "how are you": "I'm doing great! Thanks for asking.",
    "what is your name": "I'm your AI Chatbot.",
    "who created you": "I was created using Python. My developer name is Abdul Moueed.",
    "help": "You can greet me, ask my name, or type 'exit' to quit.",
    "thank you": "You're welcome!",
    "thanks": "Happy to help!",
    "bye": "Goodbye! Have a great day!",
    "exit": "Exiting the chatbot..."
}
print("=" * 50)
print(" Welcome to Rule-Based AI Chatbot")
print("Type 'exit' or 'bye' to stop.")
print("=" * 50)
while True:
    user_input = input("\nYou: ").lower().strip()
    print("Bot:", responses.get(user_input,"Sorry, I don't understand that."))
    if user_input in ["bye", "exit"]:
        break
