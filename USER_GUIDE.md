# Personal AI Assistant - User Guide

## Getting Started

### Running the App

1. **Start the development server:**
   ```bash
   npm run dev
   ```

2. **Open the app:**
   - Press `w` to open in web browser
   - Scan the QR code with Expo Go app on your phone (iOS/Android)

### First Time Setup

When you first open the app, you'll see the main Assistant screen with a welcome message and suggestion chips.

---

## How to Use

### 💬 Chatting with Your Assistant

**Method 1: Type Messages**
1. Tap the text input field at the bottom
2. Type your question or command
3. Tap the send button (blue arrow) or press Enter

**Method 2: Voice Interaction**
1. Tap the large circular microphone button
2. Speak your question (currently simulated - will listen for 2 seconds)
3. The assistant will respond with both text and voice

### 🎯 What You Can Ask

Your assistant can help with:

**Information Queries:**
- "What time is it?"
- "What's today's date?"
- "What's the weather like?"
- "Hello" / "Hi" (get a greeting)

**Device Actions:**
- "Call [someone]" - Opens phone dialer
- "Send a message to [someone]" - Opens SMS app
- "Remind me to [task]" - Set reminders
- "Set an alarm for [time]" - Create alarms
- "Take a photo" - Camera access
- "Check my calendar" - View events

**General Questions:**
- Ask anything! The assistant will provide helpful, direct answers

---

## 🎛️ Main Features

### 1. Assistant Tab (Home)

**Interface Elements:**
- **Header:** Shows assistant name and status (Ready/Listening/Thinking/Speaking)
- **Waveform:** Appears when listening or speaking
- **Plus Button:** Start a new conversation
- **Voice Button:** Large circular button for voice input
- **Text Input:** Type messages at the bottom
- **Send Button:** Submit your typed message

**Conversation View:**
- Your messages appear in blue bubbles on the right
- Assistant responses appear in gray bubbles on the left
- Microphone icon shows voice-sent messages
- Timestamps show when each message was sent

### 2. History Tab

**View All Conversations:**
- See all your past conversations
- Each shows: title, date, and message count
- Active conversation is highlighted in blue
- Tap any conversation to switch to it
- Swipe or tap trash icon to delete

**Date Formatting:**
- "Today" - conversations from today
- "Yesterday" - conversations from yesterday
- "X days ago" - recent conversations
- Full date for older conversations

### 3. Settings Tab

**Customize Your Experience:**

**Voice & Audio:**
- **Voice Responses:** Toggle to hear spoken responses
- **Auto Listen:** Keep listening after each response

**Feedback:**
- **Haptic Feedback:** Feel vibrations for actions (mobile only)

**Assistant Profile:**
- View your assistant's name
- Edit name (tap "Edit Name" button)
- See avatar with first letter

**AI Model:**
- Select which AI model to use (future feature)

---

## 📱 Features Explained

### Voice Interaction
- **Tap microphone:** Start voice input
- **Blue waveform:** Assistant is listening
- **Red button:** Tap again to stop listening
- **Speaking mode:** Assistant reads response aloud
- **Auto Listen:** Automatically starts listening after each response (enable in Settings)

### Conversation Management
- **New Conversation:** Tap the + button in the header
- **Switch Conversations:** Go to History tab and select one
- **Delete Conversations:** In History, tap the trash icon
- **Auto-Save:** All conversations are saved automatically

### Message Types
- **Text Messages:** Type and send
- **Voice Messages:** Marked with microphone icon
- **Time Stamps:** Every message shows the time sent

---

## 🔧 Advanced Tips

### Multi-Conversation Workflow
1. Start a new conversation for different topics
2. Keep work and personal queries separate
3. Use History to quickly jump between conversations

### Voice Features (Mobile)
- Voice responses work on iOS and Android (not web)
- Enable "Voice Responses" in Settings
- Enable "Auto Listen" for hands-free operation

### Haptic Feedback (Mobile)
- Light vibration when sending messages
- Success/error feedback for actions
- Can be disabled in Settings

---

## 🚀 Coming Soon

These features are planned for future updates:

1. **Real Voice Input:** Actual speech-to-text (currently simulated)
2. **AI API Integration:** Connect to OpenAI, Claude, or Gemini for smarter responses
3. **Cloud Sync:** Save conversations across all your devices
4. **Real Device Actions:** Actually make calls, set reminders, create alarms
5. **Calendar Integration:** View and create calendar events
6. **Contact Integration:** Access your contacts for calls/messages
7. **Location Services:** Get accurate weather and location-based info
8. **Image Analysis:** Send photos for the assistant to analyze

---

## 📝 Example Conversations

### Getting Information
**You:** "What time is it?"
**Assistant:** "The current time is 2:30 PM."

**You:** "What's the weather like?"
**Assistant:** "I can check the weather for you. Based on current conditions, it's sunny with a temperature of 72°F. Would you like a detailed forecast?"

### Taking Actions
**You:** "Call Mom"
**Assistant:** "I can help you make a call. Who would you like to call?"

**You:** "Remind me to buy groceries"
**Assistant:** "I'll set up that reminder for you. What time would you like to be reminded?"

### General Chat
**You:** "Hello!"
**Assistant:** "Hello! I'm your personal AI assistant. How can I help you today?"

---

## 🛠️ Troubleshooting

**Voice not working?**
- Check if you're on web (voice only works on mobile)
- Enable "Voice Responses" in Settings tab

**Messages not saving?**
- They save automatically to local storage
- Check History tab to see all conversations

**App not responding?**
- Close and restart the app
- Check your internet connection

**Want better AI responses?**
- The current version uses mock responses
- A real AI API needs to be connected for production use

---

## 💡 Pro Tips

1. **Use Suggestion Chips:** On a new conversation, tap the suggestion chips for quick starts
2. **Voice + Auto Listen:** Enable both for a Siri-like hands-free experience
3. **Organize Conversations:** Start new conversations for different topics
4. **Quick Actions:** Use natural language like "Call" or "Message" to trigger device actions
5. **Keep It Conversational:** The AI understands context from previous messages

---

## 📞 Need Help?

If you encounter issues or have questions:
1. Check this guide for common solutions
2. Review the conversation history for patterns
3. Try starting a fresh conversation
4. Restart the app if needed

Enjoy your personal AI assistant! 🎉
