<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Attendance System</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f6f9;
            padding: 50px;
        }
        .card {
            background: white;
            padding: 25px;
            width: 320px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        h2 {
            margin-top: 0;
            margin-bottom: 20px;
        }
        .input-group {
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 1px solid #eee;
        }
        .input-group select {
            padding: 8px;
            width: 100%;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-size: 14px;
            margin-bottom: 10px;
        }
        p {
            margin: 10px 0;
            color: #333;
        }
        button {
            padding: 10px 15px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
        }
        .button-group {
            display: flex;
            gap: 10px;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        .checkin { background: #2ecc71; color: white; }
        .checkout { background: #e74c3c; color: white; }
        .pause { background: #f39c12; color: white; }
        .resume { background: #3498db; color: white; }
        button:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }
    </style>
</head>
<body>

<div class="card">
    <h2>Attendance</h2>

    <div class="input-group">
        <label for="userIdSelect">Select User:</label><br>
        <select id="userIdSelect" onchange="getStatus()"></select>
    </div>

    <p>Status: <b id="status">Loading...</b></p>
    <p>Check In: <b id="start_time">--</b></p>
    <p>Check Out: <b id="end_time">--</b></p>
    <p>Total Pause Time: <b id="pause_time">--</b></p>

    <div class="button-group">
        <button id="checkinBtn" class="checkin" onclick="checkIn()" style="display:none;">Check In</button>
        <button id="resumeBtn" class="resume" onclick="resumeWork()" style="display:none;">Resume</button>
        <button id="pauseBtn" class="pause" onclick="pauseWork()" style="display:none;">Pause</button>
        <button id="checkoutBtn" class="checkout" onclick="checkOut()" style="display:none;">Check Out</button>
    </div>
</div>

<script>
// =============================
// CONFIGURATION
// =============================
const WEBHOOK_URL = "https://vortexwebclouds.bitrix24.in/rest/201/gkjn5fp4d2uu3icu/";
const ALLOWED_USERS = [711, 575,697];

// =============================
// INITIALIZE DROPDOWN
// =============================
function initDropdown() {
    const select = document.getElementById("userIdSelect");
    ALLOWED_USERS.forEach(id => {
        let option = document.createElement("option");
        option.value = id;
        option.textContent = `User ID: ${id}`;
        select.appendChild(option);
    });
}

// =============================
// HELPER: GET CURRENT USER ID
// =============================
function getUserId() {
    let select = document.getElementById("userIdSelect");
    return select.value ? parseInt(select.value) : ALLOWED_USERS[0];
}

// =============================
// FUNCTION TO CALL BITRIX
// =============================
async function callBitrix(method, params = {}) {
    // Security Check
    const userId = params.USER_ID;
    if (!ALLOWED_USERS.includes(userId)) {
        return { error: "Unauthorized User ID" };
    }

    const url = `${WEBHOOK_URL}${method}.json`;
    
    try {
        const response = await fetch(url, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify(params)
        });
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        return await response.json();
    } catch (error) {
        console.error("Bitrix API Error:", error);
        return { error: error.message };
    }
}

// =============================
// GET STATUS
// =============================
async function getStatus() {
    let uid = getUserId();
    document.getElementById("status").innerText = "Loading...";

    try {
        let data = await callBitrix("timeman.status", { USER_ID: uid });
        console.log(`Status response for User ${uid}:`, data);

        if (data.error) {
            document.getElementById("status").innerText = "Permission Error";
            alert(data.error_description || data.error);
            return;
        }

        let status = data?.result?.STATUS || "CLOSED";
        document.getElementById("status").innerText = status;

        document.getElementById("start_time").innerText = data?.result?.TIME_START ? formatTime(data.result.TIME_START) : "--";
        document.getElementById("end_time").innerText = data?.result?.TIME_FINISH ? formatTime(data.result.TIME_FINISH) : "--";
        document.getElementById("pause_time").innerText = (data?.result?.TIME_LEAKS && data.result.TIME_LEAKS !== "00:00:00") ? data.result.TIME_LEAKS : "--";

        let checkinBtn = document.getElementById("checkinBtn");
        let resumeBtn = document.getElementById("resumeBtn");
        let pauseBtn = document.getElementById("pauseBtn");
        let checkoutBtn = document.getElementById("checkoutBtn");

        // Hide all buttons initially
        checkinBtn.style.display = "none";
        resumeBtn.style.display = "none";
        pauseBtn.style.display = "none";
        checkoutBtn.style.display = "none";

        // Show relevant buttons based on status
        if (status === "CLOSED" || status === "EXPIRED") {
            checkinBtn.style.display = "inline-block";
        } else if (status === "OPENED") {
            pauseBtn.style.display = "inline-block";
            checkoutBtn.style.display = "inline-block";
        } else if (status === "PAUSED") {
            resumeBtn.style.display = "inline-block";
            checkoutBtn.style.display = "inline-block";
        }
    } catch (error) {
        console.error(error);
        document.getElementById("status").innerText = "Connection Error";
    }
}

// =============================
// ACTIONS (CHECK IN, PAUSE, RESUME, CHECK OUT)
// =============================
async function performAction(method, btnId, loadingText, successMsg) {
    let uid = getUserId();
    let btn = document.getElementById(btnId);
    let originalText = btn.innerText;
    
    btn.disabled = true;
    btn.innerText = loadingText;

    try {
        let data = await callBitrix(method, { USER_ID: uid });

        if (data.error) {
            alert(data.error_description || data.error);
        } else {
            alert(successMsg);
        }
        getStatus();
    } catch (error) {
        console.error(error);
        alert(`${method} failed`);
    }

    btn.disabled = false;
    btn.innerText = originalText;
}

function checkIn() { performAction('timeman.open', 'checkinBtn', 'Checking In...', '✅ Check-in successful'); }
function pauseWork() { performAction('timeman.pause', 'pauseBtn', 'Pausing...', '⏸ Workday paused'); }
function resumeWork() { performAction('timeman.open', 'resumeBtn', 'Resuming...', '▶ Workday resumed'); }
function checkOut() { performAction('timeman.close', 'checkoutBtn', 'Checking Out...', '✅ Check-out successful'); }

// =============================
// FORMAT TIME
// =============================
function formatTime(datetime) {
    let d = new Date(datetime);
    return d.toLocaleTimeString('en-IN', {
        hour: '2-digit',
        minute: '2-digit'
    });
}

// =============================
// INITIALIZATION
// =============================
initDropdown();
getStatus();

</script>
</body>
</html>
