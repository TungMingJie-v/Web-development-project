Use case: Link & Message Safety Check Management 
	Primary Actor: PWID 
	Secondary Actor: Trusted Supporter 
	CRUD Mapping:
  	Create: Submit a suspicious URL, SMS text, or screenshot for a safety scan.
  	Retrieve: View scan results (Easy-Read explanation) and past scan history.
  	Update: Mark a completed check as "safe / avoided”
  	Delete: Delete old scan records from personal history to keep the dashboard clutter-free.
	Pre-conditions: User is logged in; user has copied a suspicious link/message or uploaded a screenshot.
	Post-conditions: Safety check record is saved to the database; protective friction screen is displayed if risk is Medium/High; optional alert triggered if user requests help.
	Main Flow :
	User opens the "Safety Check" tool and pastes a suspicious SMS/link.
	System analyses the input for scam indicators (urgent language, suspicious domain, requests for OTP/NRIC).
	System displays a calm, visual result screen with 3 simple bullet points and an audio "Read Aloud" button.
	User tags the check as "safe / avoided" or deletes older entries from their history list.
	Exception Flows
	E1 (Invalid/Empty Input): User taps "Check If Safe" with an empty box → System displays a gentle prompt with a visual icon showing how to paste a link or upload a photo.
	E2 (Network/API Timeout): Scam analyser fails to connect → System defaults to safe protective friction: "We cannot check this right now. Do not click or reply until you ask your helper."
	FIgma prompts:
		1.create a webapp where it caters towards a person with intelectual disability. for use cases,
	Design a mobile web app wireframe for a Person with Intellectual Disabilities (PWID) called 'Link & Message Safety Check'. Include 3 screens: (1) Input Screen with a large 'Paste Message or Link' box, an 'Upload 			Screenshot' button with a camera icon, and a big 'Check If Safe' button. (2) Result Screen showing a Red 'DANGER - Likely a Scam' banner, 3 short Easy-Read bullet points explaining why, a 'Read Aloud' speaker button, a 		'Stop & Go Back' primary button, and an 'Ask My Helper' secondary button. (3) Scan History List where the user can filter, update status labels ('Safe', 'Avoided'), or delete past checks. Use large fonts (18px+), high 		contrast, generous spacing, and simple icons."

		2.why does the buttons not work
		3.make it clickcable and coloured black and white
		4.sample screenshot doesnt work
		5.the scan history also doesnt actually keep track
		6.E1 (Invalid/Empty Input): User taps "Check Now" with an empty box → System displays a gentle prompt with a visual icon showing how to paste a link or upload a photo.
		E2 (Network/API Timeout): Scam analyser fails to connect → System defaults to safe protective friction: "We cannot check this right now. Do not click or reply until you ask your helper." both of these were not 				addresssed
