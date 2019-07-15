# MoB 2.0 
MoB is a service that delivers mail and commerce in a zero-carbon way. The website helps clients submit orders and the staff manage orders. 

# Technical 
## UI Components
### Order Component
- status: enum (outgoing, inProgress, completed)
- orderNo: Number
- assignedMessenger: Biker (defined in DB schema)
- companyName: String
- startingAddress: String
- destAddress: String

## DB Schema
### Bikers Schema
- bikers: [Biker]
- availableBikers: [Bikers]

### Biker Schema
- contactName: String
- contactNumber: Number
- numCurrentOrders: Number
- isAvailableTomorrow: Boolean
- isAvailableToday: Boolean

### Order Schema
- orderNum: Number
- clientContactName: String
- clientCompanyName: String
- clientAddress: String
- clientDistrict: String
- specialInstructions: String
- typeOfLoad: String
- mode: enum (one-way, round-trip)
- voucher: enum (none, diff types of invoices)
- distance: Number
- rate: Number
- methodOfPayment: enum (cash, credit) 
- operator: String
- RUC: Number
- destContactName: String
- destCompanyName: String
- destAddress: String
- destDistrict: String
- destPhoneNumber: Number
- orderDate: Date
- assignedMessenger: Biker
- kgOfC02Saved: Number
- typeOfRate: enum (e-commerce, enterprise, express, juntoz)
 
### Company Schema
- approvedEmployees: [User]
- RUC: String
- pastOrders: [Order]
- typeOfRate: enum (e-commerce, enterprise, express, juntoz)
- companyName: String

### User Schema
- isVerified: Boolean
- name: String
- phoneNumber: Number
- username: String
- password: String
- email: String
- employer: String
- defaultOrigin: String
- defaultDest: String
- isAdmin: Boolean
- dateCreated: Date