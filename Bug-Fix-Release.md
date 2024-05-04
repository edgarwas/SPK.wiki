
Bug Fixes Release 
 
Von: [edgar.wassmuth@gmx.de](mailto:edgar.wassmuth@gmx.de) 
Gesendet: 27.07.2023 09:16 
An: Hofferbert, Thomas <[Thomas.Hofferbert@EKHN.de](mailto:Thomas.Hofferbert@EKHN.de)>; Fuelbert, Alexander <[Alexander.Fuelbert@ekhn.de](mailto:Alexander.Fuelbert@ekhn.de)> 
Cc: [ellen.klaproth@ekhn.de](mailto:ellen.klaproth@ekhn.de); Steiger-Schunk, Brigitte <[Brigitte.Steiger-Schunk@ekhn.de](mailto:Brigitte.Steiger-Schunk@ekhn.de)>; Diehl, Ralf <[Ralf.Diehl@EKHN-KV.de](mailto:Ralf.Diehl@EKHN-KV.de)> 
Archiviert: 31.07.2023 07:32 
Ordner: Outlook edgar.wassmuth@gmx.de/Gesendet 

 

Hallo zusammen,

 

es gibt ein Bug Fixes Release der DataFlex Runtime.

Ich habe den Client auf den Telekom Server gestellt. Wenn alles installiert ist, stelle ich eine neue Version auf den Server.

[@Fuelbert, Alexander](mailto:Alexander.Fuelbert@ekhn.de) Bitte herunterladen und Herrn Hofferbert zur Verfügung stellen.

 

Installieren des Updates

Die Updates sind als vollständige Neuinstallationen verfügbar, einschließlich der Studio-, Server- und Client-Installationen, und ersetzen die vorherige Version.

Um das Update zu installieren, müssen zunächst alle derzeit installierten Versionen von DataFlex 2022 deinstalliert werden.
 
Zwischen der Deinstallation und der Installation des neuen DataFlex 2022-Builds ist ein Neustart erforderlich.
 
Beachten Sie, dass die Installation von DataFlex 2022 nach der Deinstallation eines früheren Builds die Evaluierungslizenz automatisch neu installiert und Sie Ihre DataFlex Studio-Lizenz nach Abschluss der Installation registrieren müssen. Sie können sich aus dem Studio heraus registrieren (unter Hilfe | Lizenz-Registrierung...) oder verwenden Sie "DataFlex registrieren" im Startmenü "DataFlex 2022 – 20.1".
 

 

 

 

Bug Fixes
WebApp Framework
A Security patch was included that fixes potential data leakage in the cWebCombo and cWebParentCombo.

Note that if you use one of these controls in data-aware mode with pbEnabled, pbVisible, or pbRender at Design Time on False, you might need to send a [Refill](https://docs.dataaccess.com/dataflexhelp/mergedProjects/VDFClassRef/cWebCombo-Procedure-Refill.htm).

·        Pressing Enter in cWebSuggestionForm with cWebList does not trigger OnRowClick.

·        Adding a WebColumnCheckbox to a cWebGrid breaks focus rotation.

·        WebAppServer sometimes get stuck when start / stopping processes.

·        cWebDynamicObjectContainer forgets the order of child objects (columns).

 
Connectivity
·        Set_Attribute DF_FILE_USE_DUMMY_ZERO_DATE caused memory violation.

·        SQL drivers crashed after long error from backend.
There was a memory overwrite in error handling when the backend returned long error text (> 500) in all SQL drivers.

·        Embedded SQL Setting SQLSTMTATTRIB_CURSOR_TYPE broken in DF20.x.
This was a 64-bit issue where the cursor would not change type when using Send SQLSetStmtAttribute of hstmt SQLSTMTATTRIB_CURSOR_TYPE SQL_CURSOR_STATIC.

·        Fixed issue where a Find after Fill_Field DF_LOW/DF_HIGH would in some circumstances find wrong record.

·        Finds on indexes having NULL not working correct.
The generated WHERE clause was not correct when there were NULL values in an index segment.

 
Runtime
·        WString null terminator issue:
After Including Windows.pkg a following of Repeat on a WString and AddressOf causes an access violation.

·        Uppercase crashes on invalid strings.

·        Memory violation on large strings in replaces().

·        WebServices XmlHandle bug:
When returning custom xml from a web-service by returning an XmlHandle, it sometimes adds garbage to the response.

·        Scalar variable SQL restructure error.

·        GPF in SortArray on non-initialized members in string array

·        Append behavior change between 19.x and 20.x:
when the first argument of append is an integer instead of a string, it performs a numeric append (addition) instead of a string concatenation.

·        ReadLn does not read more than 65535 characters.

 
