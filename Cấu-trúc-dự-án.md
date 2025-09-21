du-an-1/
│
├── src/
│   └── clinic/
│       ├── controller/
│       │   ├── auth/                  <-- xử lý login, logout, filter
│       │   │   ├── LoginServlet.java
│       │   │   ├── LogoutServlet.java
│       │   │   └── AuthFilter.java
│       │   │
│       │   ├── admin/                 <-- chức năng dành cho Admin
│       │   │   ├── UserServlet.java
│       │   │   ├── DepartmentServlet.java
│       │   │   ├── DoctorServlet.java
│       │   │   └── ReportServlet.java
│       │   │
│       │   ├── doctor/                <-- chức năng dành cho Bác sĩ
│       │   │   ├── ScheduleServlet.java
│       │   │   ├── MedicalRecordServlet.java
│       │   │   └── PrescriptionServlet.java
│       │   │
│       │   └── patient/               <-- chức năng dành cho Bệnh nhân
│       │       ├── AppointmentServlet.java
│       │       └── ProfileServlet.java
│       │
│       ├── model/
│       │   ├── entity/                <-- POJO (User, Doctor, Patient, Appointment,...)
│       │   ├── dao/                   <-- DAO: UserDAO, DoctorDAO, AppointmentDAO, ...
│       │   └── service/               <-- Service xử lý logic
│       │
│       └── utils/                     <-- DBUtil, Validate, Constant
│
├── WebPage/
│   ├── WEB-INF/
│   │   └── web.xml
│   │
│   ├── views/
│   │   ├── admin/                     <-- JSP cho Admin
│   │   │   ├── users.jsp
│   │   │   ├── departments.jsp
│   │   │   ├── doctors.jsp
│   │   │   └── reports.jsp
│   │   │
│   │   ├── doctor/                    <-- JSP cho Bác sĩ
│   │   │   ├── doctor_dashboard.jsp
│   │   │   ├── medical_records.jsp
│   │   │   └── prescriptions.jsp
│   │   │
│   │   ├── patient/                   <-- JSP cho Bệnh nhân
│   │   │   ├── patient_dashboard.jsp
│   │   │   ├── appointment_form.jsp
│   │   │   └── appointments.jsp
│   │   │
│   │   ├── auth/                      <-- JSP chung: login, register
│   │   │   ├── login.jsp
│   │   │   └── register.jsp
│   │   │
│   │   └── shared/                    <-- layout chung (header, footer, menu)
│   │       ├── header.jsp
│   │       ├── footer.jsp
│   │       └── menu.jsp
│   │
│   ├── assets/
│   │   ├── css/
│   │   │   └── style.css
│   │   └── js/
│   │       └── script.js
│   │
│   └── index.jsp