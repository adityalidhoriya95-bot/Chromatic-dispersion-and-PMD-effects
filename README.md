
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Chromatic Dispersion and PMD Effects | Virtual Labs</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    background: #fff;
    color: #333;
}

/* HEADER */

.header {
    height: 105px;
    display: flex;
    align-items: center;
    padding: 0 30px;
    border-bottom: 8px solid #f47721;
}

.menu {
    font-size: 32px;
    color: #777;
    cursor: pointer;
    margin-right: 55px;
}

.logo {
    display: flex;
    align-items: center;
    gap: 10px;
}

.logo-icon {
    font-size: 45px;
}

.logo-text {
    color: #3987a8;
    font-size: 29px;
    line-height: 28px;
}

.logo-text span {
    color: #82b64b;
}

.logo small {
    display: block;
    font-size: 10px;
    color: #777;
    text-align: center;
    margin-top: 5px;
}

/* BREADCRUMB */

.breadcrumb {
    padding: 35px 0 25px;
    font-size: 27px;
    color: #5388a5;
}

.breadcrumb span {
    color: #4787a9;
    margin: 0 10px;
}

/* MAIN LAYOUT */

.container {
    display: flex;
    min-height: calc(100vh - 180px);
}

/* SIDEBAR */

.sidebar {
    width: 195px;
    min-width: 195px;
    border-right: 1px solid #ddd;
    padding: 15px 0;
    transition: 0.3s;
}

.sidebar a {
    display: block;
    padding: 14px 28px;
    text-decoration: none;
    color: #526779;
    font-size: 21px;
    font-weight: 600;
    cursor: pointer;
}

.sidebar a:hover,
.sidebar a.active {
    color: #ed782c;
}

/* CONTENT */

.content {
    flex: 1;
    padding: 65px 35px;
    min-width: 0;
}

.content h1 {
    text-align: right;
    color: #4d9ab9;
    font-size: 34px;
    font-weight: 400;
    padding-bottom: 20px;
    border-bottom: 1px solid #ddd;
}

.content h2 {
    font-size: 23px;
    font-weight: 400;
    margin-top: 25px;
    color: #333;
}

.content p {
    font-size: 18px;
    line-height: 1.8;
    margin-top: 20px;
}

.content ul {
    margin: 20px 0 0 25px;
    line-height: 2;
    font-size: 17px;
}

/* SIMULATION BUTTON */

.simulation-button {
    display: inline-block;
    margin-top: 25px;
    padding: 13px 25px;
    background: #f47721;
    color: white;
    text-decoration: none;
    border-radius: 4px;
    font-size: 17px;
}

.simulation-button:hover {
    background: #d96116;
}

/* RESPONSIVE */

@media(max-width: 700px) {
    .header {
        height: 85px;
    }

    .menu {
        margin-right: 25px;
    }

    .breadcrumb {
        font-size: 17px;
        padding: 25px 10px;
    }

    .sidebar {
        width: 135px;
        min-width: 135px;
    }

    .sidebar a {
        font-size: 15px;
        padding: 13px 12px;
    }

    .content {
        padding: 35px 15px;
    }

    .content h1 {
        font-size: 23px;
    }

    .content h2 {
        font-size: 19px;
    }
}
</style>
</head>

<body>

<!-- HEADER -->

<header class="header">
    <div class="menu" onclick="toggleSidebar()">☰</div>

    <div class="logo">
        <div class="logo-icon">🧪</div>
        <div>
            <div class="logo-text">
                Virtual <span>Labs</span>
            </div>
            <small>An Educational Virtual Laboratory</small>
        </div>
    </div>
</header>

<!-- BREADCRUMB -->

<div class="breadcrumb">
    Physical Sciences <span>❯</span>
    Optical Communication <span>❯</span>
    Experiments
</div>

<!-- MAIN PAGE -->

<div class="container">

    <!-- SIDEBAR -->

    <nav class="sidebar" id="sidebar">

        <a class="active" onclick="showPage('aim',this)">Aim</a>

        <a onclick="showPage('theory',this)">Theory</a>

        <a onclick="showPage('pretest',this)">Pretest</a>

        <a onclick="showPage('procedure',this)">Procedure</a>

        <a onclick="showPage('simulation',this)">Simulation</a>

        <a onclick="showPage('posttest',this)">Posttest</a>

        <a onclick="showPage('references',this)">References</a>

        <a onclick="showPage('feedback',this)">Feedback</a>

    </nav>

    <!-- MAIN CONTENT -->

    <main class="content" id="content">

        <h1>Chromatic Dispersion and PMD Effects</h1>

        <h2>Aim</h2>

        <p>
        To study the effects of chromatic dispersion and
        polarization mode dispersion (PMD) on optical signals
        transmitted through optical fiber communication systems.
        </p>

    </main>

</div>

<script>

const pages = {

aim: `
<h1>Chromatic Dispersion and PMD Effects</h1>
<h2>Aim</h2>
<p>
To study the effects of chromatic dispersion and polarization
mode dispersion (PMD) on optical signals transmitted through
optical fiber communication systems.
</p>
`,

theory: `
<h1>Chromatic Dispersion and PMD Effects</h1>
<h2>Theory</h2>
<p>
Chromatic dispersion occurs because different wavelength
components of an optical signal travel at different velocities
through an optical fiber.
</p>
<p>
Polarization Mode Dispersion (PMD) occurs because different
polarization modes travel at different speeds in the fiber.
These effects cause pulse broadening and signal distortion.
</p>
`,

pretest: `
<h1>Pretest</h1>
<h2>Test Your Knowledge</h2>
<p>1. What is chromatic dispersion?</p>
<p>2. What is polarization mode dispersion?</p>
<p>3. What causes pulse broadening in optical fibers?</p>
`,

procedure: `
<h1>Procedure</h1>
<h2>Experimental Procedure</h2>
<ul>
<li>Open the optical fiber simulation.</li>
<li>Set the input optical signal parameters.</li>
<li>Adjust the chromatic dispersion value.</li>
<li>Observe the output optical pulse.</li>
<li>Change the PMD parameter.</li>
<li>Compare the output signals.</li>
</ul>
`,

simulation: `
<h1>Simulation</h1>
<h2>Virtual Experiment</h2>
<p>
Click below to open the interactive Chromatic Dispersion
and PMD Effects simulation.
</p>
<a class="simulation-button"
href="./experiment/simulation/lab.html">
Start Simulation
</a>
`,

posttest: `
<h1>Posttest</h1>
<h2>Test Your Understanding</h2>
<p>1. Explain chromatic dispersion.</p>
<p>2. How does PMD affect optical transmission?</p>
<p>3. How can dispersion be minimized?</p>
`,

references: `
<h1>References</h1>
<h2>Reference Materials</h2>
<ul>
<li>Optical Fiber Communications textbooks.</li>
<li>Optical Fiber Communication research papers.</li>
<li>Virtual Labs learning resources.</li>
</ul>
`,

feedback: `
<h1>Feedback</h1>
<h2>Share Your Feedback</h2>
<p>
Your feedback is valuable for improving this virtual experiment.
</p>
<textarea id="feedbackText"
placeholder="Enter your feedback here..."
style="width:100%;height:120px;margin-top:20px;padding:12px;">
</textarea>
<br>
<button class="simulation-button"
onclick="alert('Thank you for your feedback!')">
Submit
</button>
`

};

function showPage(page, element) {

    document.getElementById("content").innerHTML = pages[page];

    document.querySelectorAll(".sidebar a").forEach(link => {
        link.classList.remove("active");
    });

    element.classList.add("active");
}

function toggleSidebar() {

    const sidebar = document.getElementById("sidebar");

    sidebar.style.display =
        sidebar.style.display === "none" ? "block" : "none";

}

</script>

</body>
</html>
