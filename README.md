#DOCTORAPPOINTMENT
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Doctor Online Appointment</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        body { font-family: 'Segoe UI', Arial, sans-serif; margin: 0; padding: 0; background: linear-gradient(135deg, #e3f0ff 0%, #f4f8fb 100%); }
        header { background: #1976d2; color: #fff; padding: 20px 0 10px 0; text-align: center; position: relative; }
        .logo { width: 60px; height: 60px; border-radius: 50%; vertical-align: middle; margin-right: 15px; box-shadow: 0 2px 8px #1565c0; background: #fff; object-fit: cover; }
        .header-content { display: flex; align-items: center; justify-content: center; gap: 15px; }
        nav { background: #1565c0; padding: 12px; text-align: center; }
        nav a { color: #fff; margin: 0 18px; text-decoration: none; font-weight: 500; letter-spacing: 1px; }
        nav a:hover { text-decoration: underline; }
        .container { max-width: 950px; margin: 35px auto; background: #fff; padding: 35px; border-radius: 12px; box-shadow: 0 4px 16px #b3c6e0; }
        h2 { color: #1976d2; margin-top: 0; }
        form { margin-top: 20px; }
        label { display: block; margin: 10px 0 5px; font-weight: 500; }
        input, select, textarea { width: 100%; padding: 10px; margin-bottom: 18px; border: 1px solid #b3c6e0; border-radius: 5px; font-size: 1rem; }
        button { background: #1976d2; color: #fff; padding: 12px 28px; border: none; border-radius: 5px; cursor: pointer; font-size: 1rem; font-weight: 600; }
        button:hover { background: #1565c0; }
        .section { margin-bottom: 45px; }
        ul { margin: 0 0 0 22px; }
        .doctor-list { display: flex; gap: 30px; margin: 20px 0 10px 0; }
        .doctor-card { background: #f4f8fb; border-radius: 8px; box-shadow: 0 2px 8px #e3eaf5; padding: 15px; text-align: center; width: 180px; transition: transform 0.2s, box-shadow 0.2s; }
        .doctor-card:hover { transform: translateY(-6px) scale(1.04); box-shadow: 0 6px 20px #b3c6e0; }
        .doctor-photo { width: 80px; height: 80px; border-radius: 50%; object-fit: cover; box-shadow: 0 2px 8px #b3c6e0; margin-bottom: 10px; }
        .doctor-name { font-weight: 600; color: #1976d2; }
        .doctor-specialty { color: #555; font-size: 0.97rem; }
        .form-section-title { font-size: 1.1rem; color: #1565c0; margin: 25px 0 10px 0; font-weight: 600; }
        @media (max-width: 700px) {
            .container { padding: 10px; }
            .doctor-list { flex-direction: column; align-items: center; }
            .doctor-card { width: 90%; }
            .header-content { flex-direction: column; gap: 5px; }
        }
    </style>
</head>
<body>
    <header>
        <div class="header-content">
            <img src="logo.png" alt="Doctor Portal Logo" class="logo" onerror="this.src='https://via.placeholder.com/60x60?text=Logo';">
            <div>
                <h1 style="margin:0;">Doctor Online Appointment Portal</h1>
                <p style="margin:0;">Book appointments, consult doctors, and manage your health online</p>
            </div>
        </div>
    </header>
    <nav>
        <a href="#patient">Patient</a>
        <a href="#doctor">Doctor</a>
        <a href="#appointment">Book Appointment</a>
        <a href="#contact">Contact</a>
    </nav>
    <div class="container">
        <div class="section" id="patient">
            <h2>For Patients</h2>
            <ul>
                <li>Register and login to your account</li>
                <li>Search for doctors by specialty, location, or name</li>
                <li>View doctor profiles, ratings, and availability</li>
                <li>Book, reschedule, or cancel appointments</li>
                <li>Receive appointment reminders via email/SMS</li>
                <li>Consult doctors via video call or chat</li>
                <li>Access your medical records and prescriptions</li>
                <li>Provide feedback and rate doctors</li>
            </ul>
        </div>
        <div class="section" id="doctor">
            <h2>For Doctors</h2>
            <ul>
                <li>Register and manage your profile</li>
                <li>Set your availability and appointment slots</li>
                <li>View and manage patient appointments</li>
                <li>Consult with patients via video call or chat</li>
                <li>Access patient medical history</li>
                <li>Write and share prescriptions online</li>
                <li>Receive patient feedback and ratings</li>
                <li>Manage billing and payments</li>
            </ul>
        </div>
        <div class="section" id="appointment">
            <h2>Book an Appointment</h2>
            <div class="doctor-list">
                <div class="doctor-card">
                    <img src="dr_smith.jpg" alt="Dr. Smith" class="doctor-photo" onerror="this.src='https://randomuser.me/api/portraits/men/32.jpg';">
                    <div class="doctor-name">Dr. Smith</div>
                    <div class="doctor-specialty">Cardiologist</div>
                </div>
                <div class="doctor-card">
                    <img src="dr_jones.jpg" alt="Dr. Jones" class="doctor-photo" onerror="this.src='https://randomuser.me/api/portraits/women/44.jpg';">
                    <div class="doctor-name">Dr. Jones</div>
                    <div class="doctor-specialty">Dermatologist</div>
                </div>
                <div class="doctor-card">
                    <img src="dr_lee.jpg" alt="Dr. Lee" class="doctor-photo" onerror="this.src='https://randomuser.me/api/portraits/men/65.jpg';">
                    <div class="doctor-name">Dr. Lee</div>
                    <div class="doctor-specialty">Pediatrician</div>
                </div>
            </div>
            <form>
                <div class="form-section-title">Patient Details</div>
                <label for="fullName">Full Name</label>
                <input type="text" id="fullName" name="fullName" required>

                <label for="dob">Age / Date of Birth</label>
                <input type="date" id="dob" name="dob" required>

                <label for="gender">Gender</label>
                <select id="gender" name="gender" required>
                    <option value="">--Select--</option>
                    <option>Male</option>
                    <option>Female</option>
                    <option>Other</option>
                    <option>Prefer not to say</option>
                </select>

                <label for="contact">Contact Number (Phone/Email)</label>
                <input type="text" id="contact" name="contact" required>

                <label for="address">Address (optional)</label>
                <input type="text" id="address" name="address">

                <div class="form-section-title">Appointment Details</div>
                <label for="preferredDate">Preferred Date</label>
                <input type="date" id="preferredDate" name="preferredDate" required>

                <label for="preferredTime">Preferred Time</label>
                <input type="time" id="preferredTime" name="preferredTime" required>

                <label for="appointmentType">Type of Appointment</label>
                <select id="appointmentType" name="appointmentType" required>
                    <option value="">--Select--</option>
                    <option>First Visit</option>
                    <option>Follow-up</option>
                    <option>Online</option>
                    <option>In-person</option>
                </select>

                <label for="doctorName">Doctor’s Name or Specialty</label>
                <select id="doctorName" name="doctorName" required>
                    <option value="">--Choose Doctor/Specialty--</option>
                    <option>Dr. Smith (Cardiologist)</option>
                    <option>Dr. Jones (Dermatologist)</option>
                    <option>Dr. Lee (Pediatrician)</option>
                    <option>General Physician</option>
                    <option>Dentist</option>
                </select>

                <div class="form-section-title">Medical Information</div>
                <label for="chiefComplaint">Chief Complaint / Reason for Visit</label>
                <textarea id="chiefComplaint" name="chiefComplaint" rows="2" required></textarea>

                <label for="durationSymptoms">Duration of Symptoms</label>
                <input type="text" id="durationSymptoms" name="durationSymptoms" placeholder="e.g., 3 days, 2 weeks">

                <label for="currentMedications">Current Medications (name, dosage, frequency)</label>
                <textarea id="currentMedications" name="currentMedications" rows="2"></textarea>

                <label for="allergies">Known Allergies (drug/food/environmental)</label>
                <textarea id="allergies" name="allergies" rows="2"></textarea>

                <label for="pastMedicalHistory">Past Medical History (e.g., diabetes, hypertension, asthma, heart disease)</label>
                <textarea id="pastMedicalHistory" name="pastMedicalHistory" rows="2"></textarea>

                <label for="pastSurgeries">Past Surgeries / Major Illnesses</label>
                <textarea id="pastSurgeries" name="pastSurgeries" rows="2"></textarea>

                <label for="familyHistory">Family Medical History (hereditary conditions)</label>
                <textarea id="familyHistory" name="familyHistory" rows="2"></textarea>

                <label for="vaccinationStatus">Vaccination Status</label>
                <input type="text" id="vaccinationStatus" name="vaccinationStatus">

                <div class="form-section-title">Special Needs / Preferences</div>
                <label for="languagePreference">Language Preference</label>
                <select id="languagePreference" name="languagePreference">
                    <option value="">--Select--</option>
                    <option>English</option>
                    <option>Hindi</option>
                    <option>Marathi</option>
                    <option>Other</option>
                </select>

                <label for="accessibilityNeeds">Accessibility Needs</label>
                <input type="text" id="accessibilityNeeds" name="accessibilityNeeds" placeholder="e.g., wheelchair, sign language interpreter">

                <label for="chaperone">Chaperone Requirement</label>
                <select id="chaperone" name="chaperone">
                    <option value="">--Select--</option>
                    <option>Yes</option>
                    <option>No</option>
                </select>

                <div class="form-section-title">Insurance / Payment Information</div>
                <label for="insuranceProvider">Health Insurance Provider</label>
                <input type="text" id="insuranceProvider" name="insuranceProvider">

                <label for="policyNumber">Policy Number</label>
                <input type="text" id="policyNumber" name="policyNumber">

                <label for="paymentMethod">Payment Method</label>
                <select id="paymentMethod" name="paymentMethod">
                    <option value="">--Select--</option>
                    <option>Cash</option>
                    <option>Card</option>
                    <option>Online</option>
                    <option>Other</option>
                </select>

                <button type="submit">Book Appointment</button>
            </form>
        </div>
        <div class="section" id="contact">
            <h2>Contact & Support</h2>
            <p>Email: onlinedoctormeet.com</p>
            <p>Phone: +91 75176088982</p>
        </div>
    </div>
</body>
</html>
