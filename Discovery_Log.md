 AI Discovery & Collaboration Log

Course: INTE 351, Systems Analysis and Design
Case study: Sintang Grains Cooperative (SGC)
Phase:1, Domain Discovery & AI Collaboration

1. Conversation Summary

Step 1: Understanding the case study

Prompt (summary): Act as System Analyst and AI collaboration partner. Help me understand the business requirements and important components. No code, database schema, or user interface yet.

AI response (summary)

Stakeholder
Cooperative Manager 

Problems
Inventory is calculated the next day, so stock can be wrong and buyers falsely promised 

Needs
Real-time inventory, monthly reports 

Stakeholder
Records Clerk 

Problems
Handwritten ledger, unclear entries, slow history search

Needs
Fast, simple data entry and search 

Stakeholder
Regional Grain Trader (Buyer) 

Problems
Verbal confirmations, delivered quantity sometimes differs from the order 

Needs
Written confirmation, stock check 

Initial requirements: record deliveries, store delivery histories, update inventory automatically, display available stock, generate monthly reports, verify orders and issue confirmation receipts.

Step 2: Requirement extraction

Prompt:Based on the three stakeholder interview transcripts of Sintang Grains Cooperative, identify the core objects or entities that the proposed system needs to track.For each: name, attributes, behaviors, purpose, and stakeholder. Simple English, no code.

AI response (summary):Five entities: Farmer, Grain, Delivery, Buyer Order, Inventory Report (details in Section 2). The AI noted that attributes and relationships still needed checking.

Step 3: Challenging the design for counter speed

Prompt:see Section 3.

AI response (summary): The response explained entity relationships and stock checking. A 600 kg order against 500 kg of rice is rejected, and no stock is deducted. It did not directly say which fields to simplify. That answer came in the final model.

Step 4: Finalizing the domain model

Prompt (summary):Review and finalize the entities, attributes, methods, and relationships. Identify unnecessary attributes. Show how the model supports quick delivery recording, real-time inventory, monthly reports, and stock-verified orders. Keep it simple and follow the interviews. No code.

AI response (summary): Final model in Section 2, with the business flow: delivery recorded, stock increases, buyer orders, stock is checked, then either confirm, deduct and issue a receipt, or reject with an error.

2. Initial Proposal vs. Final Model

Ito ang table sa paragraph form. Puwede mo na itong kopyahin:

Attributes: Initial Proposal vs. Final Model**

Farmer - The Farmer entity kept the same attributes in both versions: Farmer ID, Farmer Name, and Contact Number. No change was needed.

Grain - The initial Grain entity had Grain ID, Grain Name, Available Quantity, and Unit of Measurement. In the final model, it has Grain ID, Grain Name, and Available Quantity (kg). The Unit of Measurement was removed because kilograms is the standard unit for the whole cooperative.

Delivery The initial Delivery entity had Delivery ID, Farmer ID, Grain Type, Quantity (kg), and Delivery Date. The final model has Delivery ID, Farmer ID, Grain ID, Quantity (kg), and Delivery Date and Time. Grain is now referenced by its ID instead of its type, and the time was added to the date.

Buyer Order - The initial Buyer Order entity had Order ID, Buyer Name, Grain Type, Quantity (kg), Order Date, and Order Status. The final model has the same attributes, except that Grain Type was replaced with Grain ID, so the order is linked to the Grain entity.

Inventory Report - The Inventory Report entity kept the same attributes in both versions: Report ID, Report Month, Total Deliveries, Total Orders, and Remaining Stock. No change was needed.

Methods

Methods: Initial Proposal vs. Final Model

Farmer - The initial Farmer entity had the methods Register Farmer, Update Farmer Information, and View Delivery History. The final model has Register Farmer, Update Farmer, and View Delivery History. Only the name of the update method was shortened.

Grain - The initial Grain entity had Check Stock, Update Stock, and View Grain Information. The final model has Check Stock, Add Stock, and Deduct Stock. The general Update Stock method was split into two clear actions, adding stock when a delivery arrives and deducting stock when an order is confirmed. View Grain Information was removed because it was not needed.

Delivery - The initial Delivery entity had Record Delivery, Calculate Delivery Quantity, and Retrieve Delivery Record. The final model has Record Delivery and Calculate Delivery Quantity. Retrieve Delivery Record was removed because viewing past deliveries is handled through the Farmer's View Delivery History method.

Buyer Order - The initial Buyer Order entity had Place Order, Check Availability, Confirm Order, and Generate Order Confirmation. The final model has Place Order, Check Availability, Confirm Order, and Generate Receipt. Generate Order Confirmation was renamed to Generate Receipt to match the printable receipt the buyer receives.

Inventory Report - The initial Inventory Report entity had Generate Monthly Report, Calculate Total Stock, and Display Inventory Summary. The final model has Generate Monthly Report, Calculate Total Stock, and Display Summary. Only the name of the display method was shortened.

Two of the explanations are my own  the reason for removing Retrieve Delivery Record and the reason for renaming Generate Order Confirmation to Generate Receipt. If those were not the reasons in your conversation with the AI, replace them with your own explanation or delete those sentences.

Final relationships

- One Farmer has many Deliveries.
- One Grain has many Deliveries.
- One Grain has many Buyer Orders.
- Grain holds the available quantity (inventory).
- Inventory Report summarizes deliveries, orders, and remaining stock.

3. Prompts Used to Challenge the AI

How does your proposed structure handle quick delivery logging for the Records Clerk at the counter without requiring unnecessary data fields? The clerk should only need to enter the Farmer ID, Grain Type, and Quantity in kilograms. Can you simplify the proposed entities and attributes to make the delivery process faster and easier to use? Explain what changes you would make and why.

Result - The clerk enters only Farmer ID, Grain Type, and Quantity. Delivery ID, date and time are automatic, and farmer details are not re-typed.

How will this entity relationship prevent the system from allowing a Buyer to order stock that isn't currently available?"

Result - The Buyer Order is only confirmed after the system computes available stock for the chosen Grain (all Deliveries of that Grain minus all confirmed Buyer Orders of that Grain). If the requested quantity is larger, the order is rejected and nothing is saved. Example: 600 kg requested against 500 kg available gives "Insufficient stock! Only 500 kg of Rice is available.

Available Quantity is stored in Grain, but you also said stock is calculated from deliveries minus confirmed orders. Which is the source of truth?

Result - The transaction records are the source of truth. Stock is calculated, never stored, so it cannot drift out of sync. In the prototype the Grain entity has no stored quantity.

4. Corrections Made to the AI's Assumptions

Corrections Made to the AI's Assumptions

1. Grain stores Available Quantity**
- Problem - Stock would have two numbers that can disagree.
- Refinement - Stock is calculated from Deliveries and confirmed Orders.

2. Unit of Measurement attribute
- Problem - Everything is in kilograms, so the attribute adds nothing.
- **Refinement:** Removed. Kilograms is the standard unit.

3. Inventory Report as a stored record
- Problem - It duplicates data that already exists.
- Refinement - The report is generated on demand from the transactions.

4. "Inventory" mentioned as a relationship target**
- Problem -  Inventory is not one of the five entities.
- Refinement - Treated as a calculation on Grain, not a separate entity.

5. Step 3 answer on relationships
- **Problem - It did not answer how to simplify the clerk's fields.
- Refinement - The question was asked again. The final model requires only Farmer ID, Grain, and kilograms.

5. Phase 2: Prompts and Vibe Checks

The final prototype is `SGC_Prototype_16` (one `index.html`, no server or database). Demo login: `admin` / `admin123`. Data is kept in the browser and starts with sample data: 1,000 farmers (F0001 to F1000), four grain types (Rice, Corn, Sorghum, Mung Bean), 60 deliveries, and 6 buyer orders.

Module 1: Counter-Speed Clerk Interface

Prompt challenge - Form focused on speed: minimal clicks, keyboard navigation, farmer quick lookup.

Vibe check: Record a delivery in under 30 seconds.

Result in prototype: Type a farmer number or name, Enter, grain, Enter, kg, Enter. Matching farmers show as suggestions that can be chosen with the arrow keys. The save message shows the seconds taken. Esc clears the form.

Module 2: Real-Time Inventory and Manager Dashboard

Prompt challenge: Total grain stock recalculates automatically whenever a delivery is logged.
Vibe check: Stock increases on delivery. Clean board summary.
Result in prototype: Stock per grain updates right after each delivery and is flagged LOW under 500 kg. The Monthly Inventory Report shows opening, delivered, ordered, and closing kg, with a Print Report button. The manager can also search by farmer or buyer name.

Module 3: Stock-Verified Buyer Confirmation

Prompt challenge: Order flow that checks stock, blocks overbooking, and gives a printable receipt.
Vibe check: Error when an order exceeds inventory.
Result in prototype: Orders above available stock are rejected with an error and nothing is saved. Confirmed orders produce a receipt that can be printed with the Print Receipt button, and the Order History has a View slip button.

Checks run on the final version (scripted browser test) - a wrong password is refused. Recording a 500 kg Rice delivery raised Rice from 3,990 kg to 4,490 kg. An order of 999,999 kg was rejected with "Insufficient stock! Only 4,490 kg of Rice is currently available." A 10 kg order was confirmed and produced receipt ORD-1007.

Added after review: - an Undo last delivery button on the Records Clerk screen, so a wrong entry can be fixed. It is blocked when the grain is already reserved by a confirmed order, so stock can never go below zero (tested).

Prototype notes - Stock is always calculated as total deliveries minus confirmed orders and is never stored as a separate number. The names of farmers and buyers are sample data. Data is saved in one browser only, so it is not shared between computers.
