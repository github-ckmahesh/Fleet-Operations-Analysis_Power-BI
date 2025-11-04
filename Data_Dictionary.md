# Data Dictionary (Anonymised Fleet Assessment)

## Customers.csv
- CustomerID (key): CUST001..
- CustomerName: anonymised
- Region: North/South/East/West
- Industry: Retail/Manufacturing/3PL/Carrier/E-commerce

## Employees.csv
- EmployeeID (key): EMPxxx
- EmployeeName: anonymised
- Role: Driver/Technician
- Department
- BaseHourlyUSD

## Vehicles.csv
- VehicleID (key): TRKxxx
- VehicleType: Tow Truck/Service Truck
- PrimaryDriverID (fk -> Employees.EmployeeID)

## WorkOrders.csv
- CallID (key)
- ReceivedAt/DispatchedAt/EnRouteAt/OnSceneAt/CompletedAt
- JobType: Towing, Recovery, Roadside Repair, Scheduled PM, DOT Inspection
- CustomerID (fk -> Customers.CustomerID)
- Region
- AssignedDriverID (fk -> Employees.EmployeeID)
- VehicleID (fk -> Vehicles.VehicleID)
- CustomerName (denormalised)
- AssignedDriverName (denormalised)

## Invoices.csv
- CallID (fk -> WorkOrders.CallID)
- InvoiceNumber
- CustomerID (fk)
- AssignedDriverID (fk)
- VehicleID (fk)
- CompletionDate
- PartsFee/LaborFee/MiscFee/TowingFee
- SubTotal/Tax/InvoiceTotal
- PaymentsReceived/CurrentAmountDue
- PaymentDate (nullable)

## Telematics.csv
- VehicleID (fk)
- Date
- MilesDriven
- IdleHours
- OffHoursUsageFlag (1 = outside typical hours)

## FuelCards.csv
- Date
- VehicleID (fk)
- FuelGallons/FuelCostUSD
- Odometer
- Location

## Expenses.csv
- Date
- EmployeeID (fk)
- Category: Parts & Materials, Vehicle Maintenance, Travel, Tolls & Parking, Office Supplies, Tools & Equipment, Training
- Merchant
- AmountUSD
- CallID (optional fk -> WorkOrders.CallID)

## StaffHours.csv
- EmployeeID (fk)
- WeekStart (Monday)
- Hours/OvertimeHours
- LaborCostUSD (estimated)
- Department
- AssignedVehicleID
