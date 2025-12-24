# Sample Google Sheets Data Structure

This document provides sample data for setting up the Google Sheets required for the Healthcare Appointment AI Assistant workflow.

## Sheet 1: Doctor_Availability

### Structure:

Create a Google Sheet with the following columns:

| Column Name     | Data Type         | Description             | Example           |
| --------------- | ----------------- | ----------------------- | ----------------- |
| Doctor_Type     | Text              | Medical specialization  | General Physician |
| Doctor_Name     | Text              | Full name of doctor     | Dr. Rajesh Sharma |
| Date            | Date (YYYY-MM-DD) | Available date          | 2025-12-31        |
| Time_Slot       | Text              | Time range              | Morning (9-12)    |
| Available_Slots | Number            | Current available slots | 5                 |
| Max_Capacity    | Number            | Maximum daily capacity  | 10                |

### Sample Data (Copy to Google Sheets):

```
Doctor_Type,Doctor_Name,Date,Time_Slot,Available_Slots,Max_Capacity
General Physician,Dr. Rajesh Sharma,2025-12-26,Morning (9-12),8,10
General Physician,Dr. Rajesh Sharma,2025-12-26,Afternoon (2-5),10,10
General Physician,Dr. Rajesh Sharma,2025-12-26,Evening (5-8),6,8
General Physician,Dr. Priya Singh,2025-12-26,Morning (9-12),7,10
General Physician,Dr. Priya Singh,2025-12-26,Afternoon (2-5),9,10
Cardiologist,Dr. Amit Patel,2025-12-26,Morning (9-12),4,8
Cardiologist,Dr. Amit Patel,2025-12-26,Afternoon (2-5),5,8
Cardiologist,Dr. Meera Reddy,2025-12-27,Morning (9-12),6,8
Cardiologist,Dr. Meera Reddy,2025-12-27,Afternoon (2-5),8,8
Pediatrician,Dr. Anita Desai,2025-12-26,Morning (9-12),10,12
Pediatrician,Dr. Anita Desai,2025-12-26,Afternoon (2-5),12,12
Pediatrician,Dr. Anita Desai,2025-12-26,Evening (5-8),11,12
Orthopedic,Dr. Vikram Mehta,2025-12-27,Morning (9-12),5,8
Orthopedic,Dr. Vikram Mehta,2025-12-27,Afternoon (2-5),7,8
Dentist,Dr. Sarah Thomas,2025-12-26,Morning (9-12),6,10
Dentist,Dr. Sarah Thomas,2025-12-26,Afternoon (2-5),8,10
Dentist,Dr. Sarah Thomas,2025-12-26,Evening (5-8),9,10
Dermatologist,Dr. Kavita Nair,2025-12-27,Morning (9-12),4,6
Dermatologist,Dr. Kavita Nair,2025-12-27,Afternoon (2-5),6,6
ENT Specialist,Dr. Rohan Kumar,2025-12-26,Morning (9-12),5,8
ENT Specialist,Dr. Rohan Kumar,2025-12-26,Afternoon (2-5),7,8
Gynecologist,Dr. Deepa Iyer,2025-12-27,Morning (9-12),8,10
Gynecologist,Dr. Deepa Iyer,2025-12-27,Afternoon (2-5),9,10
Neurologist,Dr. Suresh Gupta,2025-12-27,Morning (9-12),3,6
Neurologist,Dr. Suresh Gupta,2025-12-27,Afternoon (2-5),5,6
General Physician,Dr. Rajesh Sharma,2025-12-27,Morning (9-12),10,10
General Physician,Dr. Rajesh Sharma,2025-12-27,Afternoon (2-5),10,10
General Physician,Dr. Priya Singh,2025-12-27,Morning (9-12),10,10
Cardiologist,Dr. Amit Patel,2025-12-27,Morning (9-12),8,8
Pediatrician,Dr. Anita Desai,2025-12-27,Morning (9-12),12,12
```

---

## Sheet 2: Appointments

### Structure:

Create a second sheet named "Appointments" with the following columns:

| Column Name      | Data Type | Description       | Example                           |
| ---------------- | --------- | ----------------- | --------------------------------- |
| Appointment_ID   | Text      | Unique identifier | APT-20251224093045                |
| Patient_Name     | Text      | Full name         | John Doe                          |
| Patient_Phone    | Text      | Phone number      | +1-555-0123                       |
| Doctor_Name      | Text      | Assigned doctor   | Dr. Rajesh Sharma                 |
| Doctor_Type      | Text      | Specialization    | General Physician                 |
| Appointment_Date | Date      | Appointment date  | 2025-12-26                        |
| Appointment_Time | Text      | Time slot         | Morning (9-12)                    |
| Symptom          | Text      | Patient complaint | high fever                        |
| Urgency          | Text      | Priority level    | normal / urgent                   |
| Status           | Text      | Booking status    | Confirmed / Cancelled / Completed |
| Booked_At        | DateTime  | Booking timestamp | 2025-12-24 09:30:45               |

### Sample Data (Leave empty initially - workflow will populate):

```
Appointment_ID,Patient_Name,Patient_Phone,Doctor_Name,Doctor_Type,Appointment_Date,Appointment_Time,Symptom,Urgency,Status,Booked_At
```

**Note:** This sheet starts empty. The n8n workflow will automatically add rows as appointments are booked.

---

## Setup Instructions:

### Step 1: Create Google Sheet

1. Go to [Google Sheets](https://sheets.google.com)
2. Create a new spreadsheet
3. Name it: "Healthcare_Appointments_DB"

### Step 2: Create Doctor_Availability Sheet

1. Rename "Sheet1" to "Doctor_Availability"
2. Add column headers in Row 1:
   - A1: Doctor_Type
   - B1: Doctor_Name
   - C1: Date
   - D1: Time_Slot
   - E1: Available_Slots
   - F1: Max_Capacity
3. Copy-paste the sample data starting from Row 2

### Step 3: Create Appointments Sheet

1. Click "+" to add a new sheet
2. Name it: "Appointments"
3. Add column headers in Row 1:
   - A1: Appointment_ID
   - B1: Patient_Name
   - C1: Patient_Phone
   - D1: Doctor_Name
   - E1: Doctor_Type
   - F1: Appointment_Date
   - G1: Appointment_Time
   - H1: Symptom
   - I1: Urgency
   - J1: Status
   - K1: Booked_At
4. Leave Row 2+ empty (workflow will populate)

### Step 4: Share with Service Account

1. Click "Share" button in top-right
2. Add your Google Cloud Service Account email
3. Give "Editor" permissions
4. Click "Send"

### Step 5: Copy Spreadsheet ID

1. Look at URL: `https://docs.google.com/spreadsheets/d/YOUR_SPREADSHEET_ID/edit`
2. Copy the `YOUR_SPREADSHEET_ID` part
3. Paste into n8n workflow nodes (005, 008, 009)

---

## Data Maintenance Tips:

### Daily Updates:

- Update `Available_Slots` every morning for new dates
- Add future dates 7 days in advance
- Archive past appointments monthly

### Data Validation:

- Available_Slots should never be negative
- Date format must be YYYY-MM-DD
- Time_Slot should be consistent format

### Scaling Considerations:

- **Small Hospital (<50 appointments/day):** Google Sheets works great
- **Medium Hospital (50-200/day):** Consider Google Sheets + backup
- **Large Hospital (>200/day):** Migrate to proper database (MySQL, PostgreSQL)

---

## Test Data for Workflow Testing:

### Sample Webhook Requests:

**Test 1: Valid Appointment Request**

```json
{
  "message": "I need to see Dr. Sharma tomorrow morning for a high fever",
  "patient_name": "John Doe",
  "phone": "+1-555-0123"
}
```

**Test 2: Relative Date**

```json
{
  "message": "Book me with a cardiologist next Tuesday afternoon for chest pain",
  "patient_name": "Jane Smith",
  "phone": "+1-555-0456"
}
```

**Test 3: Emergency Case**

```json
{
  "message": "Urgent! Need pediatrician today for my child's severe cough",
  "patient_name": "Mike Johnson",
  "phone": "+1-555-0789"
}
```

**Test 4: No Specific Doctor**

```json
{
  "message": "I have tooth pain and need to see a dentist this week",
  "patient_name": "Sarah Williams",
  "phone": "+1-555-1011"
}
```

**Test 5: Full Slot Scenario**
(First, manually set all Available_Slots to 0 for a specific doctor/date to test the "No Slots" response)

```json
{
  "message": "I need to see Dr. Amit Patel on December 26th morning",
  "patient_name": "Test Patient",
  "phone": "+1-555-TEST"
}
```

---

## Expected Behavior:

### When Slot is Available:

1. Workflow reads Doctor_Availability
2. Finds matching slot (Doctor Type + Date + Time)
3. Writes to Appointments sheet
4. Decrements Available_Slots by 1
5. Returns success message with appointment details

### When Slot is Full:

1. Workflow reads Doctor_Availability
2. No matching slots with Available_Slots > 0
3. Returns "No Available Slots" message
4. Suggests calling front desk

### Error Scenarios:

- Invalid date format → AI attempts to parse, fallback to today
- Unrecognized doctor type → AI maps to closest match
- System error → Returns error message

---

## Data Analytics Queries:

Once you have appointment data, you can run these analyses:

### Most Booked Doctors:

```
=QUERY(Appointments!A:K, "SELECT D, COUNT(A) GROUP BY D ORDER BY COUNT(A) DESC LABEL COUNT(A) 'Total Appointments'")
```

### Appointments by Date:

```
=QUERY(Appointments!A:K, "SELECT F, COUNT(A) GROUP BY F ORDER BY F LABEL COUNT(A) 'Daily Count'")
```

### Symptom Frequency:

```
=QUERY(Appointments!A:K, "SELECT H, COUNT(A) GROUP BY H ORDER BY COUNT(A) DESC LABEL COUNT(A) 'Frequency'")
```

### Utilization Rate:

```
=ARRAYFORMULA((Max_Capacity - Available_Slots) / Max_Capacity * 100)
```

---

This completes the data setup for your Healthcare Appointment AI Assistant workflow!
