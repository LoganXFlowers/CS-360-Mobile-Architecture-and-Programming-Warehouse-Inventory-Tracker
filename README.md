# CS-360-Mobile-Architecture-and-Programming-Warehouse-Inventory-Tracker
 Project Artifact  • Application: Warehouse Inventory Tracker (LoganFlowers_Option1_InventoryApp_Project3.zip) • Platform &amp; Tech Stack: Android (Java, Android Studio, SQLite, XML ConstraintLayout, SmsManager)


Portfolio Reflection


1. Application Requirements, Goals, and User Needs

The Warehouse Inventory Tracker was designed to give small business owners, stockroom staff, and warehouse workers a fast, offline-first mobile tool to manage physical inventory counts without relying on constant internet access or manual paper logs. The core requirements included secure user login and account creation, persistent local data storage for inventory items, full CRUD (Create, Read, Update, Delete) functionality displayed in an interactive grid, and automated SMS notifications whenever an item's quantity drops to zero. By operating locally on the device and alerting staff immediately upon a stockout, the app addresses the real-world need for accurate inventory tracking and timely reordering.

2. Screens, Features, and User-Centered UI Design

To support an intuitive workflow, the application was structured around four focused screens: a Login and Account Creation screen, a main Inventory Grid screen, an Add New Item screen, and an SMS Notification Settings screen. The UI kept warehouse users in mind by using high-contrast typography, clear visual hierarchy, masked password inputs, and oversized increment (+), decrement (-), and delete (Del) buttons to support quick, one-handed taps while counting stock on the floor. Building and refining the XML layouts before writing backend logic ensured that navigation paths were predictable, touch targets were accessible, and status feedback was immediately visible.

3. Coding Approach, Techniques, and Future Application

I approached development using a modular, incremental strategy that separated UI presentation from backend data persistence. Specifically, I created a dedicated InventoryItem model class and a DatabaseHelper class extending SQLiteOpenHelper to encapsulate all user authentication and inventory CRUD queries, keeping the four AppCompatActivity classes concise and focused on user interaction. I also applied defensive programming practices—such as input validation, parameterized SQL queries, and explicit runtime permission checks—which are strategies I will carry forward into future mobile and full-stack software projects to keep code maintainable and secure.

4. Testing Process, Importance, and Findings

I tested the application throughout development using the Android Emulator across multiple scenarios, including creating new user accounts, logging in with valid and invalid credentials, adding items, incrementing and decrementing quantities down to zero, deleting records, and closing/reopening the app to verify SQLite persistence. I also tested runtime permissions under both granted and denied states by resetting app permissions in the emulator settings. This testing process was essential because it confirmed that data persisted accurately across sessions and revealed how Android caches previously granted permissions—verifying that denying SEND_SMS gracefully disables alerts without interrupting core inventory operations.

5. Innovation to Overcome Challenges

One key challenge during development was dynamically rendering an interactive inventory grid where every database record needed its own live +, -, and Del controls while keeping the UI synchronized with SQLite. To solve this cleanly without overcomplicating the layout, I implemented a programmatic row builder in InventoryActivity that clears and refreshes card-style rows directly from DatabaseHelper whenever data changes, while checking ContextCompat.checkSelfPermission inside the decrement listener so zero-stock SMS alerts trigger automatically at the exact moment a count hits zero.

6. Component Demonstrating Strongest Skills and Experience

I was particularly successful in designing and implementing the DatabaseHelper class alongside its live integration in InventoryActivity. Combining relational table creation for both user accounts and inventory records with real-time UI updates and conditional SmsManager alerts demonstrated my ability to connect user-centered interface design, persistent local storage, and Android's runtime permission lifecycle into a cohesive, production-ready mobile application.
