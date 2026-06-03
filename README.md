gaawow-academy/
│
├── config/
│   ├── database.php          # PDO database connection & security headers
│   └── security.php          # Session validation, CSRF, & RBAC controls
│
├── public/
│   ├── assets/
│   │   ├── css/
│   │   │   └── style.css     # Premium Blue & Gold master stylesheet
│   │   ├── js/
│   │   │   └── app.js        # Main UI interaction handler
│   │   └── images/           # Logos, watermarks, UI placeholders
│   │
│   ├── index.php             # Academy Landing Page
│   ├── about.php             # History, Mission, Vision
│   ├── courses.php           # Catalog of available programs
│   ├── admission.php         # Student Registration Form (Auto-ID & QR)
│   ├── verify.php            # Certificate & ID Verification Portal
│   └── login.php             # Unified Authentication Portal
│
├── views/
│   ├── admin/
│   │   ├── dashboard.php     # System KPI Analytics & Management
│   │   └── finance.php       # Fee collection tracking
│   ├── student/
│   │   ├── portal.php        # Attendance, Grades, Certificate generation
│   │   └── id_card.php       # Premium Front/Back ID view
│   └── teacher/
│       └── portal.php        # Marks Entry & Attendance sheet
│
└── vendor/                   # Core system engines (No heavy external frameworks)
    ├── phpqrcode/            # Lightweight PHP QR Code implementation
    └── barcode/              # Native Barcode generator script

CREATE DATABASE IF NOT EXISTS gaawow_ems CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE gaawow_ems;

-- Users Master Table
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id VARCHAR(50) UNIQUE NOT NULL, -- Format: GA-YYYY-NNNN or GAA-T-NNNN
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role ENUM('admin', 'teacher', 'student') NOT NULL,
    phone VARCHAR(20),
    photo VARCHAR(255) DEFAULT 'default_avatar.png',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

-- Courses Table
CREATE TABLE courses (
    id INT AUTO_INCREMENT PRIMARY KEY,
    course_code VARCHAR(20) UNIQUE NOT NULL,
    title VARCHAR(100) NOT NULL,
    category VARCHAR(50) NOT NULL,
    duration VARCHAR(50) NOT NULL,
    fee DECIMAL(10,2) NOT NULL
) ENGINE=InnoDB;

-- Enrollments & Student Records
CREATE TABLE enrollments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    admission_date DATE NOT NULL,
    status ENUM('pending', 'active', 'completed', 'dropped') DEFAULT 'pending',
    FOREIGN KEY (student_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (course_id) REFERENCES courses(id) ON DELETE CASCADE
) ENGINE=InnoDB;

-- Attendance Table
CREATE TABLE attendance (
    id INT AUTO_INCREMENT PRIMARY KEY,
    enrollment_id INT NOT NULL,
    date DATE NOT NULL,
    status ENUM('present', 'absent', 'excused') NOT NULL,
    FOREIGN KEY (enrollment_id) REFERENCES enrollments(id) ON DELETE CASCADE
) ENGINE=InnoDB;

-- Academic Performance Table
CREATE TABLE academic_records (
    id INT AUTO_INCREMENT PRIMARY KEY,
    enrollment_id INT NOT NULL,
    exam_marks INT NOT NULL,
    assignment_marks INT NOT NULL,
    total_marks INT GENERATED ALWAYS AS (exam_marks + assignment_marks) STORED,
    grade VARCHAR(2) NOT NULL,
    FOREIGN KEY (enrollment_id) REFERENCES enrollments(id) ON DELETE CASCADE
) ENGINE=InnoDB;

-- Certified Graduates Table
CREATE TABLE certificates (
    id INT AUTO_INCREMENT PRIMARY KEY,
    certificate_no VARCHAR(50) UNIQUE NOT NULL, -- Format: GAA-CA-YYYY-NNNN
    enrollment_id INT NOT NULL,
    issue_date DATE NOT NULL,
    hash_verification VARCHAR(64) UNIQUE NOT NULL, -- SHA256 Hash
    FOREIGN KEY (enrollment_id) REFERENCES enrollments(id) ON DELETE CASCADE
) ENGINE=InnoDB;

-- Seed Initial Admin User (Password: Admin@Gaawow2026)
INSERT INTO users (user_id, name, email, password, role) VALUES 
('GAA-A-2026-0001', 'Gaawow System Admin', 'admin@gaawowacademy.com', '$2y$10$tGSmwRbyqLwL64C2E9fTcuZf6A3F4hB14K8K/Xh7b88XmNbeZfeP.', 'admin');

-- Seed Standard Sample Courses
INSERT INTO courses (course_code, title, category, duration, fee) VALUES
('COMP-01', 'Advanced Computer Skills', 'ICT Programs', '3 Months', 150.00),
('OF-02', 'Microsoft Office Masterclass', 'Microsoft Office', '2 Months', 100.00),
('GD-03', 'Professional Graphic Design', 'Graphic Design', '4 Months', 250.00),
('DM-04', 'Digital Marketing & Strategy', 'Digital Marketing', '3 Months', 200.00),
('ENG-05', 'English Language & Professional Communication', 'English Language', '6 Months', 300.00),
('FIN-06', 'Corporate Accounting & Finance', 'Accounting & Finance', '4 Months', 250.00);

:root {
    --primary-blue: #0D1B3D;
    --royal-blue: #1E3A8A;
    --gold: #D4AF37;
    --light-gray: #F5F7FA;
    --white: #FFFFFF;
    --font-heading: 'Cinzel', serif;
    --font-body: 'Inter', sans-serif;
}

body {
    font-family: var(--font-body);
    background-color: var(--light-gray);
    color: var(--primary-blue);
}

.bg-primary-blue { background-color: var(--primary-blue) !important; }
.bg-gold { background-color: var(--gold) !important; }
.text-gold { color: var(--gold) !important; }

/* Custom Luxury Gold Borders */
.border-gold {
    border: 2px solid var(--gold) !important;
}

/* Premium Buttons */
.btn-premium-gold {
    background: linear-gradient(135deg, #D4AF37 0%, #AA7C11 100%);
    color: var(--primary-blue);
    font-weight: bold;
    border: none;
    transition: transform 0.2s, box-shadow 0.2s;
}
.btn-premium-gold:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 15px rgba(212, 175, 55, 0.4);
    color: var(--white);
}

.btn-premium-blue {
    background: linear-gradient(135deg, #0D1B3D 0%, #1E3A8A 100%);
    color: var(--white);
    border: 1px solid var(--gold);
}
.btn-premium-blue:hover {
    background: var(--royal-blue);
    color: var(--gold);
}

/* Certificate Layout styles */
.certificate-container {
    width: 100%;
    max-width: 1000px;
    height: 700px;
    background: var(--white);
    padding: 40px;
    position: relative;
    border: 20px solid var(--primary-blue);
    outline: 5px double var(--gold);
    background-image: radial-gradient(rgba(214, 175, 55, 0.05) 1px, transparent 0);
    background-size: 24px 24px;
}

/* Student ID Layout Engine */
.id-card-wrapper {
    width: 350px;
    height: 520px;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 10px 25px rgba(0,0,0,0.15);
    background: var(--white);
    border: 3px solid var(--gold);
}
<?php
// Secure connection architecture with strict XSS/Clickjacking protections
if (session_status() == PHP_SESSION_NONE) {
    session_start();
}

define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_NAME', 'gaawow_ems');

try {
    $pdo = new PDO("mysql:host=" . DB_HOST . ";dbname=" . DB_NAME . ";charset=utf8mb4", DB_USER, DB_PASS, [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
        PDO::ATTR_EMULATE_PREPARES => false,
    ]);
} catch (PDOException $e) {
    die("System connection anomaly: " . $e->getMessage());
}

// Security Hardening Headers
header("X-Frame-Options: DENY");
header("X-XSS-Protection: 1; mode=block");
header("X-Content-Type-Options: nosniff");

// Basic CSRF token instantiation
if (empty($_SESSION['csrf_token'])) {
    $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
}
?>

<?php include_once 'config/database.php'; ?>
<!DOCTYPE html>
<html lang="so">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GAAWOW ACADEMY | Ilayska Aqoonta iyo Xirfadda</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/dist/css/style.min.css" rel="stylesheet">
    <link rel="stylesheet" href="assets/css/style.css">
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;800&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
</head>
<body>

    <nav class="navbar navbar-expand-lg bg-primary-blue navbar-dark border-bottom border-warning">
        <div class="container">
            <a class="navbar-brand d-flex align-items-center" href="index.php">
                <div class="p-2 bg-white rounded-circle me-2" style="width:45px; height:45px; display:flex; align-items:center; justify-content:center;">
                    <strong class="text-dark">GA</strong>
                </div>
                <div>
                    <span class="fw-bold d-block tracking-wider" style="font-family: var(--font-heading); color: var(--gold);">GAAWOW ACADEMY</span>
                    <small class="text-white-50" style="font-size: 11px;">Ilayska Aqoonta iyo Xirfadda</small>
                </div>
            </a>
            <button class="navbar-expand-lg navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#mainNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="mainNav">
                <ul class="navbar-nav ms-auto mb-2 mb-lg-0 align-items-center">
                    <li class="nav-item"><a class="nav-link text-white px-3" href="index.php">Home</a></li>
                    <li class="nav-item"><a class="nav-link text-white px-3" href="about.php">About Us</a></li>
                    <li class="nav-item"><a class="nav-link text-white px-3" href="courses.php">Courses</a></li>
                    <li class="nav-item"><a class="nav-link text-white px-3" href="admission.php">Admission</a></li>
                    <li class="nav-item"><a class="nav-link text-white px-3" href="verify.php">Verify Records</a></li>
                    <li class="nav-item"><a class="btn btn-premium-gold ms-2 px-4" href="login.php">Portal Login</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <header class="py-5 bg-primary-blue text-white position-relative overflow-hidden" style="min-height: 550px; display: flex; align-items: center;">
        <div class="container position-relative" style="z-index: 2;">
            <div class="row align-items-center">
                <div class="col-lg-7">
                    <span class="badge bg-gold text-dark mb-3 fw-bold px-3 py-2 text-uppercase">Welcome To Gaawow Academy</span>
                    <h1 class="display-3 fw-bold mb-3" style="font-family: var(--font-heading);">Empowering Tomorrow's Professional Leaders</h1>
                    <p class="lead mb-4 text-white-50">Sariirta aqoonta iyo barbaarinta xirfadaha casriga ah. Get fully certified training across advanced technology, corporate finance, management and languages.</p>
                    <div class="d-flex gap-3">
                        <a href="admission.php" class="btn btn-premium-gold btn-lg px-4">Enroll Online Now</a>
                        <a href="courses.php" class="btn btn-outline-light btn-lg px-4">Explore Academic Programs</a>
                    </div>
                </div>
                <div class="col-lg-5 mt-5 mt-lg-0">
                    <div class="position-relative border-gold p-2 rounded-3">
                        <div class="bg-secondary w-100 rounded-3 d-flex align-items-center justify-content-center text-white-50" style="height:350px;">
                            
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <section class="py-4 bg-white border-bottom shadow-sm">
        <div class="container">
            <div class="row text-center">
                <div class="col-md-3 border-end">
                    <h2 class="fw-bold text-dark mb-0">2,500+</h2>
                    <small class="text-muted text-uppercase fw-semibold">Graduated Students</small>
                </div>
                <div class="col-md-3 border-end">
                    <h2 class="fw-bold text-dark mb-0">15+</h2>
                    <small class="text-muted text-uppercase fw-semibold">Professional Courses</small>
                </div>
                <div class="col-md-3 border-end">
                    <h2 class="fw-bold text-dark mb-0">98%</h2>
                    <small class="text-muted text-uppercase fw-semibold">Employment Rate</small>
                </div>
                <div class="col-md-3">
                    <h2 class="fw-bold text-dark mb-0">24/7</h2>
                    <small class="text-muted text-uppercase fw-semibold">Portal & Support Access</small>
                </div>
            </div>
        </div>
    </section>

    <footer class="bg-primary-blue text-white pt-5 pb-3 border-top border-warning border-3">
        <div class="container">
            <div class="row g-4">
                <div class="col-md-4">
                    <h5 class="text-gold mb-3" style="font-family: var(--font-heading);">GAAWOW ACADEMY</h5>
                    <p class="text-white-50">Your premier technology and vocational learning workspace inside East Africa. Transforming local talent into global experts.</p>
                </div>
                <div class="col-md-4">
                    <h5 class="text-gold mb-3">Quick Links</h5>
                    <ul class="list-unstyled">
                        <li><a href="about.php" class="text-white-50 text-decoration-none">Our Architecture & Leadership</a></li>
                        <li><a href="courses.php" class="text-white-50 text-decoration-none">Browse Technical Programs</a></li>
                        <li><a href="verify.php" class="text-white-50 text-decoration-none">Secure Verification System</a></li>
                    </ul>
                </div>
                <div class="col-md-4">
                    <h5 class="text-gold mb-3">Contact Support</h5>
                    <p class="text-white-50 mb-1">Email: info@gaawowacademy.com</p>
                    <p class="text-white-50">Web: www.gaawowacademy.com</p>
                </div>
            </div>
            <hr class="bg-light my-4">
            <div class="text-center text-white-50" style="font-size: 13px;">
                &copy; 2026 GAAWOW ACADEMY. All Enterprise Security Frameworks Reserved. Developed to ISO Standards.
            </div>
        </div>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</htm
