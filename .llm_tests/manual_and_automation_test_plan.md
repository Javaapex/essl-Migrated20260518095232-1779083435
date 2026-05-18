**Test Plan for Migrated Java Project**

**Unit Test Inventory**

1. `AttendanceController`:
	* `buildSummary` method: assert correct string formatting
	* `sendAttendanceEmailHtml` method: assert correct email content and status code
2. `AttendanceCronPM`:
	* `sendDailyEmail` method: assert correct email content and status code
3. `AttendanceService`, `EmailService`, `WeeklyAttendanceReportService`, `AttendanceReportLogService`:
	* Test method calls and return values
4. `SoapClient` and `SoapParser`:
	* Test SOAP message parsing and sending

**Automated Test Plan**

1. Integration Tests:
	* Test API endpoints (e.g., `/api/attendance`)
	* Test SOAP client interactions
2. Regression Suite:
	* Test attendance calculation and reporting
	* Test email sending and logging
	* Test weekly attendance report generation

**Manual Test Cases**

1. User Flow 1: Attendance Reporting
	* Steps:
		1. Log in to the application
		2. Navigate to attendance reporting page
		3. Select date range and generate report
		4. Verify report content and formatting
	* Expected Result: Correct report content and formatting
2. User Flow 2: Daily Attendance Email
	* Steps:
		1. Log in to the application
		2. Navigate to attendance reporting page
		3. Select date range and generate report
		4. Verify daily attendance email content and formatting
	* Expected Result: Correct email content and formatting

**Version-Migration Focus**

1. Dependency version changes:
	* Test compatibility with updated dependencies (e.g., Spring Boot, Java)
2. Runtime version changes:
	* Test compatibility with updated runtime environments (e.g., Java 11, Java 17)
3. SOAP client changes:
	* Test SOAP client interactions with updated SOAP server
4. Email service changes:
	* Test email sending and logging with updated email service

**Test Environment**

1. Java version: 11 or 17
2. Spring Boot version: 2.5 or 3.0
3. SOAP server: updated version
4. Email service: updated version

**Test Data**

1. Sample attendance data
2. Sample email data
3. Sample SOAP message data

**Test Schedule**

1. Unit tests: daily
2. Integration tests: weekly
3. Regression suite: bi-weekly
4. Manual tests: quarterly

**Test Tools**

1. JUnit
2. Mockito
3. Spring Boot Test
4. SoapUI
5. Email client (e.g., Gmail)