### **wayne: Profile & Support Level Management**

* **Primary Actor:** PMID (User)  
* **Secondary Actor:** Trusted Supporter (assists during onboarding if needed)  
* **CRUD Mapping:**

  * **Create:** Set up initial user profile, choose accessibility preferences, and select a Support Tier during onboarding.  
  * **Retrieve:** View current profile card, active Support Tier (*Guided, Balanced, Independent*), and accessibility settings.  
  * **Update:** Adjust cognitive accessibility settings (font size, Easy-Read icons, voice read-aloud) or upgrade/downgrade Support Tier as independence changes.  
  * **Delete:** Reset accessibility customizations to default or delete account/profile data.  
* **Pre-conditions:** User has registered an account.  
* **Post-conditions:** UI across the entire web app dynamically adapts to the saved accessibility and support tier settings.  
* **Main Flow:**

  * New user completes a 3-step visual onboarding to create their profile and pick their starting Support Level (Create).  
  * User opens "My Profile & Settings" to view their current level (e.g., *Level 2: Balanced Support — Alerts sent only for high-risk links*) (Retrieve).  
  * As the user gains confidence, they switch from *Level 1 (Guided)* to *Level 2 (Balanced)* and enable "Voice Read-Aloud" (Update).  
  * User can tap "Reset to Default Settings" (Delete customization) or "Delete My Account" if leaving the platform (Delete).  
* **Exception Flows:**

  * **E1 (Conflicting Settings):** User selects "Independent Mode" while a mandatory guardian lock was previously co-set → System notifies the user that a co-review prompt will be sent to their supporter before lowering protection thresholds.

### **AI Wireframe Prompt Input (Member 4):**

Original:

Design a mobile web wireframe for "Profile & Support Level Management" for users with intellectual disabilities. Include 2 screens.Screen 1 should display the user's profile picture, name, and 3 support levels: Extra Help, Balanced, and Independent.Screen 2 should include accessibility settings such as text-to-speech, larger text, and simplified icons.

Final Prompt after tweaking:

"Design a mobile web wireframe for 'Profile & Support Level Management' designed for users with intellectual disabilities. Include 2 screens: (1) 'My Profile & Support Level' showing user avatar, name, and 3 selectable Support Level cards with clear icons and simple descriptions ('Level 1: Extra Help', 'Level 2: Balanced', 'Level 3: Independent'). (2) 'Display & Sound Settings' with big toggle switches for 'Read Text Out Loud', 'Extra Large Text', and 'Simple Icons', plus a 'Save Settings' button and a 'Reset to Default' link. Ensure clean layout, high contrast, and supportive tone."

