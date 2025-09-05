<section id="login" class="container">
  <div class="login-box">
    <h2>Login</h2>
    <form id="loginForm">
      <input type="email" id="email" placeholder="Enter your email" required>
      <button class="btn" variant="primary" type="submit">Login</button>
    </form>
    <p id="secretKey" style="display:none; margin-top:15px; font-weight:700; font-size:20px; color:var(--brand)">
      key: VITHEBEST
    </p>
  </div>
</section>

<script>
async function verifyEmail(email) {
  // ⚡ Get a free API key here: https://www.abstractapi.com/email-verification-validation-api
  const apiKey = "YOUR_API_KEY"; 
  const url = `https://emailvalidation.abstractapi.com/v1/?api_key=${apiKey}&email=${encodeURIComponent(email)}`;

  try {
    const response = await fetch(url);
    const data = await response.json();

    if (data.deliverability === "DELIVERABLE") {
      // ✅ Email exists
      document.getElementById("secretKey").style.display = "block";
    } else {
      alert("❌ Email does not exist or is invalid!");
    }
  } catch (error) {
    console.error("Error checking email:", error);
    alert("Something went wrong while verifying the email.");
  }
}

document.getElementById("loginForm").addEventListener("submit", function(e) {
  e.preventDefault();
  const email = document.getElementById("email").value;
  verifyEmail(email);
});
</script>
