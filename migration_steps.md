## Step 1: Create a new database
```
CREATE DATABASE apiary_dev;
CREATE USER apiary_dev WITH PASSWORD '<password>';
GRANT ALL PRIVILEGES ON DATABASE "apiary_dev" to apiary_dev;
\c apiary_dev
create extension postgis;
GRANT ALL ON ALL TABLES IN SCHEMA public TO apiary_dev;
GRANT ALL ON SCHEMA public TO apiary_dev;
```

## Step 2: Dump data and reversion schema from the ledger_prod
```
pg_dump -U ledger_prod -W --exclude-table='django_cron*' -t 'disturbance_*' -t 'django_*' -t 'taggit_*' -t 'auth_group' -t 'auth_permission' -t 'accounts_document' ledger_prod -h <host> > /tmp/apiary_ledger_tables_YYYYMMDD.sql
pg_dump --schema-only -U ledger_prod -W -t 'reversion_*' -h <host> > /tmp/reversion_schema_apiary_ledger_tables.sql
```
Enter password for the ledger_prod database

## Step 3: Import dumped data and reversion schema into newly created database
```
psql -U apiary_dev apiary_dev -W -h <host> < /tmp/apiary_ledger_tables_YYYYMMDD.sql
psql -U apiary_dev apiary_dev -W -h <host> < /tmp/reversion_schema_apiary_ledger_tables.sql
```
Enter password for the apiary_dev database

## Step 4: Fix and Apply migrations
### 1. Create copy of table: django_migrations
```
CREATE TABLE django_migrations_temp AS SELECT * from django_migrations;
```
### 2. Delete migrations in order to apply ledger_api_client migrations
```
delete from django_migrations where id > 11;
```
### 3. Apply ledger_api_client migrations
```
python manage.py migrate ledger_api_client
```
### 4. Reinsert the migrations that were deleted in the Step 4-2
```
insert into django_migrations (id,app,name,applied) select * from  django_migrations_temp  where id > 11;
```
### 5. Apply other migrations
```
./manage.py migrate admin
./manage.py migrate disturbance
./manage.py migrate
```
## Step 5: Additional setup requirements (non database related)
### 1. Make sure the licence template .docx file exists
```
- Go into the django admin and navigate to the 'Global Settings' area.
- Find the key 'Apiary licence template file' 
- Either clear and reupload the template file (you can copy it from production using azcopy in the appsteam-tools sidecar)
- or simply move it into the expected file path of 'media/apiary_licence_template/apiary_authority_permit_template_v3_friI1ma.docx' (file name may be slightly different)
```
### 2. Install the file extension whitelist fixture
This will allow users to upload the most common file extensions: .pdf, .jpg, .jpeg, .png, .heic, .docx, .bmp, .csv and .xlsx
```
./manage.py loaddata disturbance/fixtures/file_extension_whitelist.json
```
### 3. Make sure any important ENVs are configured

ENVs required for converting urls in email between internal and external:

```
APIARY_EXTERNAL_URL=<appropriate url depending on environment> e.g. apiary.dbca.wa.gov.au
APIARY_INTERNAL_URL=<appropriate url depending on environment> e.g. apiary-internal.dbca.wa.gov.au
```

### 4. Install the file maplayer and mapcolumn fixtures

Note: The actual json files not commited to version control as they contain private layer names.

Find them attached to the dev ops task (Apiary Licensing - UAT, BUG 18289) and create the files in AKS when deploying

This will populate the initial maplayers and columns

```
./manage.py loaddata maplayers.json
./manage.py loaddata mapcolumns.json
```
