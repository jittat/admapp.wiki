ขั้นตอนคร่าว ๆ เป็นดังนี้

* เพิ่มโมเดล
* สร้าง view (เปล่า ๆ) สำหรับฟอร์ม
* สร้าง url ใน urls.py (ตามแอพ) ให้วิ่งไปหา view
* ใส่ปุ่มง่าย ในหน้าหลัก ให้กดไปฟอร์มได้
* สร้าง Form (ไว้ใน view) อาจจะใช้ [ModelForm](https://docs.djangoproject.com/en/1.11/topics/forms/modelforms/#django.forms.ModelForm) ก็ได้
  * ในส่วนของ view ที่เกี่ยวกับฟอร์มมันจะใช้โครงสร้างประมาณนี้ [ตัวอย่าง view](https://docs.djangoproject.com/en/1.11/topics/forms/#the-view) นั่นคือถ้า `request.method` เท่ากับ `'POST'` จะถือว่าเป็นการ submit form ถ้าไม่ใช่ถือว่าเข้ามาเปิดฟอร์ม
* ถ้าฟอร์มไม่มีข้อมูลมาก่อน สั่งสร้างฟอร์มประมาณ `form = NameForm()` ก็พอได้ แต่ถ้าเป็นการ edit ข้อมูล ทำแค่นี้ไม่พอ ต้อง bind ข้อมูลเก่าเข้ากับฟอร์มด้วย โดยวิธีการใส่ค่าเก่าทำได้สองแบบ ดังนี้
  * ตอนสร้าง form ให้เอาข้อมูลใส่ได้ทาง dict [เช่นตัวอย่างนี้](https://docs.djangoproject.com/en/1.11/ref/forms/api/#django.forms.Form)
  * ถ้าเป็น ModelForm จะใส่ค่าเก่าจาก model ให้ส่ง parameter `instance` ไปให้ตอนสร้างฟอร์ม  เช่นด้านล่าง

```
# Creating a form to change an existing article.
>>> article = Article.objects.get(pk=1)
>>> form = ArticleForm(instance=article)
```

* ถ้าฟอร์ม validate ไม่ผ่าน ให้ render กลับไปแบบเดิม ถ้า validate ได้เซฟได้ ถ้าเป็นข้อมูลพื้นฐาน ควร redirect กลับไป appl:index โดยสั่งประมาณ

```
    return redirect(reverse('appl:index'))
```

อย่าลืม import `redirect` และ `reverse` ด้วย