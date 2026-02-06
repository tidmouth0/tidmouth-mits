# Tidmouth Maintenance and Incident Tracking System Specifications
## Purpose
* Organize and streamline tracking for cost and time efficiency
* Keep accessible records of events and items for performance insights

## Features
* Schedule and complete maintenance tasks
* Track and resolve incidents
* Keep inventory of equipment and assets; assign maintenance items and incidents
* Assign technicians to maintenance jobs and incidents; add managers to schedule technicians
* View analytics on item completion and incident response times; audit changes to the system

### Maintenance
* View a list of upcoming, recently completed, and outstanding maintenance items
* Schedule a new maintenance item and set the frequency, completion deadline, and assign technicians
* Assign assets and equipment involved in the maintenance work
* Track maintenance progress through timestamped work logs
* Mark off completed maintenance jobs

### Incidents
* View a list of current and resolved incidents
* Record a new incident with involved assets and equipment
* Assign technicians and receive issue status updates
* Mark off resolved incidents

### Inventory
* View a list of assets and equipment filtered by department, location, or assigned technician
* Register an inventory item and schedule related maintenance work
* Check out an item and track its use and return
* View incidents involving an item

### Users
* View a list of viewers, technicians, managers, and admins in the system
* Add a new user and assign a role:

### Analytics
* Audit changes done by any user to any item in the system 
* View a list of open incidents and overdue maintenance work
* Measure common metrics such as Mean Time To Repair

## Scope
* The system supports features outlined above. Additional functionality may or may not be present. Planned features are outlined at the end of the spec
* The system is designed for a small single work site and is expected to run on a single server. This has performance and security implications:
  * The system can sustain moderate use by a small to medium size team. Heavy use or large teams may result in performance issues
  * The system is best suited for a trusted team of technicians and managers. Access control is implemented to avoid unauthorized changes by user roles

## User roles
Each user is assigned as a Viewer, Technician, Manager, or Admin upon creation. They have the following access:

### Viewer
Viewers are users that only need read-only access to the system. They can:
* View any maintenance item
* View any incident
* View any inventory item
* View users assigned to a maintenance item or an incident

### Technician
Technicians are users that perform maintenance work assigned to them and record incidents into the system. In addition to Viewer access, they can:
* Record work logs to assigned maintenance items
* Mark assigned maintenance items as completed
* Record new incidents and add status updates
* Mark assigned incidents as resolved
* Check out any inventory item

### Manager
Managers are users that schedule technicians and assign work to them. In addition to Technician access, they can:
* Schedule, modify, and remove any maintenance item
* Record, modify, and remove any incident
* Register, modify, and remove any inventory item
* View every user
* Add a user with Viewer or Technician role
* Modify and remove any user with Viewer or Technician role
* View analytics

### Admin
Admins are users that oversee the whole system. In addition to Manager access, they can:
* Add, modify, and remove any user

## Planned features
* Granular permissions
* File attachment support
* Multi-site support
* Inventory tags