ใน app บางทีเราจะ dump ข้อมูลเริ่มต้นไว้ใน fixtures เพื่อนำเข้าได้ง่ายตอนทดสอบ  

ตอนนี้ใน `appl` มี fixtures พื้นฐานอยู่ (ในไดเรกทอรี `appl/fixtures`) เช่น วิทยาเขต คณะ โครงการรับสมัครและสาขาวิชา  ในการนำเข้าให้สั่งดังนี้ (ในอนาคตสามารถโหลดแยกทีละอันได้ แต่ต้องสั่งตามลำดับ)

```
./manage.py loaddata campuses faculties admission_projects_and_rounds majors
```

ถ้าต้องการเทสอัพโหลด ให้โหลด fixture `test_project_uploaded_documents.json` ด้วย โดยสั่งดังนี้

```
./manage.py loaddata test_project_uploaded_documents
```

