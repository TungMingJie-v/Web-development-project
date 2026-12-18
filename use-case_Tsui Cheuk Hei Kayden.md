**Use Case:** Help Request & Two-Way Chat\
**Primary Actor:** PWID (User)\
**Secondary Actor:** Trusted Supporter (Helper)

**CRUD Mapping:**

* **Create:** Send a help request using chat messages that can be a custom text or a quick-send option or voice message that may have a link, or screenshot.
* **Retrieve:** View alert details, chat history, timestamps, and shared media across both User and Helper POVs.
* **Update:** Change alert status from 'Needs Review' to 'Resolved' and mark messages as read.
* **Delete:** Archive or delete resolved alerts and remove unwanted draft messages.

**Pre-conditions:**\
Both the User and Trusted Supporter are logged in and linked via Trusted Supporter.

**Post-conditions:**\
The help request and all chat messages/attachments are saved to the database, both POVs can view the updated conversation and alert status.

**Main Flow:**

1. User opens the Help page 'Ask for Help', select the linked helper they want to send the request to,and picks a situation option e.g. "I am not sure about a link", a custome message or voice message, add attachments like links or images and taps 'Send to My Helper'.
2. System creates a help request that is marked as 'Needs Review' and notifies the linked Helper.
3. Helper views Alert Details and can respond with a quick-send reply e.g. "You did the right thing" or a custom message.
4. Both User and Helper communicate in real time using any of the 5 supported options: custom text message, quick-send message, voice message, Link(non-auto-opening), or screenshot.
5. Once resolved, Helper updates the status to 'Resolved' and either party can Archive Alert/Chat.

**Exception Flows:**

* **E1 (Empty Message):** User or Helper taps 'Send' with an empty input → System displays a gentle prompt asking them to type a message, attach media, or pick a quick reply.
* **E2 (Invalid/Oversized Upload or Denied Mic):** Voice recording permission is denied or screenshot file is unsupported/too large → System shows a clear error message and keeps the other chat options available.
* **E3 (Network/Send Failure):** Message fails to send → System keeps the draft and shows a 'Failed to send — Tap to retry' indicator.