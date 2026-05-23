# 🤖 Gemini AI Integration with ESP32

Ask any question through the Serial Monitor — the ESP32 sends it to **Google Gemini 1.5 Flash** (you can use latest versions also) over Wi-Fi and prints the AI's answer back, all in real time.

---

## 📌 What This Project Does

This project turns an ESP32 into a portable AI terminal. You type a question in the Arduino Serial Monitor, the ESP32 packages it as a JSON request, sends it securely (HTTPS) to Google's Gemini AI API, parses the response, and prints the clean answer back to you — all in a few seconds.

```
You type a question in Serial Monitor
          ↓
ESP32 reads the text from Serial
          ↓
ESP32 sends HTTPS POST → Gemini 1.5 Flash API (Google Cloud)
          ↓
Google returns a JSON response with the AI's answer
          ↓
ESP32 parses the JSON, filters the text, prints the answer
```

---

## 🎥 Demo

```
Ask your Question :
> What is the capital of France?

Asking Your Question : "What is the capital of France?"
[HTTPS] begin...
[HTTPS] GET...

Here is your Answer:

The capital of France is Paris
```

---

## 🧰 Hardware Required

| Component | Quantity | Purpose |
|-----------|----------|---------|
| **ESP32 Development Board** | 1 | Wi-Fi + processing — runs the entire project |
| **USB cable (Micro-USB / USB-C)** | 1 | Power + Serial communication with PC |
| **PC / Laptop** | 1 | Serial Monitor to type questions and read answers |

> No external sensors, displays, or extra wiring needed — this is a pure software + network project.

---

## 📚 Libraries Required

| Library | Version | How to Install |
|---------|---------|---------------|
| `WiFi.h` | Built-in | Included with ESP32 Arduino core — no installation needed |
| `HTTPClient.h` | Built-in | Included with ESP32 Arduino core — no installation needed |
| `ArduinoJson` | **6.x** | Arduino IDE → Library Manager → search `ArduinoJson` by Benoit Blanchon → Install |
| `Arduino.h` | Built-in | Core Arduino header — always included automatically |

> ⚠️ **ArduinoJson must be version 6.x** — the code uses `DynamicJsonDocument` which was removed in v7. If you have v7 installed, either downgrade to 6.21.x or change `DynamicJsonDocument doc(1024)` to `JsonDocument doc`.

---

## ⚙️ Setup Instructions

### 1. Install ESP32 Board Support in Arduino IDE

1. Open Arduino IDE → **File → Preferences**
2. In "Additional Board Manager URLs" paste:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
3. Go to **Tools → Board → Boards Manager** → search `esp32` → Install **"esp32 by Espressif Systems"**

### 2. Install ArduinoJson

1. **Sketch → Include Library → Manage Libraries**
2. Search `ArduinoJson`
3. Install **ArduinoJson by Benoit Blanchon** (version 6.21.x recommended)

### 3. Get a Gemini API Key

1. Go to [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Sign in with your Google account
3. Click **"Create API Key"**
4. Copy the key (it looks like `AIzaSy...`)

### 4. Configure the Code

Open the sketch and update these three lines:

```cpp
const char* ssid     = "YOUR_WIFI_SSID";       // Your Wi-Fi network name
const char* password = "YOUR_WIFI_PASSWORD";    // Your Wi-Fi password
const char* Gemini_Token = "YOUR_API_KEY_HERE"; // Your Gemini API key
```

> 🔒 **Security Note:** Never share or commit your API key publicly. See [Security](#-security) below.

### 5. Upload and Run

1. **Tools → Board** → Select your ESP32 board (e.g., `ESP32 Dev Module`)
2. **Tools → Port** → Select the correct COM port
3. Click **Upload (→)**
4. After upload, open **Serial Monitor** (`Ctrl+Shift+M`)
5. Set baud rate to **9600**
6. Wait for `connected` and the IP address to appear
7. Type your question and press Enter

---

## 📁 File Structure

```
Gemini-ESP32/
└── Gemini_ESP32.ino    # Main Arduino sketch — complete project code
```

---

## 🔍 How the Code Works — Full Walkthrough

### 1. Wi-Fi Connection (`setup()`)

```cpp
WiFi.mode(WIFI_STA);          // Station mode — connect to existing router
WiFi.begin(ssid, password);   // Start connection
while (WiFi.status() != WL_CONNECTED) {
  delay(1000);
  Serial.print(".");          // Show progress dots while connecting
}
```

The ESP32 connects to your home/office Wi-Fi. It must have internet access since Gemini API is a cloud service.

### 2. Reading the Question (`loop()`)

```cpp
while (!Serial.available());   // Wait until user types something and presses Enter
while (Serial.available()) {
  char add = Serial.read();    // Read one character at a time
  res = res + add;             // Append to the question string
  delay(1);
}
```

Characters arrive one by one from Serial. The 1ms delay ensures all characters are buffered before the inner loop exits.

### 3. Cleaning the Input

```cpp
int len = res.length();
res = res.substring(0, (len - 1));   // Remove trailing newline '\n'
res = "\"" + res + "\"";            // Wrap in quotes for JSON: "your question"
```

The Enter key sends a `\n` (newline) at the end — this is stripped off. The question is then wrapped in double quotes so it can be embedded directly into the JSON payload.

### 4. Building the HTTP Request

```cpp
String payload = String(
  "{\"contents\": [{\"parts\":[{\"text\":" + res + "}]}],"
  "\"generationConfig\": {\"maxOutputTokens\": " + Gemini_Max_Tokens + "}}"
);
```

This builds the JSON body that the Gemini API expects:

```json
{
  "contents": [{
    "parts": [{ "text": "What is the capital of France?" }]
  }],
  "generationConfig": {
    "maxOutputTokens": 100
  }
}
```

`maxOutputTokens: 100` limits the response length — roughly 75 words. Increase this number for longer answers.

### 5. Sending the HTTPS Request

```cpp
https.begin("https://generativelanguage.googleapis.com/v1beta/models/"
            "gemini-1.5-flash:generateContent?key=" + Gemini_Token);
https.addHeader("Content-Type", "application/json");
int httpCode = https.POST(payload);
```

The ESP32 opens an HTTPS (TLS-encrypted) connection to Google's API endpoint, attaches the API key as a query parameter, and sends the JSON payload as an HTTP POST request.

### 6. Parsing the JSON Response

The API returns a JSON object like:

```json
{
  "candidates": [{
    "content": {
      "parts": [{ "text": "The capital of France is Paris." }]
    }
  }]
}
```

The code navigates this structure:

```cpp
DynamicJsonDocument doc(1024);
deserializeJson(doc, payload);
String Answer = doc["candidates"][0]["content"]["parts"][0]["text"];
```

### 7. Filtering the Answer

```cpp
Answer.trim();   // Remove leading/trailing whitespace and newlines
for (size_t i = 0; i < Answer.length(); i++) {
  char c = Answer[i];
  if (isalnum(c) || isspace(c)) {
    filteredAnswer += c;      // Keep letters, digits, spaces
  } else {
    filteredAnswer += ' ';   // Replace *, #, **, \n, etc. with a space
  }
}
```

Gemini sometimes uses Markdown formatting (bold `**text**`, bullet points `*`, newlines). Since Serial Monitor displays plain text, these characters are replaced with spaces for a clean, readable output.

---

## ⚙️ Configuration Options

| Variable | Default | What It Controls |
|----------|---------|-----------------|
| `ssid` | — | Your Wi-Fi network name |
| `password` | — | Your Wi-Fi password |
| `Gemini_Token` | — | Your Google Gemini API key |
| `Gemini_Max_Tokens` | `"100"` | Max length of AI response (~75 words). Increase for longer answers |
| `DynamicJsonDocument doc(1024)` | 1024 bytes | JSON parse buffer. Increase to `2048` if getting parse errors with long responses |
| Serial baud rate | 9600 | Must match Serial Monitor setting |

### Changing Response Length

To get longer answers, change:
```cpp
const char* Gemini_Max_Tokens = "500";   // ~375 words
```
And increase the JSON buffer:
```cpp
DynamicJsonDocument doc(4096);
```

### Switching to a Different Gemini Model

Replace the model name in the URL:

| Model | Speed | Use Case |
|-------|-------|---------|
| `gemini-1.5-flash` | ⚡ Fastest | General Q&A, quick answers (used in this project) |
| `gemini-1.5-pro` | 🧠 Smarter | Complex reasoning, longer tasks |
| `gemini-2.0-flash` | ⚡⚡ Latest fast | Latest model, better accuracy |

---

## 🔒 Security

> ⚠️ The API key is currently hardcoded in the sketch. **Do not share this file or push it to a public GitHub repository as-is.**

**Best practices:**

1. **Restrict your API key** — Go to [Google Cloud Console](https://console.cloud.google.com/) → API & Services → Credentials → restrict the key to only the Generative Language API.

2. **Regenerate if exposed** — If your key is accidentally shared, immediately delete it in Google AI Studio and create a new one.

3. **Use a config file** — For shared projects, store credentials in a separate `secrets.h` file and add it to `.gitignore`:
   ```cpp
   // secrets.h (never commit this file)
   const char* ssid     = "your_ssid";
   const char* password = "your_password";
   const char* Gemini_Token = "your_api_key";
   ```

---

## 🐛 Troubleshooting

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| Stuck on `Connecting to WiFi...` | Wrong SSID/password or 5GHz network | ESP32 only supports **2.4 GHz** Wi-Fi — check network band and credentials |
| `[HTTPS] Unable to connect` | No internet or firewall blocking HTTPS | Check router internet access; try a mobile hotspot |
| HTTP error `-1` or `-11` | TLS handshake failed | Usually a temporary network issue — reset and retry |
| HTTP `400 Bad Request` | Malformed JSON payload | Check that your question doesn't contain special characters like `"` |
| HTTP `403 Forbidden` | Invalid or expired API key | Regenerate key at [aistudio.google.com](https://aistudio.google.com/app/apikey) |
| HTTP `429 Too Many Requests` | API rate limit hit | Free tier: 15 requests/minute. Wait a moment and retry |
| Answer is empty or garbled | JSON buffer too small | Increase `DynamicJsonDocument doc(1024)` to `doc(2048)` or `doc(4096)` |
| `deserializeJson` fails | Response longer than buffer | Increase JSON buffer size |
| Serial Monitor shows garbage text | Wrong baud rate | Set Serial Monitor to **9600 baud** |
| Question includes extra characters | `\r` not stripped (Windows line endings) | Add `res.replace("\r", "")` after the substring trim |

---

## 🌱 Future Improvements

- 🖥️ **OLED/LCD display** — Show questions and answers on a screen without needing a PC
- 🎤 **Microphone input** — Replace Serial input with an I2S microphone for true voice queries
- 🔊 **Text-to-Speech output** — Use a DFPlayer or I2S DAC to speak Gemini's answers aloud
- 💬 **Conversation history** — Send previous Q&A pairs in the API request for multi-turn chat
- 📡 **Web interface** — Host a simple webpage on the ESP32 so any device on the network can ask questions
- 💡 **Sensor context** — Attach temperature/humidity sensors and ask Gemini questions that include live sensor data ("It's 42°C here, what should I do?")
- 🔐 **Secrets file** — Move credentials to `secrets.h` for safe version control

---

## 📡 API Reference

- **Endpoint:** `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent`
- **Method:** `POST`
- **Auth:** API key as query parameter `?key=YOUR_KEY`
- **Docs:** [https://ai.google.dev/api/generate-content](https://ai.google.dev/api/generate-content)

---

## 👤 Author

**Kishore Kasireddy**  
📧 kishorekasireddi4@gmail.com  
🐙 [GitHub](https://github.com/KishoreKasireddy)

---

## 📄 License

This project is open source under the [MIT License](LICENSE).
