<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sun Studio Development | Enterprise AI, CRM, & BPO Engines</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Syne:wght@700;800&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --bg-obsidian: #09090B;
            --bg-card: #141419;
            --solar-gold: #F59E0B;
            --solar-glow: rgba(245, 158, 11, 0.15);
            --text-platinum: #E4E4E7;
            --text-muted: #A1A1AA;
            --border-color: #27272A;
        }


        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }


        body {
            background-color: var(--bg-obsidian);
            color: var(--text-platinum);
            font-family: 'Inter', sans-serif;
            overflow-x: hidden;
            line-height: 1.6;
        }


        h1, h2, h3 {
            font-family: 'Syne', sans-serif;
            font-weight: 800;
            letter-spacing: -0.02em;
        }


        /* Live Status Ticker */
        .ticker-wrap {
            width: 100%;
            background: #111115;
            border-bottom: 1px solid var(--border-color);
            padding: 10px 0;
            font-size: 0.8rem;
            font-family: monospace;
            color: var(--solar-gold);
            overflow: hidden;
            white-space: nowrap;
        }


        .ticker {
            display: inline-block;
            animation: marquee 25s linear infinite;
        }


        @keyframes marquee {
            0% { transform: translate3d(0, 0, 0); }
            100% { transform: translate3d(-50%, 0, 0); }
        }


        /* Navigation */
        nav {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }


        .logo {
            font-family: 'Syne', sans-serif;
            font-size: 1.5rem;
            color: #fff;
            text-decoration: none;
        }


        .logo span {
            color: var(--solar-gold);
        }


        .btn-primary {
            background-color: var(--solar-gold);
            color: #000;
            padding: 12px 24px;
            border-radius: 6px;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.3s ease;
            display: inline-block;
            border: 1px solid var(--solar-gold);
        }


        .btn-primary:hover {
            background-color: transparent;
            color: var(--solar-gold);
            box-shadow: 0 0 15px var(--solar-glow);
        }


        /* Hero Section */
        header {
            max-width: 1200px;
            margin: 80px auto 40px auto;
            padding: 0 20px;
            text-align: center;
        }


        header h1 {
            font-size: 3.5rem;
            line-height: 1.1;
            margin-bottom: 20px;
            color: #fff;
        }


        header p {
            max-width: 700px;
            margin: 0 auto 35px auto;
            font-size: 1.2rem;
            color: var(--text-muted);
        }


        /* 4 Pillars Section */
        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin: 100px 0 40px 0;
        }


        .grid-pillars {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }


        .pillar-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            padding: 30px;
            border-radius: 8px;
            transition: all 0.3s ease;
        }


        .pillar-card:hover {
            border-color: var(--solar-gold);
            transform: translateY(-5px);
        }


        .pillar-num {
            color: var(--solar-gold);
            font-family: monospace;
            font-size: 0.9rem;
            margin-bottom: 15px;
            display: block;
        }


        .pillar-card h3 {
            font-size: 1.5rem;
            margin-bottom: 15px;
            color: #fff;
        }


        .pillar-card p {
            color: var(--text-muted);
            font-size: 0.95rem;
        }


        /* Interactive Calculator Section */
        .calculator-container {
            max-width: 800px;
            margin: 100px auto;
            padding: 40px;
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }


        .calc-option {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 15px 0;
            border-bottom: 1px solid var(--border-color);
        }


        .calc-option:last-of-type {
            border-bottom: none;
        }


        .checkbox-container {
            position: relative;
            cursor: pointer;
            font-size: 1.1rem;
            user-select: none;
            padding-right: 35px;
        }


        .checkbox-container input {
            position: absolute;
            opacity: 0;
            cursor: pointer;
            height: 0;
            width: 0;
        }


        .checkmark {
            position: absolute;
            top: 4px;
            right: 0;
            height: 20px;
            width: 20px;
            background-color: #27272A;
            border-radius: 4px;
        }


        .checkbox-container:hover input ~ .checkmark {
            background-color: #3F3F46;
        }


        .checkbox-container input:checked ~ .checkmark {
            background-color: var(--solar-gold);
        }


        .price-display {
            margin-top: 30px;
            display: flex;
            justify-content: space-around;
            background: #000;
            padding: 20px;
            border-radius: 8px;
            border: 1px dashed var(--solar-gold);
            text-align: center;
        }


        .price-box span {
            display: block;
            font-size: 0.85rem;
            color: var(--text-muted);
            text-transform: uppercase;
            margin-bottom: 5px;
        }


        .price-box div {
            font-size: 1.8rem;
            font-family: 'Syne', sans-serif;
            color: var(--solar-gold);
        }


        .calc-action {
            text-align: center;
            margin-top: 30px;
        }


        /* Footer */
        footer {
            text-align: center;
            padding: 40px 20px;
            border-top: 1px solid var(--border-color);
            color: var(--text-muted);
            font-size: 0.85rem;
            margin-top: 100px;
        }


        /* Responsiveness */
        @media(max-width: 768px) {
            header h1 { font-size: 2.3rem; }
            .price-display { flex-direction: column; gap: 20px; }
        }
    </style>
</head>
<body>


    <!-- Live System Ticker -->
    <div class="ticker-wrap">
        <div class="ticker">
            [SUN STUDIO LEAD GEN]: Automated scrapers optimized &nbsp;&nbsp;&nbsp;&nbsp;●&nbsp;&nbsp;&nbsp;&nbsp; 
            [SUN STUDIO CRM]: 2,419 Core Leads Routed Real-time &nbsp;&nbsp;&nbsp;&nbsp;●&nbsp;&nbsp;&nbsp;&nbsp; 
            [BPO LOGISTICS]: Bilingual Tier-1 Support Active (CSAT 99.4%) &nbsp;&nbsp;&nbsp;&nbsp;●&nbsp;&nbsp;&nbsp;&nbsp;
            [SUN STUDIO LEAD GEN]: Automated scrapers optimized &nbsp;&nbsp;&nbsp;&nbsp;●&nbsp;&nbsp;&nbsp;&nbsp; 
            [SUN STUDIO CRM]: 2,419 Core Leads Routed Real-time
        </div>
    </div>


    <!-- Navigation -->
    <nav>
        <a href="#" class="logo">SUN STUDIO<span>.DEVELOPMENT</span></a>
        <a href="#quote" class="btn-primary">Build Your Architecture</a>
    </nav>


    <!-- Hero -->
    <header>
        <h1>We Build the Systems.<br>We Source the Leads.<br>We Drive the Sales.</h1>
        <p>Sun Studio Development engineers high-performance custom AI engines, proprietary CRMs, targeted lead generation tech, and elite human BPO operations to scale your revenue architecture on complete autopilot.</p>
        <a href="#quote" class="btn-primary">Launch Project Configurator</a>
    </header>


    <!-- Pillars Grid -->
    <h2 class="section-title">The 4-Stage Revenue Engine</h2>
    <div class="grid-pillars">
        <div class="pillar-card">
            <span class="pillar-num">STAGE // 01</span>
            <h3>Attract (Lead Gen)</h3>
            <p>We program bespoke B2B scrapers and proprietary discovery pipelines that unearth ready-to-buy decision-makers tailored exactly to your ideal client persona.</p>
        </div>
        <div class="pillar-card">
            <span class="pillar-num">STAGE // 02</span>
            <h3>Capture (Front-End)</h3>
            <p>Stunning, hyper-optimized landing pages and digital frameworks engineered for raw conversion speed, ensuring cold traffic locks into your ecosystem instantly.</p>
        </div>
        <div class="pillar-card">
            <span class="pillar-num">STAGE // 03</span>
            <h3>Convert (Custom CRM)</h3>
            <p>Say goodbye to generic tools. We deploy standalone, intelligent CRMs that organize, track, and score your customer pipeline while minimizing manual error.</p>
        </div>
        <div class="pillar-card">
            <span class="pillar-num">STAGE // 04</span>
            <h3>Deliver (Elite BPO)</h3>
            <p>Scale support effortlessly. Our elite, highly managed workforce runs system logistics, inbound triage, and outbound growth loops directly inside your new tech 24/7.</p>
        </div>
    </div>


    <!-- Interactive Calculator -->
    <div class="calculator-container" id="quote">
        <h2 style="text-align: center; margin-bottom: 10px;">Configure Your Architecture</h2>
        <p style="text-align: center; color: var(--text-muted); margin-bottom: 30px; font-size: 0.95rem;">Select your architectural modules below to estimate project setup and recurring optimization fees.</p>
        
        <div class="calc-option">
            <div>
                <h4 style="color:#fff;">Targeted Lead-Gen & Custom Scrapers</h4>
                <p style="font-size:0.85rem; color:var(--text-muted);">Custom built automated list extraction pipeline.</p>
            </div>
            <label class="checkbox-container">
                <input type="checkbox" class="system-calc" data-setup="2500" data-monthly="400" checked onchange="calculateTotal()">
                <span class="checkmark"></span>
            </label>
        </div>


        <div class="calc-option">
            <div>
                <h4 style="color:#fff;">High-Performance Website & Landing System</h4>
                <p style="font-size:0.85rem; color:var(--text-muted);">Conversion-focused, high-speed front-end core.</p>
            </div>
            <label class="checkbox-container">
                <input type="checkbox" class="system-calc" data-setup="3500" data-monthly="200" checked onchange="calculateTotal()">
                <span class="checkmark"></span>
            </label>
        </div>


        <div class="calc-option">
            <div>
                <h4 style="color:#fff;">Proprietary Custom CRM Hub & Workflows</h4>
                <p style="font-size:0.85rem; color:var(--text-muted);">Private software infrastructure built entirely for your workflows.</p>
            </div>
            <label class="checkbox-container">
                <input type="checkbox" class="system-calc" data-setup="6000" data-monthly="600" checked onchange="calculateTotal()">
                <span class="checkmark"></span>
            </label>
        </div>


        <div class="calc-option">
            <div>
                <h4 style="color:#fff;">Managed BPO Support & Customer CX Engine</h4>
                <p style="font-size:0.85rem; color:var(--text-muted);">Dedicated, bilingual management & 24/7 system maintenance.</p>
            </div>
            <label class="checkbox-container">
                <input type="checkbox" class="system-calc" data-setup="3000" data-monthly="1800" onchange="calculateTotal()">
                <span class="checkmark"></span>
            </label>
        </div>


        <div class="price-display">
            <div class="price-box">
                <span>One-Time System Build</span>
                <div id="setup-cost">$12,000</div>
            </div>
            <div class="price-box">
                <span>Monthly Managed Operations</span>
                <div id="monthly-cost">$1,200</div>
            </div>
        </div>


        <div class="calc-action">
            <a href="mailto:your-email@example.com?subject=Sun%20Studio%20Project%20Build%20Request" class="btn-primary" style="padding: 16px 40px; font-size: 1.1rem;">Lock In Project Scope</a>
        </div>
    </div>


    <!-- Footer -->
    <footer>
        &copy; 2026 Sun Studio Development. All System Architecture Secured.
    </footer>


    <!-- Logic for Interactive Quote Builder -->
    <script>
        function calculateTotal() {
            let checkboxes = document.querySelectorAll('.system-calc');
            let totalSetup = 0;
            let totalMonthly = 0;


            checkboxes.forEach(box => {
                if(box.checked) {
                    totalSetup += parseInt(box.getAttribute('data-setup'));
                    totalMonthly += parseInt(box.getAttribute('data-monthly'));
                }
            });


            document.getElementById('setup-cost').innerText = '$' + totalSetup.toLocaleString();
            document.getElementById('monthly-cost').innerText = '$' + totalMonthly.toLocaleString();
        }
        
        // Initial setup run
        calculateTotal();
    </script>
</body>
</html>
