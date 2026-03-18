# Assignment 2 — EF Core 8.0

## Data Model
- Departments  (Id, Name, MgrName)
- Students     (Id, Name, Age, DepartmentId)
- Courses      (Id, Name, Degree, MinDegree, DepartmentId)
- Teachers     (Id, Name, Salary, Address, CourseId, DepartmentId)
- StuCrsRes    (StudentId [PK], CourseId [PK], Grade)  ← composite PK junction table

## Routes
- /Student/ShowAll            → all students
- /Student/ShowDetails?id=3   → student with id=3

## Steps to run

### 1. Open in Visual Studio
Double-click Assignment2.sln

### 2. Update connection string
Open appsettings.json and update the connection string if needed:
- LocalDB (default):  Server=(localdb)\mssqllocaldb;Database=Assignment2DB;Trusted_Connection=True
- SQL Server Express: Server=.\SQLEXPRESS;Database=Assignment2DB;Trusted_Connection=True

### 3. Run Migrations (Package Manager Console in VS)
Tools → NuGet Package Manager → Package Manager Console

Add-Migration InitialCreate
Update-Database

OR using CLI:
dotnet ef migrations add InitialCreate
dotnet ef database update

### 4. Run the app
Press Ctrl+F5

The database will be created with seed data automatically.
