ใน app บางทีเราจะ dump ข้อมูลเริ่มต้นไว้ใน fixtures เพื่อนำเข้าได้ง่ายตอนทดสอบ  ตอนนี้ใน `appl` มี fixtures พื้นฐานอยู่เช่นวิทยาเขต คณะ โครงการรับสมัครและสาขาวิชา  ในการนำเข้าให้สั่ง (ตามลำดับ) ดังนี้

```
./manage.py loaddata campuses
./manage.py loaddata faculties
./manage.py loaddata admission_projects_and_rounds
./manage.py loaddata majors
```
