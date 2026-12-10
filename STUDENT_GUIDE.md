# Beginner study guide

## Abstract
This project checks public websites regularly and records whether they respond, their HTTP status codes and their response times. A dashboard displays the stored results and helps identify slow websites and outages.

## Understand the files in this order
1. frontend/index.html: the sidebar, header, content area.
2. frontend/styles.css: colours, cards, tables and responsive layout.
3. frontend/app.js: load() fetches data; act() sends actions; render() displays pages.
4. app.py: init() creates the database; probe() checks a website; record() saves results; metrics() calculates statistics; scheduler() repeats checks. Handler connects the browser to Python.

## Algorithm
Start server → create database → select active websites → send HTTP requests → measure elapsed time → classify result → save to SQLite → calculate statistics → display dashboard → repeat.

## Database relationships
- sites: website ID, name, URL, active flag and live monitoring flag.
- logs: each check belongs to one website (site foreign key).
- incidents: each outage belongs to one website; start, confirmation and recovery times.
- settings: monitoring interval, timeout, warning threshold and failure confirmation count.

## Example calculation
If 95 checks succeed and 5 fail, observed uptime = 95 / 100 × 100 = 95%. Restricted or unknown checks are excluded. If three successful checks take 100, 200 and 300 ms, average response time = 200 ms.

## Five-minute presentation
1. Explain the problem: manually checking many websites takes time.
2. Open Website status and explain the HTTP codes and response times.
3. Open Analytics and explain the hourly heatmap.
4. Open Downtime history and explain how two consecutive failures confirm an incident.
5. Explain actual requests and export a report. Live checks may take time.

## Viva questions and answers
1. What is uptime? The proportion of eligible checks that succeed.
2. What is downtime? A period when the monitor observes failures.
3. What is HTTP? A protocol used to exchange web requests and responses.
4. What is HTTPS? HTTP protected by TLS encryption.
5. What does 200 mean? A successful HTTP response.
6. What does 404 mean? The requested resource was not found.
7. What does 500 mean? An internal server error.
8. What does 403 mean? Access is forbidden; it does not prove the site is down.
9. What is 429? Too many requests.
10. What is latency? The time taken to receive a response; here measured to response headers.
11. What is SQLite? A relational database stored in a local file.
12. What is a primary key? A unique identifier for a row.
13. What is a foreign key? A reference to a row in another table.
14. Why use Python? It handles networking, scheduling and database operations.
15. Why use JavaScript? It updates the browser interface and calls the backend.
16. What is an API? An interface through which programs exchange data.
17. What is JSON? A text format for structured data.
18. Why use a scheduler? To repeat monitoring without manual work.
19. Why confirm two failures? To reduce false outage alerts from temporary errors.
20. What is a timeout? A limit on how long a network operation waits.
21. What is DNS? The system that resolves domain names to IP addresses.
22. What is a heatmap? A colour-coded display of values by day and hour.
23. What is live monitoring? Actual HTTP checks of public websites.
24. What is the limitation? Results reflect one monitoring location, not global availability.
25. How does cloud computing relate? An always-on cloud host could keep monitoring continuously.

## Conclusion and future scope
The project automates basic website availability and performance analysis. Future improvements include authenticated access, multi-location monitoring and email notifications. Genuine weekly history requires continuous monitoring for seven days.
