Welcome to the UniversalReportingFramework wiki!

Almost every programming project involves reporting in some way - a simple log, a CSV file, a email report, an XML dump, a PDF, an HTML webpage, an SQL database or (best of all) a NoSQL database.  Writing this infrastructure is tedious, repetitive and inefficient.  We can also learn a lot from each other's approaches.

Thus, the Universal Reporting Framework has been conceived.

The idea is simple:
* Any object in your project can inherit the BaseUniversalReportingObject abstract base class.
* This base class contains a Report object, comprised of a series of ReportTables.
* The `BaseUniversalReportObject` invokes `DoReporting()` - configurably, from code and/or when the destructor is invoked.
* `DoReporting()` calls first `BuildReports()` then `SaveReports()`.
* `BuildReports()` uses to build automatic reports from the fields & properties in your class.  (We will add Attributes to allow the programmer control.
* `SaveReports()` then saves the Report object to whichever destinations are required: files, emails, databases, the web, etc.
* Saving to NoSQL means that any object can be saved, automatically, without the need for arduous schema-creation in SQL.  Collections are created on-the-fly from ReportTable names and then fields and properties are fed in.
* We distinguish three broad classes of fields & properties, each of which needs handling separately
    1. **Simple Types**: single-valued items that can be stored in a single database or report field
    1. **Complex Types**: classes and structures that contain multiple fields & properties, each of which needs its own report field or database column entry
    1. **Enumerable Types**: arrays, lists, dictionaries and any other collection that map to repeating report rows or database rows
* Each field or property may itself be a Complex Type or Enumerable Type, which can be tricky to handle with flat-file or email formats.  However NoSQL provides a neat solution, where nested types can be stored in fresh tables that are created on-the-fly.

The goal is to make implementing reporting as simple as inheriting a base class.  Everyone's contributions will be welcome.

This is my first open-source project, so please don't bite.  Help me learn and improve.

To that extent, I've given the project an unofficial name of Imhotep, after a revered scribe in Ancient Egypt.  Imhotep means "the one who comes in peace".  As his legend grew, he was eventually equated with Thoth, the god of architecture, mathematics and medicine, and patron of scribes - the reporters of their day.

NOTE: I've searched the internet and so far have not found any open-source projects that attempt this.  I'm surprised not to have found anything.  If I'm wrong, please point me in the right direction.