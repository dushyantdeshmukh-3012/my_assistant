# An intelligent, voice-controlled desktop assistant built with Python

## 1) Features

The Smart AI Assistant is a hands-free desktop program that carries out daily computer tasks using simple voice commands. It listens to what you say and automatically searches Google, plays YouTube videos, reads Wikipedia answers aloud, sends WhatsApp messages, and tells you the current time or date. Everything runs on a clean, modern dark interface.

It provides the following features:

- Tells you the current time and date
- Fetches summaries from Wikipedia
- Searches Google for any topic requested by the user
- Plays YouTube videos
- Sends WhatsApp messages to people in your contact list

All the above tasks are performed using voice commands, so you don't need to type anything.

<br>
<br>

## 2) Prerequisites

To run the Smart AI Assistant, the following three basic prerequisites must be met:

### a) Windows Operating System

**Why:** The assistant relies on Windows' native SAPI5 text-to-speech system through `pyttsx3` for instant, offline voice responses.

**Requirement:** Windows 10 or Windows 11 (64-bit).

<br>

### b) Active Internet Connection

**Why:** Several core features depend on online services and web access.

**Requirement:** A stable internet connection is required for:

- Online speech recognition
- Searching Google and playing YouTube videos
- Fetching Wikipedia article summaries
- Sending WhatsApp messages
  
 <br>

### c) Working Audio Hardware

**Why:** The application is built around voice input and audio output.

**Requirement:**

- A working microphone (built-in laptop microphone or external headset)
- Working speakers or headphones to hear the assistant's responses (Most laptops have built-in speakers.)

<br>
<br>

## 3) Installation & Setup

Follow these steps to install and run the Smart AI Assistant on a Windows computer.

### **Step 1: Clone the Repository**
Make sure Git and Python (3.9–3.11 recommended) are installed on your computer. Open Command Prompt or a terminal and run the following commands:

**Clone the repository:**
```bash
git clone https://github.com/dushyantdeshmukh-3012/my_assistant.git
```

**Move into the `my_assistant` folder:**
```bash
cd my_assistant
```

> **Alternative:** You can also download the repository as a ZIP file from GitHub and extract it on your computer.

---

### **Step 2: Install Dependencies**
Install the required Python packages using the `requirements.txt` file:
```bash
python -m pip install -r requirements.txt
```

> **Troubleshooting `PyAudio`:** If `PyAudio` fails to build during installation, run the following commands instead:
> ```bash
> python -m pip install pipwin
> python -m pipwin install pyaudio
> ```

---

### **Step 3: Run the Assistant**
Launch the graphical user interface and start the voice assistant:
```bash
python app.py
```

<br>
<br>

## 4) Voice commands

Once the project is installed, run `app.py` to launch the voice assistant's graphical user interface (GUI). Next, click **"INITIALISE SYSTEM"** so the assistant starts listening. It will keep listening to what you say, but it will only act when it hears specific commands.

This section lists the commands the assistant recognizes and explains how to use them. It includes:

- **Task:** What the assistant does when triggered.
- **Command:** The expected phrasing structure. Replace placeholders inside braces `{}` with the actual details for your request.
- **Necessary words:** Keywords that must appear in your speech for the command to trigger.
- **Example:** A sample phrase showing how to say the command naturally.

---

### 1. Voice command to make the assistant tell and display the current time
- **Command:** What time is it now?
- **Necessary words:** `[what, time]`
- **Example:** What time is it now?

---

### 2. Voice command to make the assistant tell and display the current date
- **Command:** What date is it today?
- **Necessary words:** `[what, date]`
- **Example:** What date is it today?

---

### 3. Voice command to make the assistant fetch, read, and display a Wikipedia summary
You can use any of the three command formats below to look up a Wikipedia summary:

**i.**
- **Command:** Tell me about `{topic}`.
- **Necessary words:** `[tell, me, about]`
- **Example:** Tell me about photosynthesis.

**ii.**
- **Command:** What is `{topic}`?
- **Necessary words:** `[what, is]`
- **Example:** What is mathematics?

**iii.**
- **Command:** Who is `{person's name}`?
- **Necessary words:** `[who, is]`
- **Example:** Who is Albert Einstein?

---

### 4. Voice command to perform a Google search
- **Command:** Search `{query}`.
- **Necessary words:** `[search]`
- **Example:** Search Pythagoras.

---

### 5. Voice command to make the assistant play a video on YouTube
- **Command:** Play `{video or song name}`.
- **Necessary words:** `[play]`
- **Example:** Play Believer. / Play Doomsday trailer.

---

### 6. Voice command to make the assistant send a WhatsApp message
Make sure you are already logged in to WhatsApp Web in your default browser before using this feature.

Before running the command, add people's names and their WhatsApp numbers to the `contacts` dictionary inside `skills/whatsapp_skill.py`. Keep the names in lowercase. The name in the dictionary does not necessarily have to match the name saved on your phone.

- **Command:**
  - Send message to `{contact name}` start `{message to be sent}` stop.
  - Send to `{contact name}` start `{message to be sent}` stop.
- **Necessary words:** `[send, to, start, stop]`
- **Example:** Send message to Rahul start good evening rahul stop

This sends a "good evening rahul" message to the WhatsApp number mapped to `"rahul"` in the `contacts` dictionary. Everything spoken between `start` and `stop` is sent as the message.

---

### 7. Voice command to open a WhatsApp chat for a call
Make sure you are already logged in to WhatsApp Web in your default browser before using this feature.

Before running the command, add the names of the people in your contact list along with their WhatsApp numbers to the `contacts` dictionary inside `skills/whatsapp_skill.py`. Keep the names in lowercase. The name in the dictionary does not necessarily have to match the name saved on your phone.

- **Command:** Call `{contact name}`
- **Necessary words:** `[call]`
- **Example:** Call Rahul

This command does not place the call automatically; it opens that contact's chat so you can click the voice or video call button manually.

Once the chat opens, say `"OFFLINE"` to put the assistant to sleep so it does not interrupt your call.

---

### 8. Voice command to make the assistant read the screen
- **Command:** Read screen
- **Necessary words:** `[read, screen]`
- **Example:** Read screen

When you give this command, the assistant reads whatever is written on the inner black screen. You can also edit the text on the inner black screen using your keyboard.

---

### 9. Voice command to put the assistant to sleep
- **Command:** `Offline` / `Exit` / `Stop assistant`

Any of these three commands will work. They put the assistant to sleep so it no longer listens or performs actions.

<br>
<br>

## 5) Final Note

This project was created to fulfill an academic requirement for my university as my final year project submitted to my college. It was built using a vibe coding approach, with the coding done by Gemini AI. The project was tested repeatedly and refined over time to add and improve features. Thank you for reading.
