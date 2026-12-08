
from fastapi import FastAPI, HTTPException
from fastapi.responses import HTMLResponse
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
import sqlite3
import os

app = FastAPI(title="City Care Hospital")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"]
)

# DATABASE
def create_database():
    con = sqlite3.connect("hospital.db")
    con.execute("""
        CREATE TABLE IF NOT EXISTS appointments (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT,
            phone TEXT,
            doctor TEXT,
            date TEXT
        )
    """)
    con.commit()
    con.close()

create_database()


class Appointment(BaseModel):
    name: str
    phone: str
    doctor: str
    date: str


class Chat(BaseModel):
    message: str


# FRONTEND - HTML + CSS
@app.get("/", response_class=HTMLResponse)
def home():
    return """
<!DOCTYPE html>
<html>
<head>
<title>City Care Hospital</title>

<meta name="viewport" content="width=device-width, initial-scale=1">

<style>

body {
    margin: 0;
    font-family: Arial;
    background: #f0f8ff;
    color: #123;
}

header {
    background: #0077b6;
    color: white;
    text-align: center;
    padding: 25px;
}

nav {
    background: #023e8a;
    padding: 15px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 10px;
}

section {
    padding: 25px;
    text-align: center;
}

.card {
    background: white;
    padding: 20px;
    margin: 15px auto;
    max-width: 450px;
    border-radius: 12px;
    box-shadow: 0 3px 10px #ccc;
}

input, select {
    width: 85%;
    padding: 12px;
    margin: 8px;
    border: 1px solid #ccc;
    border-radius: 6px;
}

button {
    background: #0077b6;
    color: white;
    padding: 12px 20px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    margin: 5px;
}

button:hover {
    background: #023e8a;
}

footer {
    background: #023e8a;
    color: white;
    text-align: center;
    padding: 20px;
}

.record {
    background: white;
    padding: 15px;
    margin: 10px auto;
    max-width: 500px;
    border-radius: 10px;
}

#chatMessages {
    text-align: left;
    max-height: 250px;
    overflow-y: auto;
}

</style>
</head>

<body>

<header>
<h1>🏥 City Care Hospital</h1>
<p>Your Health Is Our Priority</p>
</header>

<nav>
<a href="#home">Home</a>
<a href="#doctors">Doctors</a>
<a href="#services">Services</a>
<a href="#appointment">Appointment</a>
<a href="#assistant">AI Assistant</a>
</nav>

<section id="home">
<h2>Welcome to City Care Hospital</h2>
<p>Quality healthcare with experienced doctors.</p>
</section>

<section id="doctors">
<h2>Our Doctors</h2>

<div class="card">
<h3>Dr. Arun</h3>
<p>Cardiologist</p>
</div>

<div class="card">
<h3>Dr. Priya</h3>
<p>Pediatrician</p>
</div>

<div class="card">
<h3>Dr. Kumar</h3>
<p>Neurologist</p>
</div>
</section>

<section id="services">
<h2>Our Services</h2>
<div class="card">Emergency Care</div>
<div class="card">Medical Checkup</div>
<div class="card">Laboratory Services</div>
<div class="card">Pharmacy</div>
</section>

<section id="appointment">
<h2>Book an Appointment</h2>

<div class="card">

<input id="name" placeholder="Patient Name">
<input id="phone" placeholder="Phone Number">

<select id="doctor">
<option>Dr. Arun</option>
<option>Dr. Priya</option>
<option>Dr. Kumar</option>
</select>

<input type="date" id="date">

<button onclick="createAppointment()">
Book Appointment
</button>

<p id="result"></p>

</div>
</section>

<section id="admin">
<h2>Appointment Records</h2>
<div id="records"></div>
</section>

<section id="assistant">
<h2>🤖 AI Hospital Assistant</h2>

<div class="card">

<div id="chatMessages">
<p><b>Assistant:</b> Hello! How can I help you?</p>
</div>

<input id="chatInput" placeholder="Ask your question">

<button onclick="sendMessage()">Send</button>

</div>
</section>

<footer>
<h3>City Care Hospital</h3>
<p>Contact: 9876543210</p>
<p>© 2026 City Care Hospital</p>
</footer>


<script>

// CREATE APPOINTMENT
async function createAppointment() {

    let data = {
        name: document.getElementById("name").value,
        phone: document.getElementById("phone").value,
        doctor: document.getElementById("doctor").value,
        date: document.getElementById("date").value
    };

    if (!data.name || !data.phone || !data.date) {
        alert("Please fill all details");
        return;
    }

    let response = await fetch("/appointments", {
        method: "POST",
        headers: {"Content-Type": "application/json"},
        body: JSON.stringify(data)
    });

    let result = await response.json();

    document.getElementById("result").innerText =
        result.message || result.detail;

    if (response.ok) {
        document.getElementById("name").value = "";
        document.getElementById("phone").value = "";
        document.getElementById("date").value = "";
        loadAppointments();
    }
}


// READ APPOINTMENTS
async function loadAppointments() {

    let response = await fetch("/appointments");
    let records = await response.json();

    let output = document.getElementById("records");
    output.innerHTML = "";

    records.forEach(item => {

        output.innerHTML += `
        <div class="record">
            <h3>${item.name}</h3>
            <p>ID: ${item.id}</p>
            <p>Phone: ${item.phone}</p>
            <p>Doctor: ${item.doctor}</p>
            <p>Date: ${item.date}</p>

            <button onclick="editAppointment(${item.id})">
                Edit
            </button>

            <button onclick="deleteAppointment(${item.id})">
                Delete
            </button>
        </div>`;
    });
}


// UPDATE APPOINTMENT
async function editAppointment(id) {

    let name = prompt("Enter patient name:");
    if (!name) return;

    let phone = prompt("Enter phone number:");
    if (!phone) return;

    let doctor = prompt("Enter doctor:");
    if (!doctor) return;

    let date = prompt("Enter date (YYYY-MM-DD):");
    if (!date) return;

    let response = await fetch("/appointments/" + id, {
        method: "PUT",
        headers: {"Content-Type": "application/json"},
        body: JSON.stringify({name, phone, doctor, date})
    });

    let result = await response.json();
    alert(result.message || result.detail);

    loadAppointments();
}


// DELETE APPOINTMENT
async function deleteAppointment(id) {

    if (!confirm("Delete this appointment?")) return;

    let response = await fetch("/appointments/" + id, {
        method: "DELETE"
    });

    let result = await response.json();
    alert(result.message || result.detail);

    loadAppointments();
}


// AI CHAT
async function sendMessage() {

    let input = document.getElementById("chatInput");
    let message = input.value.trim();

    if (!message) return;

    let chat = document.getElementById("chatMessages");

    let userMessage = document.createElement("p");
    userMessage.textContent = "You: " + message;
    chat.appendChild(userMessage);

    input.value = "";

    try {
        let response = await fetch("/chat", {
            method: "POST",
            headers: {"Content-Type": "application/json"},
            body: JSON.stringify({message})
        });

        let result = await response.json();

        let reply = document.createElement("p");
        reply.textContent = "Assistant: " + (result.reply || result.detail);
        chat.appendChild(reply);

    } catch (error) {
        let reply = document.createElement("p");
        reply.textContent = "Assistant: Unable to connect.";
        chat.appendChild(reply);
    }
}

loadAppointments();

</script>

</body>
</html>
"""


# CREATE API
@app.post("/appointments")
def create_appointment(data: Appointment):

    con = sqlite3.connect("hospital.db")
    cursor = con.cursor()

    cursor.execute("""
        INSERT INTO appointments (name, phone, doctor, date)
        VALUES (?, ?, ?, ?)
    """, (data.name, data.phone, data.doctor, data.date))

    con.commit()
    new_id = cursor.lastrowid
    con.close()

    return {
        "message": "Appointment booked successfully!",
        "id": new_id
    }


# READ API
@app.get("/appointments")
def get_appointments():

    con = sqlite3.connect("hospital.db")
    con.row_factory = sqlite3.Row

    cursor = con.cursor()
    cursor.execute("SELECT * FROM appointments")

    records = [dict(row) for row in cursor.fetchall()]
    con.close()

    return records


# READ SINGLE RECORD
@app.get("/appointments/{id}")
def get_appointment(id: int):

    con = sqlite3.connect("hospital.db")
    con.row_factory = sqlite3.Row

    cursor = con.cursor()
    cursor.execute("SELECT * FROM appointments WHERE id=?", (id,))

    record = cursor.fetchone()
    con.close()

    if record is None:
        raise HTTPException(404, "Appointment not found")

    return dict(record)


# UPDATE API
@app.put("/appointments/{id}")
def update_appointment(id: int, data: Appointment):

    con = sqlite3.connect("hospital.db")
    cursor = con.cursor()

    cursor.execute("""
        UPDATE appointments
        SET name=?, phone=?, doctor=?, date=?
        WHERE id=?
    """, (data.name, data.phone, data.doctor, data.date, id))

    con.commit()
    updated = cursor.rowcount
    con.close()

    if updated == 0:
        raise HTTPException(404, "Appointment not found")

    return {"message": "Appointment updated successfully!"}


# DELETE API
@app.delete("/appointments/{id}")
def delete_appointment(id: int):

    con = sqlite3.connect("hospital.db")
    cursor = con.cursor()

    cursor.execute("DELETE FROM appointments WHERE id=?", (id,))

    con.commit()
    deleted = cursor.rowcount
    con.close()

    if deleted == 0:
        raise HTTPException(404, "Appointment not found")

    return {"message": "Appointment deleted successfully!"}


# AI ASSISTANT
@app.post("/chat")
def chat(data: Chat):

    api_key = os.getenv("GEMINI_API_KEY")

    if not api_key:
        return {
            "reply": "Demo Assistant: Please ask about hospital departments, doctors or appointments. Add Gemini API key to activate AI."
        }

    try:
        from google import genai

        client = genai.Client(api_key=api_key)

        response = client.models.generate_content(
            model="gemini-2.5-flash",
            contents=(
                "You are City Care Hospital's assistant. "
                "Answer general questions about hospital services, "
                "departments and appointments. Do not diagnose or "
                "prescribe medicines. For emergencies, advise "
                "contacting emergency services. Patient asks: "
                + data.message
            )
        )

        return {"reply": response.text}

    except Exception:
        return {"reply": "Sorry, assistant is temporarily unavailable."}


