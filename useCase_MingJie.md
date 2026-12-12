Use case: Link & Message Safety Check Management (done)
	Primary Actor: PWID (User)
	Secondary Actor: Trusted Supporter (receives optional escalation)
	CRUD Mapping:
  	Create: Submit a suspicious URL, SMS text, or screenshot for a safety scan.
  	Retrieve: View scan results (Easy-Read explanation) and past scan history.
  	Update: Mark a completed check as "safe / avoided”)
  	Delete: Delete old scan records from personal history to keep the dashboard clutter-free.
	Pre-conditions: User is logged in; user has copied a suspicious link/message or uploaded a screenshot.
	Post-conditions: Safety check record is saved to the database; protective friction screen is displayed if risk is Medium/High; optional alert triggered if user requests help.
	Main Flow :
	User opens the "Safety Check" tool and pastes a suspicious SMS/link (Create).
	System analyses the input for scam indicators (urgent language, suspicious domain, requests for OTP/NRIC).
	System displays a calm, visual result screen with 3 simple bullet points and an audio "Read Aloud" button (Retrieve).
	User tags the check as "safe / avoided" (Update) or deletes older entries from their history list (Delete).
	Exception Flows
	E1 (Invalid/Empty Input): User taps "Check Now" with an empty box → System displays a gentle prompt with a visual icon showing how to paste a link or upload a photo.
	E2 (Network/API Timeout): Scam analyser fails to connect → System defaults to safe protective friction: "We cannot check this right now. Do not click or reply until you ask your helper."
