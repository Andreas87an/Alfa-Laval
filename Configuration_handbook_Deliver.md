Deliver Configuration Handbook!
# 1. Enable sales order

## EDI messages in and out
EDI Message Flow
We have multiple inbound and outbound EDI messages that are exchanged based on integration requirements and information sharing between systems.
Each EDI message type has its own message template with predefined rules that determine how the system processes the message upon receipt or transmission.

Where to Find EDI Messages
Navigate to the Integration Hub module.
Here, you will see a comprehensive list of inbound and outbound EDI messages.
Each message type is linked to its own message template.



Setting Up Rules for EDI Messages
To configure or review the rules for these messages:
Go to:
Integration hub → Setup → Message templates
In this section, you will find:
A drop-down menu listing all available EDI message types.
Each template contains criteria and rules for handling the message.





### 1.1.1 IN – Sales order
Overview
We will receive EDI orders from:
Sales companies
Albot (manual orders converted to EDI orders)
To manage this efficiently, multiple SO-IN message templates must be configured.

Key Principles
Performance Optimization:
Set up templates in sequence, prioritizing the most frequent orders first.
Naming Convention:
Start with “Site -” followed by a descriptive name for the template.
Segmentation:
Divide templates based on:
Product group, or
Sales company ERP (e.g., if customer accounts 1-2-3 belong to One4AL, add this as a criterion for the “One4AL” template).
Priority Structure:
Use a structured pattern:
Main templates: 100, 200, 300
Sub-templates: 110, 210, etc.

Example Priority and Template Setup

General Recommendations
For stocked items, use ATP + Issue Margin:
Ensures material availability check without capacity constraints.
Requires correct values in Default Order Settings for each item.
Mass update is possible since values only affect items hitting the ATP+Issue Margin template.
Example Default Order Settings for ATP + Issue Margin:
Issue margin: X days
Receipt margin: Y days
For manufactured items, use Batch CTP:
Requires additional configurations for full functionality.
Refer to the Planning Optimization section for detailed setup.



### 1.1.2 IN - Transport (IFTRIN)
FCA/EXW Orders
Purpose:
These orders are separated into a dedicated message template because:
They do not receive freight or insurance from LCT.
Shipments are often manually booked by either the sales company or the site.
Key Rule:
Auto-confirmation of shipment is disabled for this template.




Remaining Shipments
Purpose:
A separate template is used for all other shipments.
Configuration Highlights:
All charge codes enabled.
Confirm shipment = Yes (auto-confirmation is active).



### 1.1.3 IN – Tansport (IFTSTA)
Purpose
This message is used to:
Receive the actual delivery date.
Capture the agreed destination.
Provide the final update in the transport booking program.

Configuration
There are minimal settings required for this message template.
A standard setup typically includes:
Basic message handling rules.
Criteria to ensure correct routing and processing.



Criteria Used
Logistic Service Provider:
If multiple providers exist, ensure the correct provider is selected.
Site:
The site criterion is consistently applied across most templates to ensure the correct site is specified when multiple sites exist within the company.




### 1.1.4 OUT – Sales order confirmation
Special Considerations for iScala
Requirement:
For iScala, one message template per customer account is needed.
Reason:
In the XML tag, we specify:
SenderID: Represents the sending site and company (e.g., site 305 in company 1006).
ReceiverID: Represents the customer account in iScala (e.g., 45702).
Sender and receiver ID is handled by integration team.
Implication:
If multiple customers in iScala require EDI order confirmations, a separate template must be created for each account.

Example Criteria for iScala Template:
Customer account in D365 that should send order confirmation to this destination:
Sales order → Customer account = [specific account number]


Setup for One4AL
Typical Structure:
Usually one SenderID for MC (Manufacturing Company) and one for DC (Distribution Center), if both exist for the site.
Example:
For Ronneby, there is:
One message template for BFBMC.
Another for BFBDC.
Criteria Example for One4AL Template:
Sales order → Site = [specific site]
Sales order → Order source = EDI



Optimization Recommendation
Consolidation:
If possible, combine templates (e.g., BFBMC and BFBDC) to reduce complexity and make maintenance easier.


### 1.1.5 OUT – Sales order despatch advice

Purpose
This message is used in specific scenarios, depending on the requirements and capabilities of the receiving system. It provides detailed shipment information for advanced integration needs.

Information Included in the Message
Packing Slip Head
Data from Packing slip header and Sales order header.
Packing Slip Lines
Data from Packing slip lines and Sales order lines.
(One package head can have several package lines.)
Packing Slip Line Tracking Dimensions
Serial/batch number details linked to the packing slip line.
(Initially, only serial numbers are considered. One package line can have multiple tracking dimension lines.)
Package Head
Information from the package header for packages connected to the packing slip.
(One packing slip can relate to multiple packages.)
Package Lines
Details from package lines of included packages.
(One package head can have several package lines.)
For more details, refer to the FDD:
FDD2368 One4AL Desadv message - 365FO

XML Tag Configuration
The ReceiverID must be specified in the XML tag, as shown in the example below:


Criteria Example
Invoice Account:
Criteria based on the invoice account from the packing slip table.
Exclude Specific Site:
Exclude any site that should not use this setup.
Include specific sites:
You can also specify which sites should be included instead of excluding depending on the case.
Sales Origin:
Must be “EDI” to ensure the message is only sent for orders with an EDI connection.




### 1.1.6 OUT – Sales invoice

Purpose
This setup is required when we want to send sales invoices through EDI.
Important:
This can only be implemented if the receiving system is enabled to accept invoice messages.

Criteria Setup
Define specific conditions to determine which sales orders should trigger an invoice message.
Example:
For Ronneby orders connected to One4AL and using Supplier ID = “RonnebyMC”, the criteria might include:
Sales origin: EDI
Supplier ID: RonnebyMC
Site: Ronneby



General Parameters in Message Template
To ensure correct routing and integration:
Message System Parameters:
System: GIH
Direction: Outbound
Send Allowed: Yes
XML Tag Requirements:
SenderID: Must be specified.
ReceiverID: Must be specified.




Note:
Without correct SenderID and ReceiverID values, the integration mapping will fail.



### 1.1.7 OUT – Transport (IFTMIN)
Purpose
This message determines what information is sent to the Logistic Tower.
Standard for Alfa Laval:
Send information to “AEG”, which is the system used by LCT.

Example: Ronneby Setup
There are four message templates configured for Ronneby:

1. 305 - No Pack (Send Not Allowed)
Purpose:
For specific customer accounts (e.g., internal accounts) where we do not want to book through LCT.
Configuration:
Send Allowed: NO
No message is sent when orders hit this template.

2. 305 - WH30570/80/85 (Send Not Allowed)
Purpose:
For shipments with items stored in specific warehouses (30570, 30580, 30585) that should not be booked through LCT.
Configuration:
Send Allowed: NO

3. 305 - WH30501 (Invoice Type = PRO)
Purpose:
If the sales order has Invoice Type = PRO, then:
AEB should print Packing List and Customs Invoice.
Configuration:
XML Tag: ReceiverID = AEB
(Ensures integration maps the message to the correct destination.)

4. 305 - WH30501 AEB (All)
Purpose:
For all remaining orders where Logistic Service Provider = AEB:
Send Packing List to AEB.
Configuration:
XML Tag: ReceiverID = AEB


### 1.1.8 OUT – Shipment dispatch advice
Purpose
This message is triggered when the “Packing slip” event occurs.
It sends shipment-related information to the sales companies.

Example of Data Sent in XML
Shipment number
Sales order
Date and time
Delivery address
Forwarder
And much more…
(For a complete list, refer to the FDD: FDD2368 One4AL Desadv message - 365FO.docx)

Criteria Setup
Criteria ensure that only the correct orders are processed by this message template.
Example (Ronneby):
Sales origin: EDI
Site: Ronneby
Invoice account: Specific customer accounts



General Parameters and Rules
Message System Parameters:
Direction: Outbound
Send Allowed: Yes
XML Tag Requirements:
SenderID: Must be specified.
ReceiverID: Must be specified.
Rules:
Ensure correct mapping for integration.
Validate that the message is only sent for EDI-connected orders.






## 1.2 Batch jobs for EDI
General Setup
All EDI message processing in D365FO uses the Integration Hub Auto Processor batch job. This job handles both inbound and outbound messages by running tasks for each message type. The batch job is configured under:
Path:
System administration > Inquiries > Batch jobs > Batch jobs

### 1.2.1 Inbound Messages
IN – Sales Order
Configure a batch task for message type IN-Sales order in the Integration Hub Auto Processor.
This ensures that incoming EDI sales orders are automatically picked up and processed.
IN – Transport (IFTRIN)
Add a batch task for message type IN-Transport (IFTRIN) to process inbound transport instructions.
IN – Transport (IFSTA)
Add a batch task for message type IN-Transport (IFSTA) to process inbound transport status updates.

### 1.2.2 Outbound Messages
OUT – Sales Order Confirmation
Add a batch task for message type OUT-Sales order confirmation.
Trigger: Posting of the sales order confirmation.
OUT – Sales Order Despatch Advice (ASN)
Add a batch task for message type OUT-Sales order despatch advice.
Trigger: Confirm shipment or packing slip (depending on customer setup).
OUT – Sales Invoice
Add a batch task for message type OUT-Sales invoice.
Trigger: Posting of the invoice.
OUT – Transport (IFTMIN)
Add a batch task for message type OUT-Transport (IFTMIN) to send transport instructions.
OUT – Shipment Dispatch Advice
Add a batch task for message type OUT-Shipment dispatch advice (if separate from Despatch Advice).

### 1.2.3 Key Notes
These batch jobs are general for all inbound/outbound messages and not specific to one customer.
Each message type must be included as a task in the Integration Hub Auto Processor batch job.
Ensure message templates and outbound ports are configured for each message type.
The batch job should be scheduled to run at regular intervals (e.g., every few minutes) for near real-time processing.


# 2. Configuration

## 2.1 Extended Transport calendar
Purpose
The Extended Transport Calendar feature allows you to manage transport lead times, pickup schedules, and deadlines for different shipping methods and destinations. This ensures accurate delivery date calculations and better planning.

Step 1: Activate Required Parameters
Before using the Extended Transport Calendar, activate the following parameters:
Accounts Receivable Parameters
Navigate to:
Accounts receivable → Setup → Accounts receivable parameters
Under the Shipments tab:
Set Use extended transport calendar = Yes




Master Planning Parameters
Navigate to:
Master planning → Setup → Master planning parameters
Under the General tab:
Set Use planning lead time = Yes



Step 2: Configure Extended Transport Calendar
Navigate to:
Sales and marketing → Setup → Distribution → Extended transport calendar
Click NEW to add a new transport method combination.

Site
The site for which this transport combination applies.

Country/Region
The destination country code for this transport method.

State / Zip Code
Optional for very specific routing (not recommended in global template).

Mode of Delivery
Type of Transportation (e.g., Boat, Air Freight).

Planning Lead Time
Number of days before departure the order must be booked to meet the deadline.

Transport Calendar
Defines which days are open or closed for pickup.

Forwarder/Carrier
The forwarder chosen for this transport method.

Packing Deadline Time
The latest order must be booked to meet the deadline. Example:
If Planning Lead Time = 1 day and Packing Deadline = 13:00, to ship on Friday, the order must be booked by Thursday 13:00.

Order Entry Deadline Time
When entering a sales order line, the system checks if the current time is before or after this deadline.
If after, the order receiving date shifts to the next business day, and all ship/delivery date logic is recalculated from that day.


### 2.1.1 Site
Purpose
To correctly assign a site for a designated transport method in the Extended Transport Calendar, the site must first be created in the system.

Step 1: Create Site
Navigate to:
Warehouse management → Setup → Warehouse → Site
Here, you can create and manage sites for your company.
Example:
In company 1006, multiple sites are available as shown in the picture below:


Step 2: Select Site in Transport Calendar
Once the site is created and active:
Go to Sales and marketing → Setup → Distribution → Extended transport calendar.
When configuring a transport method, select the appropriate site from the drop-down menu.

### 2.1.2 Country/region
Navigation Path
Go to:
Organization administration → Global address book → Addresses → Address setup

Country/Region Section
In the Country/Region section, you will find the complete list of countries and regions available for selection.
These entries are used across the system for:
Customer and vendor addresses
Transport calendar configurations
Shipping and delivery setups




### 2.1.3 State and Zip/postal code
Navigation Path
Go to:
Organization administration → Global address book → Addresses → Address setup

Available Sections
Under the sections:
State/Province
ZIP/Postal Codes
You can view and select the available options for address details.

Recommendation
Not suggested for standard template usage:
Avoid using these fields in the global template to maintain simplicity and consistency across regions



### 2.1.4 Mode of delivery

Reference
A global standard list of transportation methods is maintained and can be found under Global Standards documentation.

Navigation in D365FO
To view or manage transportation methods in the system:
Go to:
Sales and marketing → Setup → Distribution → Modes of delivery
Here, you will find the list of all modes of delivery currently configured in D365FO.



### 2.1.5 Planning lead time
Definition
Planning Lead Time specifies how many days before departure an order must be booked to meet the transport deadline.

Purpose
Ensures that the order is scheduled and processed in time for the planned shipment.
Works in combination with Packing Deadline and Order Entry Deadline to determine the earliest possible ship date.

Example:
If Planning Lead Time = 2 days, and the departure is on Friday,
the order must be booked no later than Wednesday before the packing deadline time.



### 2.1.6 Transport calendar
Step 1: Working Time Templates
Navigate to:
Organization administration → Setup → Calendars → Working time templates
Here, you will find multiple templates for creating different types of calendars.
Example:
Template “305TC01” is used for a transport calendar that is open on Monday, Tuesday, Thursday, and Friday.
Additional Option:
To prevent material pickup during a specific time range, set “Closed for pickup” = Yes for that period.

Step 2: Create or Copy a Calendar
Navigate to:
Organization administration → Setup → Calendars → Calendars
You can:
Create a new calendar, or
Copy an existing calendar.
Example:
A new calendar named “305TC01” is created, and its Name field specifies the open days.

Step 3: Define Working Times
Click Working times → then Compose working times.
Configure:
Date range: How far ahead to generate the calendar (e.g., 2025-11-24 to 2026-11-24).
Template: Select the base template (e.g., 305TCT01).
Batch option: Optionally run the process in batch mode.
Once complete, the calendar will display open and closed days based on the selected template.





Step 4: Link Calendar to Extended Transport Calendar
Navigate to:
Sales and marketing → Setup → Distribution → Extended transport calendar
Select the newly created calendar for the relevant transport method/country.



### 2.1.7 Forwarder/Carrier
Navigation Path
Go to:
Sales and marketing → Setup → Distribution → Carrier

Purpose
In this section, you can add and manage forwarders that should be available for selection in your Extended Transport Calendar.
Forwarders are linked to specific transport methods and country combinations, ensuring accurate logistics planning.




### 2.1.8 Packing deadline time
Purpose
The Packing Deadline specifies the latest time an order must be booked to meet the next available transport booking.

Key Correlation
Planning Lead Time (as mentioned in section 2.1.5) works together with the packing deadline:
If Planning Lead Time = 1 day,
then the order must be booked before the packing deadline on the previous day.

Example:
Planning Lead Time: 1 day
Packing Deadline: 13:00
To ship on Friday, the order must be booked by Thursday at 13:00.


### 2.1.9 Order entry deadline time
Purpose
The Order Entry Deadline Time defines the latest time during the day when a sales order can be entered and still qualify for same-day processing and shipping.

Behavior
If an order is entered before the deadline, it is processed for the current business day.
If an order is entered after the deadline, the system:
Assumes the order is received on the next business day.
Recalculates all subsequent dates (ship date, delivery date) based on that next day.

## 2.2 Print management
Print Management in D365FO is a standard functionality that controls how and where business documents are printed or sent (e.g., by email). It is primarily used for Accounts Receivable (AR) and Accounts Payable (AP) documents such as sales order confirmations, invoices, and purchase orders. The feature allows organizations to automate document distribution and reduce manual intervention.

Key Features
Hierarchical Setup:
Document Level: Default settings for all documents of a type.
Customer/Vendor Level: Overrides for specific customers or vendors.
Order Level: Overrides for individual orders.
Destinations Supported:
Printer
Email
Screen (preview)
File (e.g., PDF)
Print Archive (for StreamServe integration)

When to Use Print Management
A document is frequently sent by email to a predefined customer/vendor email address.
Different printers are required based on conditions such as site or sales unit.
A document needs to be printed and emailed simultaneously.
Multiple copies of a document (e.g., original and copy) need to be sent to different destinations.

When NOT to Use Print Management
The user wants to select a specific printer at the time of printing.
Printing to screen for preview purposes.
Sending to a manually entered email address (e.g., your own email).
Printing proforma documents for internal use only.

How It Works
Configuration:
Navigate to Print Management under the relevant module (e.g., Accounts Receivable → Setup → Form setup).
Define default settings at the company level.
Add overrides at customer/vendor or order level as needed.
Posting:
When posting a document, enable “Use print management destination” to apply the configured rules.
Conditions:
You can set conditions (e.g., by site, warehouse, sales origin) to route documents to different destinations.
Email Setup:
Email addresses can be defined in contact information and linked via business purposes or entered directly in the print destination setting


## 2.3 Invoice types
In D365FO, invoice types define the kind of invoice document that must accompany goods during shipping or be issued for compliance and business purposes. These types are critical for export, customs clearance, and customer-specific requirements.

Common Invoice Types
INV – Commercial Invoice
Standard invoice used for most shipments.
Includes details like item description, quantity, price, and terms.
PRO – Proforma Invoice
A preliminary invoice provided before goods are shipped.
Often used for customs or prepayment purposes.
CUS – Customer’s Own Invoice
Used when the customer requires their own invoice format to accompany the shipment.
ALE – One4AL Invoice
Specific to One4AL integration scenarios.
NON – No Invoice Required
Typically used for deliveries within the EU or domestic shipments where no invoice needs to accompany the goods12.

Purpose and Usage
Why it matters: The invoice type determines what documentation is sent with the shipment and ensures compliance with trade and customs regulations.
Where to set it:
On the Sales Order Header under the Delivery tab → Invoice type for shipping.
Can also be configured in customer defaults or updated manually before shipment.
Validation Logic:
Domestic or EU trade often defaults to NON.
Export shipments typically require INV or PRO.
Special cases like One4AL or customer-specific needs use ALE or CUS.

Key Considerations
The selected invoice type impacts:
Transport instructions (e.g., EDI messages like IFTMIN).
Customs documentation (e.g., customs invoice requirement).
If the invoice type is missing, the system may block shipment creation until corrected


## 2.4 Automatic Order holds
Automatic order holds in D365FO allow the system to automatically place a hold on a sales order when predefined conditions are met. This feature is useful for ensuring compliance with business rules, such as requiring additional checks before transport booking or invoicing.

Purpose
To pause further processing of a sales order at specific stages until manual review or external actions are completed.
Common scenarios:
Missing delivery address or incomplete documentation.
Special payment conditions (e.g., Letter of Credit, advance payment).
Delivery terms like EXW or FCA, where additional steps are needed before invoicing1.

How It Works
Configuration Path:
Sales and Marketing → Setup → Distribution → Automatic order holds
The system evaluates if a hold should be applied at predefined process events, such as:
Shipment status = Loaded (after last container is closed).
Packing slip created (before invoicing).
Once a valid condition is met, the system places a single automatic hold on the order. Additional holds can still be added manually1.

Key Features
Trigger Events:
Shipment ready for transport (status = Loaded).
Packing slip journal posted.
Conditions:
You can define rules based on:
Payment terms (e.g., Letter of Credit, advance payment).
Delivery terms (e.g., EXW, FCA).
Mode of delivery or other order attributes.
Hold Codes:
Each automatic hold is linked to a specific hold code and optional descriptive notes.
Sequence Control:
Rules are evaluated in sequence; the first matching rule applies.

Configuration Steps
Navigate to Automatic order holds setup.
Select Event (e.g., Packing slip, Shipment status).
Set Sequence (lower numbers are evaluated first).
Define Hold Code and optional notes.
Add Conditions using the query editor (e.g., filter by payment term or delivery term).
Save and activate the rule1.

Important Notes
Automatic holds do not affect production orders linked to the sales order.
Holds must be manually cleared before the order can proceed.
Only one automatic hold can be applied per order by the system; additional holds require manual action


## 2.5 Customer accounts (notes)
In Dynamics 365 Finance & Operations (D365FO), customer accounts allow you to maintain detailed information about each customer, and one of the features available is the ability to add notes. Here’s how it works:
Purpose of Notes on Customer Accounts
Documentation: Notes provide a way to store additional information that does not fit into standard fields, such as special instructions, customer preferences, or internal comments.
Communication: They help internal teams share context about the customer without altering master data.
Audit and Reference: Notes can serve as a historical record of interactions or decisions.
Where to Add Notes
Navigate to Accounts receivable > Customers > All customers.
Select the customer account you want to update.
In the Action Pane, under the Customer section, you will find the Attachments  option.
Types of Notes
Text Notes: Simple text entries for internal use.
Attachments: You can also attach files, images, or documents using the Document handling feature.
Sticky Notes: Quick reminders that can pop up when the customer record is opened.
Key Features
Notes can be private (internal) or shared depending on security roles.
They can be linked to specific records (e.g., customer, sales order) for context.
Notes are stored in the Document Management framework, which supports versioning and categorization.


## 2.6 Trade agreements
In Dynamics 365 Finance & Operations (D365FO), Trade Agreements are used to define pricing and discount rules for customers, vendors, or products. They allow you to manage flexible pricing structures beyond the standard item price.

What Are Trade Agreements?
Definition: Trade agreements are records that specify prices or discounts for items, customers, or vendors under certain conditions.
Purpose:
Maintain multiple price lists for different customers or vendors.
Apply discounts based on quantity, date ranges, or specific agreements.
Automate pricing during sales and purchase transactions.

Types of Trade Agreements
Price (Sales or Purchase): Defines the base price for an item.
Line Discount: Applies a discount on individual lines based on quantity or other criteria.
Multiline Discount: Applies a discount across multiple lines in an order.
Total Discount: Applies a discount on the total order amount.

Key Components
Relation: Defines whether the agreement applies to a specific customer/vendor, a group, or all.
Item Relation: Specifies if the agreement applies to a specific item, item group, or all items.
Currency: The currency in which the price or discount is defined.
Date Range: Validity period for the agreement.
Quantity Breaks: Different prices or discounts based on quantity thresholds.

How to Configure Trade Agreements in D365FO
Enable Price/Discount Agreement Journal
Navigate to Accounts receivable > Setup > Price/discount > Activate price/discount agreement.
Ensure the relevant options (e.g., sales price, line discount) are activated.
Create a Trade Agreement Journal
Go to Sales and marketing > Price and discounts > Trade agreement journals.
Click New, select a Journal name (configured under Inventory management > Setup > Journals > Price/discount agreement journals).
Add Lines to the Journal
In the journal, click Lines.
Select the Relation (e.g., Table for specific customer, Group for customer group, All for all customers).
Enter:
Account code (Customer/Vendor)
Item code (Item/Group/All)
Price or discount
Currency
From/To dates
Quantity thresholds (if applicable)
Validate and Post
Validate the journal for errors.
Post the journal to activate the trade agreements.
Test the Setup
Create a sales or purchase order for the relevant customer/vendor and item.
The system should automatically apply the price or discount from the trade agreement.


## 2.7 Order promising
Order Promising in D365FO
Order Promising ensures accurate delivery commitments by calculating the earliest possible delivery date for a sales order line based on inventory, supply, and capacity.

Delivery Date Control Options
When setting up Delivery Date Control (under Sales and marketing > Setup > Sales orders > Delivery date control), you can choose:
None
No calculation; user enters the date manually.
Sales Lead Time
Uses the sales lead time defined on the item.
Ignores inventory and supply availability.
ATP (Available-to-Promise)
Calculates based on on-hand inventory and confirmed supply (purchase/production orders).
Does not consider production capacity.
ATP + Issue Margin
Same as ATP but adds a buffer (issue margin) for handling or delays.
CTP (Capable-to-Promise)
Calculates based on material availability and production capacity.
Requires Master Planning to be configured and run.

EDI Module and Order Promising
EDI (Electronic Data Interchange) automates the exchange of documents like sales orders and confirmations.
When integrated with Order Promising:
Incoming EDI sales orders can trigger ATP/CTP calculations automatically.
Confirmed delivery dates can be sent back to the customer via EDI.
This ensures:
Real-time order confirmation without manual intervention.
Alignment between internal planning and customer commitments.

Capacity Available Date in EDI
Definition: The Capacity Available Date is the earliest date when production capacity is available to fulfill an order, considering resource constraints.
Role in EDI:
When using CTP, the system calculates the Capacity Available Date during order promising.
This date is included in the EDI order response to inform the customer when the product can realistically be produced and shipped.
Why It Matters:
Prevents over-promising when capacity is limited.
Provides transparency to customers about production constraints.
Example:
If material is available today but the production line is fully booked for 3 days, the Capacity Available Date will reflect the first available slot after those 3 days.


Best Practices
Use ATP for distribution scenarios with predictable inventory.
Use CTP for make-to-order or capacity-constrained environments.
Regularly run Master Planning for accurate CTP and capacity dates.

## 2.8 Voided Sales orders
There are situations where sales orders get deleted by mistake, to make sure these mistakes can be handled to avoid business impact, the feature “voided sales orders” can be activated to track sales orders and sales lines that has been deleted.
### 2.8.1Activating voided sales orders
Go to "Accounts receivable parameters" -> "General"
Then under topic "Sales setup" you can activate "Mark order as voided" to enable this function.
Once this is enabled, sales order and order lines that are deleted will be archived in voided sales orders history (only D365 standard fields are saved, no modded fields "SCA" fields)

### 2.8.2 Follow up on deleted orders
Go to “Sales and marketing -> Inquiries and reports -> History -> Voided sales orders”
Here you can find sales orders and sales order lines that has been deleted:
As shown on the picture below you can see what has been deleted and the details of the line/lines that has been deleted.

### 2.8.3 Recreate deleted sales orders/lines
If the scenario happen where you have deleted either a line or a whole sales order you can atleast get a baseline of information from the deleted order/line from this view so you can recreate the order or line manually.



# 3. Export control and Trade sanction (ECTS)
## 3.1 Purpose of the ECTS Solution
The ECTS solution ensures compliance with global regulations by:
Blocking or holding sales orders that involve export-controlled items or trade-sanctioned countries.
Managing license requirements and customer screening.
Providing texts for documents and integration messages.
Supporting manual processes or full integration with a Trade Compliance Management (TCM) system.

How the Functionality Works
When a sales order is created (manually or via EDI), the system checks:
Export Control: Are any items classified as dual-use or restricted?
Trade Sanctions: Are any involved countries (delivery, consignee, end user) sanctioned?
Based on configuration:
The order may be put on hold automatically.
A TCM service call may be triggered for screening and license validation.
The order is released only when:
Required licenses are available.
Screening is completed and approved.
Texts for export control and trade sanctions are automatically added to:
Sales order confirmation
Packing slip
Invoice
Customs invoice
Transport booking messages

## 3.2. Master Data Setup
Export Control Categories
Path: Product information management > Setup > Product compliance > Export control categories
Define jurisdictions (e.g., EU, US, CN).
Export Control Codes
Path: Product information management > Setup > Product compliance > Export control codes
Define codes per category.
Export Control Product Classification (ECPC)
Path: Product information management > Setup > Product compliance > Export control product classification
Assign export control codes to items or variants.
Trade Sanction Countries per Site
Path: Product information management > Setup > Product compliance > Trade sanctions countries per site
Define countries with Hold or Warning flags.

## 3.3. Status and Text Configuration
Export Control Statuses
Path: Product information management > Setup > Product compliance > Export control statuses
Define statuses (e.g., Pending, Cleared, License Required) and whether they trigger an order hold.
Trade Sanction Statuses
Path: Product information management > Setup > Product compliance > Trade sanctions statuses
Define statuses and hold logic.
Export Control Texts
Path: Product information management > Setup > Product compliance > Export control texts
Define texts for documents and export declarations.
Trade Sanction Texts
Path: Product information management > Setup > Product compliance > Trade sanctions texts
Define texts for documents when trade sanctions apply.

## 3.4. Parameter Setup per Site
Export Control Parameters per Site
Path: Product information management > Setup > Product compliance > Export control parameters per site
Set:
Export control method:
0 – Not active
1 – Manual
2 – TCM (integration)
Order hold codes for export control and TCM update.
TCM profile ID and client code.
Exclude domestic orders (optional).
Trade Sanctions Parameters per Site
Path: Product information management > Setup > Product compliance > Trade sanctions parameters per site
Set:
Trade sanctions method:
0 – Not active
1 – D365 logic
2 – TCM integration
Hold and warning statuses.
Order hold codes.
Screening expiration settings.

## 3.5. Integration with TCM (Optional but Recommended)
Configure Web Service for TCM in Integration Hub.
Map request and response fields (including license number, document code, jurisdiction).
Enable TCM Update button on sales orders for manual calls.
Configure EDI logic to:
Block or hold EDI orders with export-controlled items or sanctioned countries.
Optionally allow processing and set hold (parameter: EDI Exclude Validation).

## 3.6. Security and Workflow
Assign security roles:
Alfa maintain ECTS: Full access to configuration.
Alfa deliver order handler: Basic access to sales order ECTS functions.
Configure order hold codes with role-based clearance.
Optional: Add workflow approval for clearing holds.

## 3.7. Document and Integration Texts
Ensure export control and trade sanction texts print on:
Sales order confirmation
Packing slip
Invoice
Customs invoice
AL Packing list
Ensure texts are included in:
Transport booking messages
Shipment dispatch advice

## 3.8. Key Functional Highlights
Automatic Holds: Based on status and configuration.
Manual Override: Possible if allowed by security roles.
EDI Integration: Stops or holds orders with compliance issues.
TCM Integration: Automates screening and license validation.
Audit Trail: All changes logged; statuses updated based on TCM response.
Periodic Jobs: For screening expiration and revalidation.

# 4.Planning optimization (Batch CTP)
## 4.1 What is Planning Optimization and Batch CTP?
Planning Optimization is Microsoft’s cloud-based master planning engine that runs outside the D365 database for improved performance and scalability.
Batch CTP (Capable-to-Promise) calculates delivery dates for sales orders based on material availability and capacity constraints. Unlike legacy CTP (instant calculation), Batch CTP runs during the Dynamic Master Plan batch job.

## 4.2 How Batch CTP Works
### 4.2.1 Sales Order Creation
When Delivery date control = CTP for Planning Optimization, the system does not calculate the confirmed date immediately.
The line is marked as Not ready for CTP.
### 4.2.2 Dynamic Plan Execution
The Dynamic Master Plan batch job runs (e.g., every 30 minutes).
Planning Optimization:
Explodes the BOM for the sales order line.
Checks on-hand inventory, planned supply, and lead times.
Considers capacity if finite capacity is modeled.
Calculates the earliest possible Confirmed ship date and Confirmed delivery date.
### 4.2.3 Status Update
After the batch run, the sales order line status changes to Ready.
Confirmed dates are updated automatically or via Calculate confirmed delivery dates.

## 4.3 Prerequisites
Before enabling Batch CTP with Planning Optimization, ensure:
Activation of BOM Operation Number and BOM Data Update
BOM explosion and routing data must be accurate for CTP to calculate capacity-based dates.
Ensure:
BOM versions are active and approved.
Routing versions are active and approved.
Operation numbers are correctly maintained in BOM and routing.
Any recent changes to BOM or routing are updated and synchronized in D365.
Planning Optimization Add-in Installed
Installed and enabled in LCS.
Dynamic Master Plan Configured
A dynamic plan must be set up and linked to Planning Optimization.
Calendars and Lead Times
Transport calendars, issue margins, and planning lead times configured.
Coverage Groups
Items must have correct coverage settings for planning.
Finite Capacity (Optional)
If capacity constraints should be considered, resources and calendars must be modeled.

## Required Configuration
### 4.4.1 Enable Planning Optimization
Master planning > Setup > Planning Optimization parameters
Use Planning Optimization = Yes
Exclude company from Planning Optimization = No
### 4.4.2 Configure Master Plans
Master planning > Setup > Plans > Master plans
Set Current dynamic plan and link to Planning Optimization.
### 4.4.3 Delivery Date Control
For items requiring CTP:
Product information management > Released products > Sell tab
Delivery date control = CTP for Planning Optimization.
### 4.4.4 Batch Job for Dynamic Plan
Schedule Master planning batch job for the dynamic plan to run frequently.

## 4.5 Suggested Batch Jobs for Planning Optimization
To ensure continuous and accurate planning, set up these batch jobs:
### 4.5.1. Dynamic Plan (Current Plan)
Purpose: Supports real-time order promising and Batch CTP.
Frequency: Every 15–30 minutes.
Setup:
Navigate to Master planning > Master planning > Run > Master planning.
Select Dynamic plan.
Enable Regenerative planning.
Schedule as a recurring batch job.
### 4.5.2. Static Plan
Purpose: Provides a stable plan for analysis and long-term decisions.
Frequency: Once daily (e.g., overnight).
Setup:
Navigate to Master planning > Master planning > Run > Master planning.
Select Static plan.
Enable Regenerative planning.
Schedule as a nightly batch job.
### 4.5.3. Forecast Plan
Purpose: Incorporates demand forecasts into planning.
Frequency: Once daily or weekly, depending on forecast updates.
Setup:
Navigate to Master planning > Master planning > Run > Forecast planning.
Select the Forecast plan.
Schedule as a batch job after forecast updates.

## 4.6 Functional Behavior
When a sales order is created:
Requested date is set based on lead times and calendars.
Confirmed date remains blank until the next planning run.
After planning run:
Confirmed date is updated based on material and capacity availability.

## 4.7 Best Practices
Run the dynamic plan frequently to minimize delay.
Use ATP for stocked items and Batch CTP for make-to-order.
Ensure BOM and routing data are accurate and updated before enabling CTP.
Monitor batch job performance and adjust frequency as needed.



# 5.Packing
## 5.1 Packing Concepts in D365FO
There are four relevant packing approaches:
Predefined Packing for Sales Orders
Standard Packing
Production Packing
Predefined Production Packing (specialized for manufacturing scenarios)

## 5.2. Predefined Packing for Sales Orders
Purpose: Automates container creation for outbound shipments based on packing policies.
Configuration:
Container Types: Warehouse management > Setup > Containers > Container types
Define dimensions, max weight, and volume.
Container Packing Policies: Warehouse management > Setup > Containers > Container packing policies
Define rules (by weight, volume, or item).
Assign policy to Warehouse.
Configure Work Templates and Location Directives for packing.
Usage:
When a sales order is released to the warehouse, containers are created automatically.
Review in Warehouse management > Outbound > Pack.

## 5.3. Standard Packing
Purpose: Manual packing without predefined rules.
Configuration:
Enable Packing in Warehouse management parameters.
Define Packing stations if using WMS.
Usage:
Navigate to Pack form, manually create containers, assign items, confirm packing.

## 5.4. Production Packing
Purpose: Pack finished goods during or after production.
Configuration:
Enable Production Packing in Production control parameters.
Define Packing policies for production.
Configure Work templates for production output and packing.
Usage:
During Report as Finished, assign items to containers.

## 5.5. Predefined Production Packing
Purpose: Automates packing during production based on item-specific containerization rules.
Key Feature: Links item number to a container type so that when production output is reported, the system knows how to pack automatically.


### 5.5.1 Configuration Steps
#### 5.5.1.1 Activate Predefined Production Packing
Navigate to:
Production control > Setup > Production control parameters
Enable the parameter: Predefined production packing.

#### 5.5.1.2. Set Up Container Types
Navigate to:
Warehouse management > Setup > Containers > Container types
Define the following for each container type:
Container ID (e.g., PALLET01, BOX01)
Dimensions
Maximum weight
Volume

#### 5.5.1.3. Link Container Type to Item
Navigate to:
Warehouse management > Setup > Containers > Item number / Container type
Add a record for your item:
Select Item number.
Choose Container type (e.g., PALLET01, BOX01).
Enter Qty per container.
This setup drives the automatic package proposal when a production order is created.

#### 5.5.1.4. Validate Item Settings
General Tab (Administration group):
Check if Tracking dimension group = BATSER
Note: BATSER ensures traceability on batch and serial numbers.
Manage inventory tab:
Under Tracking group, click Batch number group.
Ensure Batch number group is set with parameter Update marking = Yes.
Update marking connects the sales and production order.
Manage cost tab:
Verify Complete unit = Yes if:
Product type = Item
Product subtype = Product master
Engineer tab (Action Pane):
In BOM group, click BOM version.
Ensure a BOM version exists with:
BOM type = Config BOM (for Product master items).
Coverage Code:
Set in one of the following:
Item coverage
Coverage group on the released product
General coverage group
Coverage code should be set to Requirement.

#### 5.5.1.5 Enable License Plate Tracking (Optional)
If using Warehouse Management System (WMS):
Ensure the warehouse and item are license plate controlled for traceability.

### 5.5.2 How It Works
When you create a production order and the parameter Production packing = Yes, the system looks up this Item number / Container type table to determine:
Which container type to use.
How many units per container.

### 5.5.3 “Create from BOM line” Function
Purpose: Used in Predefined Production Packing to generate packing structure based on the Bill of Materials (BOM).
How It Works:
When you click Create from BOM line in the packing setup:
The system reads the BOM lines for the finished product.
It calculates the required number of containers based on:
BOM component quantities.
Container capacity (weight/volume).
It creates a packing structure that mirrors the BOM hierarchy.
### 5.5.4 Use Case:
Ideal for complex assemblies where packing must reflect the BOM structure (e.g., kits, subassemblies).


## 5.6 Differences and When to Use


# 6.Shipping
## 6.1. Extended Shipment Validation
Purpose:
Extended shipment validation ensures that all critical data (delivery address, physical dimensions, weight, etc.) is correct before printing express labels or performing transport booking. It adds an extra layer of validation beyond the standard D365 checks.
Key Features:
Validates delivery address using an external service.
Checks physical dimensions and weight against configured limits.
Can block transport booking or warehouse work if validation fails.
Can trigger sales order hold until issues are resolved.
Configuration Steps:
Path:
Sales and marketing > Setup > Distribution > Extended shipment validation
Setup Table Fields:
Site (mandatory)
Mode of delivery (mandatory)
Forwarder (mandatory)
Forwarder label (Yes/No) – indicates if a forwarder-specific label is required.
Delivery address (Yes/No) – activates address validation.
Physical dimensions (Yes/No) – activates dimension checks.
Max pkg length, width, height, weight, volume – set limits for packages.
Max shipment weight and volume – set limits for entire shipment.
Integration Hub Parameters:
Integration hub > Setup > Integration hub parameters > Transport booking
Configure:
Del.Address validation order hold – order hold code if validation fails.
Del.Address validation block work – block warehouse work if validation fails.
Security:
Assign privileges:
SCATransportBookingSetupMaintain for maintain access.
SCATransportBookingSetupView for view access.

## 6.2. Express Labels
Purpose:
Express labels (also called forwarder labels) are shipping labels required by carriers like FedEx, DHL, etc. These labels are generated via integration with an external system (e.g., AEB) and printed through D365.
Key Features:
Labels include SSCC number, weight, dimensions, and validated address.
Printing can be manual or automatic (with packing list).
Supports reprint and renew (if data changes after first print).
Can enforce printing only after shipment is fully packed.
Configuration Steps:
Label Management Setup:
Path:
Inventory management > Setup > Label management
Label Group:
Create a group (e.g., PACK300) and set Extended label data = Forwarder express label.
Labels:
Define the label for express shipping.
Add input parameter RENEW (default = No).
Label Templates:
Configure events:
Button setup – Packages (manual print)
Report – AL Packing list (auto print)
Integration with AEB:
StreamServe sends label data to AEB.
AEB returns a printable image for the label.
Validation Before Printing:
Delivery address and dimensions must pass Extended Shipment Validation.
Optional:
Add watermark on AL shipping label if printed before shipment is complete.

## 6.3. Carrier and Logistic Service Providers
Purpose:
Defines the carriers (forwarders) and logistics service providers (LSPs) used for transport booking and label printing.
Configuration Steps:
Carrier Setup:
Path:
Sales and marketing > Setup > Distribution > Carrier
Define each forwarder (e.g., DHL, FedEx).
Logistics Service Providers:
Path:
Sales and marketing > Setup > Distribution > Logistics service providers
Link carriers to LSPs for integration.
Modes of Delivery:
Path:
Sales and marketing > Setup > Distribution > Modes of delivery
Assign mode of delivery to carriers (e.g., Express Air, Standard Road).
Transport Order Booking Types:
Define booking types for integration with TMS (e.g., AEB).
Extended Transport Calendar:
Configure pickup dates, cut-off times, and forwarder agreements.

Process Flow Summary
Shipment Creation:
Extended shipment validation checks address and dimensions.
If validation fails, order hold and work block are applied.
Packing Completed:
Express labels can be printed (manual or auto).
Labels are generated via AEB and printed through StreamServe.
Transport Booking:
After successful validation and label printing, booking is sent to TMS.

# 7. Sales order follow up
## 7.1. What are Workspaces?
Workspaces in Dynamics 365 Finance & Operations (D365FO) are role-based dashboards that consolidate tasks, data, and insights for a specific business function. They provide a single entry point for users to monitor KPIs, access frequently used forms, and take action without navigating multiple menus.
Purpose: Improve efficiency by grouping related tasks and data.
Components: Tiles, lists, links, and charts.

## 7.2. What are Tiles?
Tiles are visual elements within a workspace that represent a saved view or query. They can display:
Counts: Number of records matching a filter (e.g., open sales orders).
Status Indicators: Color-coded for quick attention.
Navigation: Clicking a tile opens the related form with the applied filter.

Using Workspaces and Tiles for Sales Order Follow-Up with Planning Optimization
When using Planning Optimization (where MRP runs as an external service), sales order follow-up becomes critical because confirmed ship dates depend on planning runs. Workspaces and tiles help monitor and act on these orders efficiently.

### 7.2.1 Step 1: Create Saved Views for Sales Order Monitoring
Navigate to:
Sales and marketing > Sales orders > All sales orders
Apply filters for scenarios like:
Orders with delivery date issues.
Orders waiting for CTP (Capable-to-Promise) calculation.
Orders with delayed confirmed ship dates.
Save these as personal views (e.g., “Orders Awaiting CTP”).

### 7.2.2 Step 2: Add Tiles to a Workspace
From the filtered view:
Go to Options > Add to workspace.
Choose:
Workspace: Select an existing one or create a new (e.g., “Sales Order Follow-Up”).
Presentation: Select Tile.
Configure:
Display name: e.g., “Orders Awaiting CTP”.
Show count: Yes (to display the number of matching orders).
Repeat for other critical views (e.g., “Orders Past Requested Date”).

### 7.2.3 Step 3: Add Lists for Detailed Monitoring
Instead of just tiles, add a List to the workspace for quick inline review.
Configure columns to show:
Sales order number
Customer
Requested ship date
Confirmed ship date
Delivery date control


## 7.3 Using “Confirmed as Requested” and “Capacity Available Date”
Confirmed as requested:
Logic: If Confirmed ship date = Requested ship date, then value = Yes; otherwise, No.
This helps identify orders where the system could not meet the customer’s requested date.
Capacity available date:
Indicates the earliest date when capacity is available for production or fulfillment.
Useful for prioritizing orders and communicating realistic delivery dates to customers.
When entering a “capacity available date” in EDI que this date will become the “requested date” once
The order is processed and the actual requested date from the customer will be “original requested date” instead.
So, when checking “confirmed as requested” we basically check material availability and also capacity as we have set this date our self, according to our capacity.
Example of how to use it in tiles below.

## 7.4 Example Tiles for Sales Order Follow-Up with Planning Optimization

### 7.4.1 Tile 1: Orders Ready After Planning Optimization – Not Confirmed as Requested
Purpose: Orders where:
Planning optimization status = Ready
No order confirmation sent
Confirmed as requested = No
















### 7.4.2 Tile 2: Orders Ready After Planning Optimization – Confirmed as Requested
Purpose: Orders where:
Planning optimization status = Ready
No order confirmation sent
Confirmed as requested = Yes
















### 7.4.3 Tile 3: Orders Not Yet Processed by Planning Optimization
Purpose: Orders processed through EDI but not yet through Planning Optimization:
CTP for Planning Optimization status = Not ready













## 7.5 Benefits
Real-time visibility: Monitor orders waiting for planning results.
Prioritization: Focus on high-priority or delayed orders.
Efficiency: One-click navigation to filtered lists for corrective actions.
We can set up a batch job that checks if the order is “confirmed as requested” and auto confirm these orders to the customer.
This allow us to know which orders that are OK and what orders needs to be investigated on why they got a date longer then the capacity date that we set.


































