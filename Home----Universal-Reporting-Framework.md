Welcome to the UniversalReportingFramework wiki!

Almost every programming project involves reporting in some way - a simple log, a CSV file, a email report, an XML dump, a PDF, an HTML webpage, an SQL database or (best of all) a NoSQL database.  Writing this infrastructure is tedious, repetitive and inefficient.  We can also learn a lot from each other's approaches.

Thus, the Universal Reporting Framework has been conceived.

The idea is simple:
* Any object in your project can inherit the BaseUniversalReportingObject abstract base class.
* This base class contains a Report object, comprised of a series of ReportTables.
* The BaseUniversalReportObject invokes DoReporting() - configurably, from code and/or when the destructor is invoked.
* DoReporting() calls first BuildReports() then SaveReports().
* BuildReports() uses to build automatic reports from the fields & properties in your class.  (We will add Attributes to allow the programmer control.
* SaveReports() then saves the Report object to whichever destinations are required: files, emails, databases, the web, etc.
* Saving to NoSQL means that any object can be saved, automatically, without the need for arduous schema-creation in SQL.

The goal is to make reporting as simple as inheriting a base class.  Everyone's contributions will be welcome.

This is my first open-source project, so please don't bite.  Help me learn and improve.