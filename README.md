# thelifecalender-

💡 The Concept
We often say "time flies," but we rarely see it happen. The Life Calendar is a minimalist productivity tool designed to give you a visual reality check.

Every year has 365 days.

🟠 Orange dots represent the days you've already lived this year.

⚪ White dots represent the empty canvas you have left.

Our goal was to create a "one-click" service where users can get this visualization as a daily-updating dashboard or wallpaper for just ₹2. It’s micro-SaaS at its simplest.

🚀 How it Works
The Grid: A dynamic HTML5 Canvas renders a 365-dot grid based on the current system date.

The Paywall: A seamless UPI integration for a nominal fee of ₹2.

The Backend: Uses Google Apps Script and Google Sheets as a "Zero-Cost Database" to verify transactions.

The Notification: Once the admin (Code & Connect) verifies the Transaction ID, a Web Push notification is sent to the user to activate their "Applied" state.

🛠️ Tech Stack
Frontend: HTML5, Tailwind CSS, JavaScript (Vanilla).

Engine: Canvas API (for high-performance rendering).

Database/Admin: Google Sheets API + Google Apps Script.

Notifications: Firebase Cloud Messaging (FCM).

Deployment: Vercel / GitHub Pages.

📂 Project Structure
Bash
├── index.html          # Main landing page & Dot Grid logic
├── style.css           # Minimalist Dark Mode styling
├── app.js              # Date calculations & Canvas rendering
├── payment.js          # UPI Intent logic & Form handling
├── sw.js               # Service Worker for PWA & Push Notifications
└── README.md           # You are here!
⚙️ Setup & Installation
If you want to run a local version or contribute:

Clone the repo:

Bash
git clone https://github.com/your-username/the-life-calendar.git
Configure Google Sheets:

Create a Google Sheet with headers: Timestamp, Name, Phone, TransID, Status.

Deploy a Google Apps Script as a Web App to handle POST requests.

Add your Script URL to payment.js.

Firebase Setup:

Create a Firebase project and paste your firebaseConfig into app.js.

Live Server:

Open index.html via Live Server in VS Code to see the grid in action.

📈 Roadmap
[ ] PWA Support: Allow users to "Install" the calendar as an app.

[ ] Custom Themes: Let users choose colors other than Orange/White.

[ ] Auto-Wallpaper: Integration with Android shortcuts to auto-update phone backgrounds.

[ ] Global Support: Currency conversion for users outside India.

🤝 Contributing
We love collaborators! If you have an idea to make the rendering smoother or the payment flow faster:

Fork the Project.

Create your Feature Branch (git checkout -b feature/AmazingFeature).

Commit your Changes (git commit -m 'Add some AmazingFeature').

Push to the Branch (git push origin feature/AmazingFeature).

Open a Pull Request.

📩 Contact
Deepak Kumar Upadhyay Co-Technical Head, ITSA Agency: Code & Connect

Location: Mumbai, India

"The bad news is time flies. The good news is you're the pilot." — Michael Altshuler
