# 🎓 n8n Scholarship Eligibility Checker

A webhook-based automation system built using **n8n** that evaluates scholarship eligibility from user input through a custom HTML frontend and sends automated email notifications based on eligibility criteria.

---

## 🚀 Project Overview

This project demonstrates:

- Setting up and exploring n8n
- Building a webhook-based workflow
- Adding conditional branching logic
- Integrating Gmail automated notifications
- Testing workflow execution
- Exporting and documenting automation workflows

---

## 🧠 How It Works

1. User fills out the Scholarship Eligibility Form
2. Form data is sent to the n8n webhook via POST request
3. Webhook receives:
   - Full Name
   - Email Address
   - GPA
   - Family Income
   - Category
4. IF Node evaluates:
   - GPA ≥ 8
   - Income ≤ 500000
5. Based on conditions:
   - ✅ Eligible → Gmail sends approval
   - ❌ Not Eligible → Gmail sends rejection
## 🔄 Workflow Structure
HTML Frontend Form
        ↓
Webhook Node
        ↓
IF Node (Eligibility Logic)
   ↓ TRUE                ↓ FALSE
Eligible Gmail      Rejection Gmail

🖥️ Frontend Details
File:

index.html

Built With:
HTML
CSS
JavaScript
Features:
Clean compact design
Responsive layout
Direct webhook integration
Real-time form submission
⚙️ n8n Workflow Components
1. Webhook Node
Trigger Type: POST
Receives form submissions instantly
2. IF Node

Conditions:

GPA must be greater than or equal to 8
Family income must be less than or equal to 500000
3. Gmail Node
Sends personalized scholarship decision emails
📥 Sample Input
{
  "name": "Aadya",
  "email": "aadya@example.com",
  "gpa": 9,
  "income": 300000,
  "category": "General"
}
📤 Output
Eligible:

Congratulations! You are eligible for the scholarship.

Not Eligible:

Unfortunately, you do not meet the scholarship eligibility criteria.

📁 Project Structure
n8n-scholarship-eligibility-checker/
│
├── index.html
├── README.md
├── workflow.json
└── workflow.png
🧪 Testing Instructions
Open n8n
Activate workflow
Open index.html
Fill out the form
Submit details
Observe:
Webhook execution
IF condition processing
Gmail notification
📌 Requirements
n8n Cloud / Local
Gmail account integration
Web browser
GitHub repository
📸 Workflow Screenshot
![Workflow](workflow.png)
🎯 Learning Outcomes

This project helps understand:

Webhook implementation
Frontend-backend integration
Conditional branching automation
API communication
Gmail integration
Workflow testing
Documentation and deployment
💡 Future Enhancements
Google Sheets integration
Improved frontend UI
Advanced scholarship categories
Admin dashboard
Database support
👩‍💻 Author

Aadya Mishra

⭐ Conclusion

The n8n Scholarship Eligibility Checker successfully demonstrates a real-world automation system that combines webhook workflows, frontend integration, decision-making logic, and automated notifications into a practical project suitable for internships and portfolio development.
