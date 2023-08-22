<table>
<tr>
<td><img src="https://github.com/mikewiz/ChatGPT_to_Gmail-Chrome_Extension/blob/main/icons/1/icon128.png?raw=true" alt="Icon - Chrome Extension"></td>
<td><h1>Chrome Extension for GPT ‐ Enhanced Gmail Responses</h1></td>
</tr>
</table>

## 1. Initialization & Setup
- **API Key Check**: 
  - When the Chrome extension is loaded, it checks if the user has set their OpenAI API key in Chrome's storage.
  - If not, the user is notified and prompted to set it via the extension's options page.
- **Script Initialization**: 
  - The extension initializes various scripts.
  - These scripts interact with Gmail's interface and communicate with GPT.

## 2. Interaction with Gmail
- **Reply Button Monitoring**: 
  - The extension monitors Gmail's interface for specific elements.
  - It particularly looks for the "Reply" button within email threads.
- **Listener Setup**: 
  - When the Gmail window is fully loaded, the extension sets up a listener for the "Reply" button.
  - This ensures interception of the "Reply" action to process the email content.

## 3. Processing Email Content with GPT
- **Email Capture**: 
  - Upon clicking the "Reply" button, the extension captures the content of the email.
- **Formatting for GPT**: 
  - The email content is formatted with a prepend string.
  - This string guides GPT on crafting the response.
  - By default, the prepend string instructs GPT to respond in a comprehensive and professional tone, signing off with the user's name.
- **GPT API Call**: 
  - The formatted email content is sent to the GPT API for processing.
  - The API key stored in Chrome's storage is used for authentication.
- **Receiving GPT's Response**: 
  - GPT processes the email content based on the given prompt.
  - It then returns a generated response.

## 4. Displaying GPT's Response in Gmail
- **Populating Reply Textbox**: 
  - The GPT-generated response is received.
  - The extension populates the Gmail reply textbox with this response.
  - This allows users to review the GPT-generated reply before sending.
- **Loading Indication**: 
  - The extension provides a loading indication in the Gmail textbox.
  - This is shown while waiting for GPT's response.

## 5. User Customization & Personalization
- **Extension Popup**: 
  - Through the extension's popup, users can view the current status.
  - They can see the last email processed and the last GPT response generated.
- **Options Page**: 
  - The extension's options page allows users to set or update their OpenAI API key.
  - For security, only the last four characters of the API key are displayed in an obfuscated form.
- **Customizing Prepend String**: 
  - Users can customize the prepend string.
  - This guides GPT on crafting email responses.
  - It allows users to personalize the tone, style, and content of the GPT-generated replies.