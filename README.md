# text-to-speech
I am making this app for some content creators because they face a lot of problems in generating captions during editing. I just want this project of mine to be successful.
<!-- Add this in your frontend index.html or a new component -->
<div id="reminder-container"></div>

<script>
const checklist = [
  "Add OPENAI_API_KEY and STRIPE_SECRET_KEY in backend .env",
  "Install backend/frontend dependencies",
  "Install ffmpeg on system",
  "Test locally: upload video, check captions, credits, payments",
  "Deploy backend on Render/Heroku/Vercel",
  "Deploy frontend on Vercel/Netlify",
  "Test payment flows: Stripe & UPI",
  "Monitor usage: credits, Stripe dashboard, transcription jobs",
  "Promote on social media",
  "Iterate & improve features"
];

let current = 0;

function showReminder() {
  if (current >= checklist.length) {
    document.getElementById('reminder-container').innerHTML = "<b>🎉 All launch tasks completed!</b>";
    return;
  }
  const task = checklist[current];
  const div = document.getElementById('reminder-container');
  div.innerHTML = `<b>Reminder:</b> ${task} <button onclick="doneTask()">Done</button>`;
  // Optional: browser notification
  if (Notification.permission === "granted") {
    new Notification("VideoCaptioner Launch Reminder", { body: task });
  }
}

function doneTask() {
  current++;
  showReminder();
}

// Request notification permission
if (Notification.permission !== "granted") {
  Notification.requestPermission();
}

// Show first reminder
showReminder();
</script>
