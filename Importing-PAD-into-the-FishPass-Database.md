## Intent
Eventually this will be interfaced via the ADMIN portion of the tool. For now, it must be called from the command line. It is expected that this will change as we work to best fit what comes out of the PAD natively.

## Command
python manage.py import_PAD `EXCEL_FILE`

## Usage
1 argument - an Excel spreadsheet exported from the PAD with appropriate fields (see below).

## Fields/Types:
### Required Fields
   * PAD_ID - Integer
   * PassageID - Integer
   * StreamName - String
   * TributaryTo - String
   * SiteName - String
   * SiteType - String
   * BarStatus - String
   * Protocol - String
   * AssessedBy - String
   * County - String
   * OwnershipType - Integer
   * NHDCOMID - Integer
   * NHDComMeas - Float
   * Point_X - Float (valid longitude coordinate)
   * Point_Y - Float (valid latitude coordinate)
   * State - String (two characters, like "CA")
   * Updated - date string in YYYY-MM-DD format
   * ESU_COHO - String
   * ESU_CHIN - String
   * ESU_STEEL - String
   * Miles_Upst - Float
   * DS_ID - Integer
   * DS_Barrier - Integer

### Optional Fields
   * HUC8_Code - Integer (8 digits)
   * HUC8_Name - String
   * HUC10_Code - Integer (10 digits)
   * HUC10_Name - String
   * HUC12_Code - Integer (12 digits)
   * HUC12_Name - String