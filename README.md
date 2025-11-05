<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>سیستم نمرات | دبیرستان امام حسین (ع)</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/chart.js"></link>
  <style>
    :root {
      --primary: #1e40af;
      --gold: #f59e0b;
      --success: #16a34a;
      --danger: #dc2626;
      --light: #f8fafc;
      --dark: #1e293b;
      --gray: #6b7280;
    }
    * { font-family: 'Tahoma', sans-serif; }
    body {
      background: linear-gradient(135deg, #0f172a, #1e3a8a);
      min-height: 100vh;
      color: var(--dark);
    }
    .card {
      background: rgba(255, 255, 255, 0.98);
      border-radius: 1.8rem;
      box-shadow: 0 25px 50px rgba(0,0,0,0.22);
      backdrop-filter: blur(16px);
      border: 1px solid rgba(255,255,255,0.5);
      max-width: 650px;
      margin: 2rem auto;
      animation: fadeIn 0.7s ease-out;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .logo-img {
      width: 110px;
      height: 110px;
      object-fit: contain;
      border-radius: 50%;
      border: 6px solid var(--gold);
      box-shadow: 0 8px 20px rgba(245,158,11,0.4);
      background: white;
    }
    .school-title {
      font-weight: 900;
      color: var(--primary);
      font-size: 1.6rem;
      letter-spacing: 1.2px;
    }
    .nav-tabs .nav-link {
      border-radius: 1rem;
      font-weight: bold;
      color: var(--dark);
    }
    .nav-tabs .nav-link.active {
      background: var(--primary);
      color: white;
    }
    .grade-badge {
      font-size: 1.1rem;
      padding: 0.5rem 1rem;
      border-radius: 1.5rem;
      font-weight: bold;
    }
    .avg-circle {
      width: 90px; height: 90px; border-radius: 50%;
      background: conic-gradient(var(--primary) 0% 0%, #e2e8f0 0%);
      display: flex; align-items: center; justify-content: center;
      font-size: 1.5rem; font-weight: bold; color: white;
      margin: 0 auto;
    }
    .chart-container {
      position: relative; height: 220px; margin: 1.5rem 0;
    }
    .alert {
      border-radius: 1rem; font-size: 0.9rem; border: none;
    }
    .table th {
      background: linear-gradient(135deg, #dbeafe, #bfdbfe) !important;
      color: var(--primary);
      font-weight: bold;
    }
    .btn-gold {
      background: var(--gold); color: white; border: none;
      font-weight: bold; transition: all 0.3s;
    }
    .btn-gold:hover {
      background: #d97706; transform: translateY(-2px);
    }
    footer {
      font-size: 0.85rem; color: rgba(255,255,255,0.8);
      text-align: center; margin-top: 3rem;
    }
    .qr-code {
      width: 130px; height: 130px; margin: 1rem auto; display: block;
    }
    .toast {
      position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%);
      z-index: 9999; min-width: 320px; animation: slideUp 0.5s;
    }
    @keyframes slideUp {
      from { transform: translate(-50%, 100px); opacity: 0; }
      to { transform: translate(-50%, 0); opacity: 1; }
    }
    .upload-btn {
      position: relative; overflow: hidden; display: inline-block;
    }
    .upload-btn input[type=file] {
      position: absolute; left: -9999px;
    }
  </style>
</head>
<body>
  <div class="container py-4">
    <div class="card p-4 p-md-5">
      <!-- هدر -->
      <div class="text-center mb-4">
        <img id="schoolLogo" src="https://via.placeholder.com/110/1e40af/ffffff?text=امام+حسین+(ع)" 
             alt="لوگو" class="logo-img mx-auto d-block">
        <h2 class="school-title mt-3">دبیرستان امام حسین (ع)</h2>
        <p class="text-muted">سیستم هوشمند مدیریت نمرات</p>
      </div>

      <!-- فرم ورود -->
      <div id="loginForm">
        <div class="mb-3">
          <input type="text" id="username" class="form-control form-control-lg" placeholder="نام کاربری (کد ملی / کد پرسنلی)" />
        </div>
        <div class="mb-3">
          <input type="password" id="password" class="form-control form-control-lg" placeholder="رمز عبور" />
        </div>
        <button onclick="login()" class="btn btn-primary w-100 btn-lg">
          <i class="bi bi-box-arrow-in-right"></i> ورود
        </button>
        <div class="alert alert-info mt-3 small">
          <strong>راهنما ورود:</strong><br>
          مدیر: <code>admin</code> / <code>admin123</code><br>
          دبیر: <code>teacher1</code> / <code>1234</code><br>
          دانش‌آموز: کد ملی + رمز
        </div>
      </div>

      <!-- پنل دانش‌آموز -->
      <div id="studentPanel" class="d-none">
        <div class="d-flex justify-content-between align-items-center mb-3">
          <h4 id="studentName" class="mb-0"></h4>
          <button onclick="logout()" class="btn btn-outline-danger btn-sm">
            <i class="bi bi-box-arrow-left"></i>
          </button>
        </div>

        <ul class="nav nav-tabs mb-3" id="studentTabs">
          <li class="nav-item"><a class="nav-link active" data-bs-toggle="tab" href="#s-grades">نمرات</a></li>
          <li class="nav-item"><a class="nav-link" data-bs-toggle="tab" href="#s-chart">نمودار</a></li>
          <li class="nav-item"><a class="nav-link" data-bs-toggle="tab" href="#s-report">کارنامه</a></li>
        </ul>

        <div class="tab-content">
          <div class="tab-pane fade show active" id="s-grades">
            <div class="text-center mb-4">
              <div class="avg-circle" id="s-avgCircle">0</div>
              <p class="mt-2">میانگین ترم</p>
            </div>
            <table class="table table-bordered table-hover">
              <thead><tr><th>درس</th><th>نمره</th><th>وضعیت</th></tr></thead>
              <tbody id="s-gradesBody"></tbody>
            </table>
          </div>
          <div class="tab-pane fade" id="s-chart">
            <div class="chart-container">
              <canvas id="s-gradeChart"></canvas>
            </div>
          </div>
          <div class="tab-pane fade" id="s-report">
            <button onclick="printReport()" class="btn btn-gold w-100 mb-3">
              <i class="bi bi-printer"></i> چاپ کارنامه PDF
            </button>
            <div id="s-qrCode" class="text-center"></div>
          </div>
        </div>
      </div>

      <!-- پنل دبیر -->
      <div id="teacherPanel" class="d-none">
        <div class="d-flex justify-content-between align-items-center mb-3">
          <h4 class="mb-0">پنل دبیر — <span id="teacherName"></span></h4>
          <button onclick="logout()" class="btn btn-outline-danger btn-sm">
            <i class="bi bi-box-arrow-left"></i>
          </button>
        </div>

        <div class="mb-3">
          <select id="teacherClass" class="form-select" onchange="loadClassStudents()">
            <option value="">کلاس را انتخاب کنید</option>
          </select>
        </div>

        <div id="teacherStudents" class="list-group" style="max-height: 500px; overflow-y: auto;"></div>

        <div id="teacherEdit" class="mt-3 d-none">
          <hr>
          <h5>وارد کردن نمره — <span id="editStudentName"></span></h5>
          <div id="teacherGradeInputs"></div>
          <button onclick="saveTeacherGrade()" class="btn btn-success w-100 mt-3">
            <i class="bi bi-save"></i> ذخیره نمره
          </button>
        </div>
      </div>

      <!-- پنل مدیر -->
      <div id="adminPanel" class="d-none">
        <div class="d-flex justify-content-between align-items-center mb-3">
          <h4 class="mb-0">پنل مدیریت</h4>
          <button onclick="logout()" class="btn btn-outline-danger btn-sm">
            <i class="bi bi-box-arrow-left"></i>
          </button>
        </div>

        <ul class="nav nav-tabs mb-3">
          <li class="nav-item"><a class="nav-link active" data-bs-toggle="tab" href="#a-students">دانش‌آموزان</a></li>
          <li class="nav-item"><a class="nav-link" data-bs-toggle="tab" href="#a-teachers">دبیران</a></li>
          <li class="nav-item"><a class="nav-link" data-bs-toggle="tab" href="#a-backup">پشتیبان</a></li>
        </ul>

        <div class="tab-content">
          <div class="tab-pane fade show active" id="a-students">
            <div class="input-group mb-3">
              <input type="text" id="searchStudent" class="form-control" placeholder="جستجو..." onkeyup="filterStudents()">
              <button class="btn btn-primary" onclick="addStudent()">
                <i class="bi bi-person-plus"></i>
              </button>
            </div>
            <div class="list-group" id="adminStudentList" style="max-height: 500px; overflow-y: auto;"></div>
          </div>

          <div class="tab-pane fade" id="a-teachers">
            <button onclick="addTeacher()" class="btn btn-success mb-3">
              <i class="bi bi-person-plus"></i> دبیر جدید
            </button>
            <div class="list-group" id="teacherList"></div>
          </div>

          <div class="tab-pane fade" id="a-backup">
            <button onclick="backupData()" class="btn btn-warning w-100 mb-2">
              <i class="bi bi-download"></i> دانلود پشتیبان
            </button>
            <div class="upload-btn">
              <button class="btn btn-info w-100">
                <i class="bi bi-upload"></i> بازیابی از فایل
              </button>
              <input type="file" accept=".json" onchange="restoreData(event)">
            </div>
            <div class="mt-3">
              <label>آپلود لوگو:</label>
              <input type="file" accept="image/*" onchange="uploadLogo(event)" class="form-control">
            </div>
          </div>
        </div>
      </div>
    </div>

    <footer>
      © ۱۴۰۴ دبیرستان امام حسین (ع) — سیستم هوشمند نمرات v4 | طراحی شده با هوش مصنوعی
    </footer>
  </div>

  <!-- توست -->
  <div class="toast align-items-center text-white bg-success border-0" role="alert" id="toast">
    <div class="d-flex">
      <div class="toast-body" id="toastBody"></div>
      <button type="button" class="btn-close btn-close-white me-2 m-auto" data-bs-dismiss="toast"></button>
    </div>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/qrcode.js"></script>
  <script>
    // داده‌های اولیه
    let data = {
      students: [
        { id: "0012345678", name: "علی محمدی", password: "1234", class: "دهم-۱", grades: {} },
        { id: "0098765432", name: "زهرا احمدی", password: "5678", class: "دهم-۱", grades: {} }
      ],
      teachers: [
        { id: "teacher1", name: "آقای رضایی", password: "1234", subject: "ریاضی", classes: ["دهم-۱"] },
        { id: "teacher2", name: "خانم حسینی", password: "5678", subject: "ادبیات", classes: ["دهم-۱"] }
      ],
      admin: { username: "admin", password: "admin123" },
      classes: ["دهم-۱", "دهم-۲", "یازدهم-۱"],
      lessons: ["ریاضی", "فیزیک", "شیمی", "ادبیات", "قرآن", "ورزش", "زبان"]
    };

    let currentUser = null;
    let chart = null;

    // بارگذاری داده
    if (localStorage.getItem('schoolData_v4')) {
      data = JSON.parse(localStorage.getItem('schoolData_v4'));
    }

    // ذخیره خودکار
    setInterval(() => localStorage.setItem('schoolData_v4', JSON.stringify(data)), 5000);

    // توابع ورود
    function login() {
      const u = document.getElementById('username').value.trim();
      const p = document.getElementById('password').value;

      if (u === data.admin.username && p === data.admin.password) {
        currentUser = { type: 'admin' };
        showAdminPanel();
        return;
      }

      const teacher = data.teachers.find(t => t.id === u && t.password === p);
      if (teacher) {
        currentUser = { type: 'teacher', data: teacher };
        showTeacherPanel(teacher);
        return;
      }

      const student = data.students.find(s => s.id === u && s.password === p);
      if (student) {
        currentUser = { type: 'student', data: student };
        showStudentPanel(student);
        return;
      }

      alert("نام کاربری یا رمز عبور اشتباه است!");
    }

    function showStudentPanel(student) {
      hideAll();
      document.getElementById('studentPanel').classList.remove('d-none');
      document.getElementById('studentName').textContent = student.name;
      initGrades(student);
      renderStudentGrades(student);
      renderStudentChart(student);
      renderStudentQR(student);
    }

    function initGrades(student) {
      data.lessons.forEach(lesson => {
        if (!(lesson in student.grades)) student.grades[lesson] = 0;
      });
    }

    function renderStudentGrades(student) {
      const tbody = document.getElementById('s-gradesBody');
      tbody.innerHTML = '';
      let total = 0, count = 0;
      data.lessons.forEach(lesson => {
        const grade = student.grades[lesson] || 0;
        total += grade; count++;
        const status = grade >= 10 ? 'قبول' : 'مردود';
        const badge = grade >= 10 ? 'bg-success' : 'bg-danger';
        tbody.innerHTML += `<tr><td>${lesson}</td><td><span class="badge ${badge}">${grade}</span></td><td>${status}</td></tr>`;
      });
      const avg = (total / count).toFixed(2);
      document.getElementById('s-avgCircle').textContent = avg;
      document.getElementById('s-avgCircle').style.background = `conic-gradient(var(--primary) 0% ${avg * 5}%, #e2e8f0 ${avg * 5}%)`;
    }

    function renderStudentChart(student) {
      const ctx = document.getElementById('s-gradeChart').getContext('2d');
      if (chart) chart.destroy();
      chart = new Chart(ctx, {
        type: 'radar',
        data: {
          labels: data.lessons,
          datasets: [{ label: 'نمرات', data: data.lessons.map(l => student.grades[l] || 0), backgroundColor: 'rgba(30,64,175,0.2)', borderColor: 'rgba(30,64,175,1)' }]
        },
        options: { scales: { r: { min: 0, max: 20 } } }
      });
    }

    function renderStudentQR(student) {
      const div = document.getElementById('s-qrCode');
      div.innerHTML = '';
      new QRCode(div, { text: JSON.stringify({ id: student.id, name: student.name }), width: 130, height: 130 });
    }

    function printReport() {
      window.print();
    }

    function showTeacherPanel(teacher) {
      hideAll();
      document.getElementById('teacherPanel').classList.remove('d-none');
      document.getElementById('teacherName').textContent = teacher.name;

      const select = document.getElementById('teacherClass');
      select.innerHTML = '<option value="">کلاس را انتخاب کنید</option>';
      teacher.classes.forEach(cls => {
        select.innerHTML += `<option value="${cls}">${cls}</option>`;
      });
    }

    function loadClassStudents() {
      const cls = document.getElementById('teacherClass').value;
      if (!cls) return;
      const students = data.students.filter(s => s.class === cls);
      const list = document.getElementById('teacherStudents');
      list.innerHTML = '';
      students.forEach(s => {
        list.innerHTML += `
          <a href="#" class="list-group-item list-group-item-action" onclick="editTeacherGrade('${s.id}')">
            <strong>${s.name}</strong> — ${s.id}
          </a>`;
      });
    }

    let editingStudent = null;
    function editTeacherGrade(id) {
      editingStudent = data.students.find(s => s.id === id);
      document.getElementById('editStudentName').textContent = editingStudent.name;
      document.getElementById('teacherEdit').classList.remove('d-none');
      const container = document.getElementById('teacherGradeInputs');
      container.innerHTML = '';
      data.lessons.forEach(lesson => {
        const value = editingStudent.grades[lesson] || 0;
        container.innerHTML += `
          <div class="input-group mb-2">
            <span class="input-group-text">${lesson}</span>
            <input type="number" min="0" max="20" class="form-control" data-lesson="${lesson}" value="${value}">
          </div>`;
      });
    }

    function saveTeacherGrade() {
      if (!editingStudent) return;
      document.querySelectorAll('#teacherGradeInputs input').forEach(input => {
        const lesson = input.dataset.lesson;
        const grade = parseInt(input.value) || 0;
        if (grade >= 0 && grade <= 20) {
          editingStudent.grades[lesson] = grade;
        }
      });
      localStorage.setItem('schoolData_v4', JSON.stringify(data));
      showToast("نمره با موفقیت ثبت شد!");
      loadClassStudents();
    }

    function showAdminPanel() {
      hideAll();
      document.getElementById('adminPanel').classList.remove('d-none');
      renderAdminStudents();
      renderTeachers();
    }

    function renderAdminStudents() {
      const list = document.getElementById('adminStudentList');
      const search = document.getElementById('searchStudent').value.toLowerCase();
      list.innerHTML = '';
      data.students.filter(s => s.name.toLowerCase().includes(search) || s.id.includes(search)).forEach(s => {
        list.innerHTML += `
          <div class="list-group-item">
            <strong>${s.name}</strong> — ${s.id} — کلاس: ${s.class}
            <button class="btn btn-sm btn-danger float-start" onclick="deleteStudent('${s.id}')">حذف</button>
          </div>`;
      });
    }

    function addStudent() {
      const id = prompt("کد ملی:");
      const name = prompt("نام:");
      const password = prompt("رمز:");
      const cls = prompt("کلاس:");
      if (id && name && password && cls) {
        data.students.push({ id, name, password, class: cls, grades: {} });
        localStorage.setItem('schoolData_v4', JSON.stringify(data));
        renderAdminStudents();
      }
    }

    function deleteStudent(id) {
      if (confirm("حذف؟")) {
        data.students = data.students.filter(s => s.id !== id);
        localStorage.setItem('schoolData_v4', JSON.stringify(data));
        renderAdminStudents();
      }
    }

    function renderTeachers() {
      const list = document.getElementById('teacherList');
      list.innerHTML = '';
      data.teachers.forEach(t => {
        list.innerHTML += `
          <div class="list-group-item">
            <strong>${t.name}</strong> — ${t.subject} — کلاس‌ها: ${t.classes.join(', ')}
          </div>`;
      });
    }

    function addTeacher() {
      const id = prompt("کد پرسنلی:");
      const name = prompt("نام:");
      const password = prompt("رمز:");
      const subject = prompt("درس:");
      const classes = prompt("کلاس‌ها (با کاما):").split(',').map(c => c.trim());
      if (id && name && password && subject) {
        data.teachers.push({ id, name, password, subject, classes });
        localStorage.setItem('schoolData_v4', JSON.stringify(data));
        renderTeachers();
      }
    }

    function backupData() {
      const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = `backup-nemrat-${new Date().toISOString().slice(0,10)}.json`;
      a.click();
    }

    function restoreData(e) {
      const file = e.target.files[0];
      const reader = new FileReader();
      reader.onload = function() {
        try {
          data = JSON.parse(reader.result);
          localStorage.setItem('schoolData_v4', JSON.stringify(data));
          location.reload();
        } catch { alert("فایل نامعتبر!"); }
      };
      reader.readAsText(file);
    }

    function uploadLogo(e) {
      const file = e.target.files[0];
      const reader = new FileReader();
      reader.onload = function() {
        document.getElementById('schoolLogo').src = reader.result;
        localStorage.setItem('schoolLogo', reader.result);
      };
      reader.readAsDataURL(file);
    }

    // بارگذاری لوگو
    if (localStorage.getItem('schoolLogo')) {
      document.getElementById('schoolLogo').src = localStorage.getItem('schoolLogo');
    }

    function showToast(msg) {
      document.getElementById('toastBody').textContent = msg;
      new bootstrap.Toast(document.getElementById('toast')).show();
    }

    function logout() {
      hideAll();
      document.getElementById('loginForm').classList.remove('d-none');
      document.getElementById('username').value = '';
      document.getElementById('password').value = '';
      currentUser = null;
    }

    function hideAll() {
      ['loginForm', 'studentPanel', 'teacherPanel', 'adminPanel'].forEach(id => {
        document.getElementById(id).classList.add('d-none');
      });
    }

    function filterStudents() { renderAdminStudents(); }
  </script>
</body>
</html>
