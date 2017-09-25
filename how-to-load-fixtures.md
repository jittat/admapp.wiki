ใน app บางทีเราจะ dump ข้อมูลเริ่มต้นไว้ใน fixtures เพื่อนำเข้าได้ง่ายตอนทดสอบ  ตอนนี้ใน `appl` มี fixtures พื้นฐานอยู่เช่นวิทยาเขต คณะ โครงการรับสมัครและสาขาวิชา  ในการนำเข้าให้สั่งดังนี้ (ในอนาคตสามารถโหลดแยกทีละอันได้ แต่ต้องสั่งตามลำดับ)

```
./manage.py loaddata campuses faculties admission_projects_and_rounds majors
```
