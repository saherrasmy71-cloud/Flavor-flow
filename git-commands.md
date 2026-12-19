# خطوات الـ Git (FlavorFlow)

الريبو: https://github.com/saherrasmy71-cloud/Flavor-flow.git

## أولاً: Saher (صاحب الريبو) يرفع الكود

```bash
git clone https://github.com/saherrasmy71-cloud/Flavor-flow.git
cd Flavor-flow
# فك ضغط FlavorFlow_Source_Code.zip وانسخ محتوى مجلد FlavorFlow جوه المجلد ده
# (ملفات المشروع مباشرة، ومعاها README.md الجديد بدل القديم)
git add .
git commit -m "Add FlavorFlow source code and project README"
git push origin main
```

بعدها: **Settings → Collaborators → Add people** وضيف باقي الأعضاء (usernames بتاعتهم)، وكل واحد يقبل الدعوة من الإيميل.

## ثانياً: كل عضو ينفّذ الأوامر دي من حسابه هو

غيّر `BRANCH` و`NAME` حسب الجدول. أسماء الـ branches:

| العضو | BRANCH |
|---|---|
| Saher Rasmy | saher-fr1-fr4 |
| Youssef Sheta | youssef-fr5-fr8 |
| Loay Ali Mohmed | loay-fr9-fr12 |
| Ahmed Yasser | ahmed-yasser-fr13-fr16 |
| Ismail Khaled | ismail-fr17-fr22 |
| Ahmed Elsayed Megahed | ahmed-elsayed-fr23-fr27 |

```bash
git clone https://github.com/saherrasmy71-cloud/Flavor-flow.git
cd Flavor-flow
git config user.name "اسمك"
git config user.email "الإيميل المسجل على GitHub"

git checkout -b BRANCH

# اشتغل على جزئك (الـ FRs بتاعتك). أقل حاجة: ملف يوصف شغلك
mkdir -p docs/contributions
nano docs/contributions/NAME.md      # أو أي editor
```

اكتب في الملف مثلاً: الـ FRs بتاعتك، الملفات/الدوال المسؤول عنها في `src/backend.mjs` و`public/app.js`، وإزاي تختبرها. وياريت تعمل تحسين فعلي في الكود بتاعك كمان.

```bash
git add .
git commit -m "Document and review FR1-FR4 (Saher)"   # غيّر الرسالة لجزئك
git push -u origin BRANCH
```

## ثالثاً: تشيك قبل التسليم

- افتح اللينك من متصفح خاص: الريبو لازم يظهر من غير تسجيل دخول.
- تاب **Branches**: ست branches، وكل واحد فيه commit من صاحبه.
- الصفحة الرئيسية: README ظاهر فيه الاسم والفريق وطريقة التشغيل.
