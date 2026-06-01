# Batch Processing

Project demo:

- Phan 1: doc file CSV hoac Excel tu Amazon S3.
- Phan 2: xu ly du lieu theo batch bang Spring Batch.
- Phan 3: lap lich chay batch job tu dong bang `@Scheduled`.
- Phan 4: export ket qua xu ly ra file CSV.

## Chay ung dung

```bash
mvn spring-boot:run
```

Ung dung chay tai:

```http
http://localhost:8080
```

Dashboard giao dien:

```http
http://localhost:8080/
```

H2 console:

```http
http://localhost:8080/h2-console
```

Thong tin dang nhap H2:

- JDBC URL: `jdbc:h2:mem:batchdb`
- User: `sa`
- Password: de trong

## Demo khong can AWS

Project co san file mau:

```text
src/main/resources/sample/students.csv
```

Chay batch voi file local trong classpath:

```powershell
Invoke-RestMethod -Method Post "http://localhost:8080/api/batch/import-s3-file?key=classpath:sample/students.csv"
```

Chay batch voi file Excel mau duoc tao bang Apache POI:

```powershell
Invoke-RestMethod -Method Post "http://localhost:8080/api/batch/import-s3-file?key=sample:students.xlsx"
```

Kiem tra du lieu da ghi vao H2:

```sql
SELECT * FROM PROCESSED_RECORDS;
```

Xem thong ke:

```http
GET http://localhost:8080/api/batch/statistics?key=classpath:sample/students.csv
```

Export ket qua ra CSV:

```http
GET http://localhost:8080/api/batch/export?key=classpath:sample/students.csv
```

## Cau hinh S3 that

Ung dung dung AWS SDK credential provider mac dinh, nen co the cau hinh bang environment variables:

```bash
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_REGION=ap-southeast-1
AWS_S3_BUCKET=your-bucket-name
```

API doc file tu S3:

```http
GET http://localhost:8080/api/s3/files/read?key=input/students.csv
```

API chay batch tu S3:

```http
POST http://localhost:8080/api/batch/import-s3-file?key=input/students.csv
```

Ho tro file:

- `.csv`
- `.xls`
- `.xlsx`

## Logic xu ly batch

Moi record se duoc xu ly nhu sau:

- Neu tat ca cot deu co du lieu: `VALID`
- Neu co cot rong: `INVALID`
- Luu them so dong, so cot, thoi gian xu ly va du lieu goc dang JSON

Xem ket qua da xu ly:

```http
GET http://localhost:8080/api/batch/processed-records?key=input/students.csv
```

Xem thong ke xu ly:

```http
GET http://localhost:8080/api/batch/statistics?key=input/students.csv
```

## Lap lich chay batch tu dong

Scheduler mac dinh dang tat de tranh tu goi S3 khi chua cau hinh AWS.

Muon bat scheduler:

```bash
BATCH_SCHEDULER_ENABLED=true
BATCH_SCHEDULER_S3_KEY=input/students.csv
BATCH_SCHEDULER_CRON=0 */5 * * * *
```

Cron mac dinh `0 */5 * * * *` nghia la chay moi 5 phut.
