# Event Booking System

A Java Swing-based event management and ticketing platform with MongoDB backend, featuring booking management, payment processing, refund handling, and rewards system.

## Features

### Event Management
- Create, update, and delete events with real-time seat availability
- Event categories, search, and filtering capabilities
- Automatic status tracking (Upcoming, Event Day, Completed)
- Analytics and revenue tracking

### User Management
- Secure authentication with password hashing
- OTP verification for phone numbers
- Profile management with statistics
- Role-based access (Admin and Attendee)

### Booking & Refund System
- Partial and full booking cancellations
- Dynamic refund policy based on cancellation date:
  - 3+ days before: 100% refund
  - 3 days before: 75% refund
  - 2 days before: 50% refund
  - 1 day before: 25% refund
  - Event day: No refund

### Rewards & Leaderboard
- Credit points system (1 point = $0.10 discount)
- Daily and monthly leaderboards
- Automated point distribution based on rankings

### Notifications
- Email notifications for bookings, cancellations, and reminders
- In-app notification center with read/unread tracking

### Admin Dashboard
- Sales reports and analytics
- Revenue charts by category
- Event management and reminder system
- Leaderboard viewing and report export

### Payment & Transactions
- Multiple payment methods: UPI, Credit/Debit Cards, PayPal, Net Banking
- Unique transaction IDs for all payments
- Credit points redemption for discounts
- Secure payment simulation with validation

## Technology Stack

- **Language**: Java 11+
- **Database**: MongoDB 5.2.1
- **GUI**: Java Swing
- **Libraries**: JavaMail API, JFreeChart
- **Architecture**: MVC Pattern

## Installation

### Prerequisites
- Java Development Kit (JDK) 11+
- MongoDB 5.0+ running on `localhost:27017`

### Setup Steps

1. **Clone Repository**
```bash
git clone https://github.com/Bhavithran-BK/EventBookingSystem.git
cd EventBookingSystem
```

2. **Start MongoDB**
```bash
# Windows
net start MongoDB

# macOS/Linux
sudo systemctl start mongod
```

3. **Add Libraries**
Place the following JAR files in the `lib` folder:
- mongodb-driver-sync-5.2.1.jar
- mongodb-driver-core-5.2.1.jar
- bson-5.2.1.jar
- javax.mail-1.6.2.jar
- activation-1.1.1.jar
- jfreechart-1.5.6.jar

4. **Compile and Run**
```bash
javac -cp "lib/*" -d out src/com/eventbooking/**/*.java
java -cp "out;lib/*" com.eventbooking.Main
```

### Default Credentials
- Username: `admin`
- Password: `admin`

## Project Structure

```
EventBookingSystem/
├── src/com/eventbooking/
│   ├── Main.java
│   ├── database/DatabaseManager.java
│   ├── models/             # Event, Booking, User entities
│   ├── ui/                 # Swing UI components
│   ├── services/           # Payment, Email, Refund, Credit Points
│   └── notifications/      # Notification management
├── lib/                    # External libraries
└── out/                    # Compiled classes
```

## Database Schema

### Collections
- **users**: username, password (hashed), email, phone, role, creditPoints
- **events**: id, name, type, date, venue, totalSeats, seatsAvailable, price, status
- **bookings**: id, username, eventId, seatsBooked, totalPrice, timestamp, transactionId
- **notifications**: message, timestamp, read status

## Configuration

To enable email notifications, update `EmailService.java` with SMTP credentials:
```java
props.put("mail.smtp.username", "your-email@gmail.com");
props.put("mail.smtp.password", "your-app-password");
```




