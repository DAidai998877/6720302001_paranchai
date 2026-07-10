# 6720302001_paranchai
ช่วยคำนวนเกรตนักศึกษาสาขาออกแบบเทคโนดลยีดิจิทัล
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>DDT Credit Tracker</title>
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Sarabun:wght@400;500;700&display=swap" rel="stylesheet">
    
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

    <style>
        /* Custom Font Setup matching user requests */
        :root {
            --font-en: 'Inter', sans-serif;
            --font-th: 'Sarabun', sans-serif; /* TH Sarabun Alternative compatible with web standard rendering */
            
            /* Krungthai Bank Inspired Palette */
            --ktb-blue: #00A1E0;
            --ktb-navy: #005DAA;
            --ktb-light: #F4F9FD;
        }

        body {
            font-family: var(--font-th);
            background-color: #F8FAFC;
            -webkit-tap-highlight-color: transparent;
        }

        .font-en {
            font-family: var(--font-en);
        }

        /* Styling for Samsung screen optimization */
        .safe-bottom {
            padding-bottom: calc(env(safe-area-inset-bottom) + 16px);
        }
    </style>
</head>
<body class="text-slate-800 antialiased selection:bg-[#00A1E0]/20">

    <div id="auth-screen" class="min-h-screen flex flex-col justify-center items-center px-6 bg-gradient-to-b from-[#005DAA] to-[#00A1E0]">
        <div class="w-full max-w-sm bg-white rounded-3xl p-8 shadow-2xl text-center">
            <div class="w-16 h-16 bg-[#F4F9FD] text-[#005DAA] rounded-2xl flex items-center justify-center text-2xl mx-auto mb-4 shadow-sm">
                <i class="fa-solid fa-graduation-cap"></i>
            </div>
            <h1 class="text-2xl font-bold text-[#005DAA] mb-1">DDT Credit Tracker</h1>
            <p class="text-sm text-slate-400 font-en mb-8">Digital Design & Technology</p>
            
            <form id="login-form" class="space-y-4 text-left">
                <div>
                    <label class="text-xs font-semibold text-slate-500 mb-1 block">อีเมลนักศึกษา</label>
                    <input type="email" id="email" required class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:border-[#00A1E0] text-sm font-en" placeholder="student@university.ac.th">
                </div>
                <div>
                    <label class="text-xs font-semibold text-slate-500 mb-1 block">รหัสผ่าน</label>
                    <input type="password" id="password" required class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:border-[#00A1E0] text-sm font-en" placeholder="••••••••">
                </div>
                <button type="submit" class="w-full py-3 bg-[#005DAA] hover:bg-[#00A1E0] text-white font-medium rounded-xl shadow-lg transition-colors text-sm pt-2.5">
