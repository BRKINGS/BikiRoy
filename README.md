<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Biki Roy | Portfolio</title>

<style>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    background: #f4f6f9;
}

header {
    background: #0a66c2;
    color: white;
    text-align: center;
    padding: 40px 20px;
}

section {
    padding: 30px;
    margin: 20px;
    background: white;
    border-radius: 10px;
}

h2 {
    color: #0a66c2;
}

.btn {
    background: #0a66c2;
    color: white;
    padding: 10px 15px;
    border: none;
    cursor: pointer;
    border-radius: 5px;
}

input, textarea {
    width: 100%;
    margin: 10px 0;
    padding: 10px;
}

</style>
</head>

<body>

<header>
    <h1 id="name">BIKI ROY</h1>
    <p id="title">Customer Service | E-Commerce Specialist</p>
    <p>Kolkata, India | 8335900656 | roy8335900656@gmail.com</p>
</header>

<section>
    <h2>Career Objective</h2>
    <p id="objective">
        Seeking a position to utilize my skills and abilities in an organization that offers growth while being resourceful and innovative.
    </p>
</section>

<section>
    <h2>Experience</h2>
    <ul id="experience">
        <li><b>Customer Care Executive - IPPB</b><br>
        Handled banking queries, transactions, KYC updates, CRM tracking.</li>

        <li><b>E-Commerce Specialist - Growth Optics</b><br>
        Managed listings, SEO, inventory, and performance optimization.</li>

        <li><b>Customer Service Associate - More Retail</b><br>
        POS billing, customer support, inventory management.</li>
    </ul>
</section>

<section>
    <h2>Skills</h2>
    <ul id="skills">
        <li>Customer Service</li>
        <li>CRM & MIS</li>
        <li>SEO Optimization</li>
        <li>Sales & Communication</li>
    </ul>
</section>

<section>
    <h2>Edit Your Resume (Live)</h2>
    <input type="text" id="editName" placeholder="Enter Name">
    <textarea id="editObjective" placeholder="Edit Objective"></textarea>
    <button class="btn" onclick="updateResume()">Update</button>
</section>

<script>
function updateResume() {
    document.getElementById("name").innerText =
        document.getElementById("editName").value;

    document.getElementById("objective").innerText =
        document.getElementById("editObjective").value;
}
</script>

</body>
</html>
