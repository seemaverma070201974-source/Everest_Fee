<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FeeTrack Pro - Fee Collection and Management System</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #4361ee;
            --secondary: #3f37c9;
            --accent: #4cc9f0;
            --light: #f8f9fa;
            --dark: #212529;
            --success: #4caf50;
            --warning: #ff9800;
            --danger: #f44336;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f5f7fb;
        }
        
        .gradient-bg {
            background: linear-gradient(135deg, #4361ee 0%, #3a0ca3 100%);
        }
        
        .card-shadow {
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
        }
        
        .card-hover {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
        }
        
        .sidebar-item {
            transition: all 0.3s ease;
        }
        
        .sidebar-item:hover {
            background-color: rgba(67, 97, 238, 0.1);
            border-left: 4px solid var(--primary);
            padding-left: 15px;
        }
        
        .active-nav {
            background-color: rgba(67, 97, 238, 0.1);
            border-left: 4px solid var(--primary);
        }
        
        .status-badge {
            padding: 3px 10px;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 600;
        }
        
        .status-paid {
            background-color: rgba(76, 175, 80, 0.1);
            color: var(--success);
        }
        
        .status-pending {
            background-color: rgba(255, 152, 0, 0.1);
            color: var(--warning);
        }
        
        .status-overdue {
            background-color: rgba(244, 67, 54, 0.1);
            color: var(--danger);
        }
        
        .chart-container {
            height: 300px;
            position: relative;
        }
        
        .dashboard-card {
            border-radius: 16px;
            background: white;
            padding: 24px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
            transition: all 0.3s ease;
        }
        
        .dashboard-card:hover {
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
            transform: translateY(-5px);
        }
        
        .form-input {
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            padding: 10px 14px;
            width: 100%;
            transition: border-color 0.3s ease;
        }
        
        .form-input:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(67, 97, 238, 0.1);
        }
        
        .btn-primary {
            background: linear-gradient(to right, var(--primary), var(--secondary));
            transition: all 0.3s ease;
        }
        
        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px -5px rgba(67, 97, 238, 0.4);
        }
        
        .table-hover tbody tr:hover {
            background-color: rgba(67, 97, 238, 0.05);
            cursor: pointer;
        }
        
        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 16px 24px;
            border-radius: 8px;
            color: white;
            font-weight: 500;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
            transform: translateX(120%);
            transition: transform 0.5s ease;
            z-index: 1000;
        }
        
        .notification.show {
            transform: translateX(0);
        }
        
        .skeleton {
            background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
            background-size: 200% 100%;
            animation: loading 1.5s infinite;
        }
        
        @keyframes loading {
            0% {
                background-position: 200% 0;
            }
            100% {
                background-position: -200% 0;
            }
        }
        
        .fade-in {
            animation: fadeIn 0.5s ease-in;
        }
        
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
    </style>
</head>
<body>
    <!-- Notification -->
    <div id="notification" class="notification">
        <span id="notificationMessage"></span>
    </div>

    <!-- Main App Container -->
    <div class="flex h-screen overflow-hidden">
        <!-- Sidebar -->
        <div class="w-64 bg-white shadow-md">
            <div class="p-5 border-b">
                <div class="flex items-center space-x-2">
                    <div class="w-10 h-10 rounded-full gradient-bg flex items-center justify-center">
                        <i class="fas fa-graduation-cap text-white text-xl"></i>
                    </div>
                    <span class="text-xl font-bold text-gray-800">FeeTrack Pro</span>
                </div>
            </div>
            <nav class="mt-5 px-2">
                <a href="#" class="sidebar-item active-nav flex items-center space-x-3 p-3 text-gray-700" data-page="dashboard">
                    <i class="fas fa-home w-6"></i>
                    <span>Dashboard</span>
                </a>
                <a href="#" class="sidebar-item flex items-center space-x-3 p-3 text-gray-700" data-page="students">
                    <i class="fas fa-user-graduate w-6"></i>
                    <span>Students</span>
                </a>
                <a href="#" class="sidebar-item flex items-center space-x-3 p-3 text-gray-700" data-page="payments">
                    <i class="fas fa-hand-holding-usd w-6"></i>
                    <span>Payments</span>
                </a>
                <a href="#" class="sidebar-item flex items-center space-x-3 p-3 text-gray-700" data-page="fees">
                    <i class="fas fa-file-invoice-dollar w-6"></i>
                    <span>Fee Structure</span>
                </a>
                <a href="#" class="sidebar-item flex items-center space-x-3 p-3 text-gray-700" data-page="reports">
                    <i class="fas fa-chart-bar w-6"></i>
                    <span>Reports</span>
                </a>
                <a href="#" class="sidebar-item flex items-center space-x-3 p-3 text-gray-700" data-page="calendar">
                    <i class="fas fa-calendar-alt w-6"></i>
                    <span>Payment Calendar</span>
                </a>
                <a href="#" class="sidebar-item flex items-center space-x-3 p-3 text-gray-700" data-page="settings">
                    <i class="fas fa-cog w-6"></i>
                    <span>Settings</span>
                </a>
            </nav>
        </div>

        <!-- Main Content -->
        <div class="flex-1 flex flex-col overflow-hidden">
            <!-- Header -->
            <header class="bg-white shadow-sm">
                <div class="flex justify-between items-center p-4">
                    <h1 class="text-2xl font-bold text-gray-800" id="pageTitle">Dashboard</h1>
                    <div class="flex items-center space-x-4">
                        <button class="relative p-2 text-gray-600 hover:text-gray-900 transition-colors">
                            <i class="fas fa-bell text-xl"></i>
                            <span class="absolute top-1 right-1 w-2 h-2 bg-red-500 rounded-full"></span>
                        </button>
                        <div class="flex items-center space-x-3">
                            <img src="https://picsum.photos/seed/user123/40/40" alt="User" class="w-10 h-10 rounded-full">
                            <div>
                                <p class="font-medium text-gray-800">Admin User</p>
                                <p class="text-sm text-gray-500">Administrator</p>
                            </div>
                        </div>
                    </div>
                </div>
            </header>

            <!-- Page Content -->
            <main class="flex-1 overflow-y-auto p-6 bg-gray-50">
                <!-- Dashboard Page -->
                <div id="dashboardPage" class="page-content fade-in">
                    <!-- Stats Cards -->
                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
                        <div class="dashboard-card">
                            <div class="flex justify-between items-start">
                                <div>
                                    <p class="text-gray-500">Total Students</p>
                                    <p class="text-3xl font-bold text-gray-800 mt-2">1,246</p>
                                    <p class="text-sm text-green-500 mt-1">
                                        <i class="fas fa-arrow-up"></i> 12% from last month
                                    </p>
                                </div>
                                <div class="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center">
                                    <i class="fas fa-user-graduate text-blue-500 text-xl"></i>
                                </div>
                            </div>
                        </div>
                        
                        <div class="dashboard-card">
                            <div class="flex justify-between items-start">
                                <div>
                                    <p class="text-gray-500">Total Revenue</p>
                                    <p class="text-3xl font-bold text-gray-800 mt-2">$124,580</p>
                                    <p class="text-sm text-green-500 mt-1">
                                        <i class="fas fa-arrow-up"></i> 18% from last month
                                    </p>
                                </div>
                                <div class="w-12 h-12 bg-green-100 rounded-full flex items-center justify-center">
                                    <i class="fas fa-dollar-sign text-green-500 text-xl"></i>
                                </div>
                            </div>
                        </div>
                        
                        <div class="dashboard-card">
                            <div class="flex justify-between items-start">
                                <div>
                                    <p class="text-gray-500">Pending Fees</p>
                                    <p class="text-3xl font-bold text-gray-800 mt-2">$32,450</p>
                                    <p class="text-sm text-red-500 mt-1">
                                        <i class="fas fa-arrow-up"></i> 5% from last month
                                    </p>
                                </div>
                                <div class="w-12 h-12 bg-orange-100 rounded-full flex items-center justify-center">
                                    <i class="fas fa-clock text-orange-500 text-xl"></i>
                                </div>
                            </div>
                        </div>
                        
                        <div class="dashboard-card">
                            <div class="flex justify-between items-start">
                                <div>
                                    <p class="text-gray-500">Payment Success Rate</p>
                                    <p class="text-3xl font-bold text-gray-800 mt-2">92%</p>
                                    <p class="text-sm text-green-500 mt-1">
                                        <i class="fas fa-arrow-up"></i> 3% from last month
                                    </p>
                                </div>
                                <div class="w-12 h-12 bg-purple-100 rounded-full flex items-center justify-center">
                                    <i class="fas fa-chart-line text-purple-500 text-xl"></i>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Charts Row -->
                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8">
                        <div class="dashboard-card">
                            <h3 class="text-lg font-semibold text-gray-800 mb-4">Payment Trends</h3>
                            <div class="chart-container">
                                <canvas id="paymentTrendsChart"></canvas>
                            </div>
                        </div>
                        
                        <div class="dashboard-card">
                            <h3 class="text-lg font-semibold text-gray-800 mb-4">Fee Status Distribution</h3>
                            <div class="chart-container">
                                <canvas id="feeStatusChart"></canvas>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Recent Payments -->
                    <div class="dashboard-card">
                        <div class="flex justify-between items-center mb-6">
                            <h3 class="text-lg font-semibold text-gray-800">Recent Payments</h3>
                            <a href="#" class="text-primary hover:text-secondary transition-colors">View All</a>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="table-hover w-full">
                                <thead>
                                    <tr class="text-left text-gray-500 border-b">
                                        <th class="pb-3">Student Name</th>
                                        <th class="pb-3">Class</th>
                                        <th class="pb-3">Amount</th>
                                        <th class="pb-3">Payment Date</th>
                                        <th class="pb-3">Status</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr class="border-b">
                                        <td class="py-4">
                                            <div class="flex items-center">
                                                <img src="https://picsum.photos/seed/student1/40/40" alt="Student" class="w-10 h-10 rounded-full mr-3">
                                                <span>Alex Johnson</span>
                                            </div>
                                        </td>
                                        <td class="py-4">10A</td>
                                        <td class="py-4">$450.00</td>
                                        <td class="py-4">May 15, 2023</td>
                                        <td class="py-4">
                                            <span class="status-badge status-paid">Paid</span>
                                        </td>
                                    </tr>
                                    <tr class="border-b">
                                        <td class="py-4">
                                            <div class="flex items-center">
                                                <img src="https://picsum.photos/seed/student2/40/40" alt="Student" class="w-10 h-10 rounded-full mr-3">
                                                <span>Sarah Miller</span>
                                            </div>
                                        </td>
                                        <td class="py-4">9B</td>
                                        <td class="py-4">$380.00</td>
                                        <td class="py-4">May 14, 2023</td>
                                        <td class="py-4">
                                            <span class="status-badge status-paid">Paid</span>
                                        </td>
                                    </tr>
                                    <tr class="border-b">
                                        <td class="py-4">
                                            <div class="flex items-center">
                                                <img src="https://picsum.photos/seed/student3/40/40" alt="Student" class="w-10 h-10 rounded-full mr-3">
                                                <span>Michael Chen</span>
                                            </div>
                                        </td>
                                        <td class="py-4">11C</td>
                                        <td class="py-4">$520.00</td>
                                        <td class="py-4">May 14, 2023</td>
                                        <td class="py-4">
                                            <span class="status-badge status-pending">Pending</span>
                                        </td>
                                    </tr>
                                    <tr class="border-b">
                                        <td class="py-4">
                                            <div class="flex items-center">
                                                <img src="https://picsum.photos/seed/student4/40/40" alt="Student" class="w-10 h-10 rounded-full mr-3">
                                                <span>Emily Davis</span>
                                            </div>
                                        </td>
                                        <td class="py-4">8A</td>
                                        <td class="py-4">$420.00</td>
                                        <td class="py-4">May 13, 2023</td>
                                        <td class="py-4">
                                            <span class="status-badge status-overdue">Overdue</span>
                                        </td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
                
                <!-- Students Page -->
                <div id="studentsPage" class="page-content hidden fade-in">
                    <div class="bg-white rounded-lg shadow-md p-6 mb-6">
                        <div class="flex flex-col md:flex-row justify-between items-start md:items-center mb-6">
                            <h2 class="text-xl font-bold text-gray-800 mb-4 md:mb-0">Student Management</h2>
                            <button class="btn-primary px-4 py-2 rounded-lg text-white font-medium flex items-center">
                                <i class="fas fa-plus mr-2"></i> Add New Student
                            </button>
                        </div>
                        
                        <!-- Search and Filters -->
                        <div class="grid grid-cols-1 md:grid-cols-4 gap-4 mb-6">
                            <div class="md:col-span-2">
                                <div class="relative">
                                    <i class="fas fa-search absolute left-3 top-3 text-gray-400"></i>
                                    <input type="text" placeholder="Search by name, ID, or class..." class="form-input pl-10">
                                </div>
                            </div>
                            <select class="form-input">
                                <option>All Classes</option>
                                <option>10A</option>
                                <option>10B</option>
                                <option>11A</option>
                                <option>11B</option>
                            </select>
                            <select class="form-input">
                                <option>All Statuses</option>
                                <option>Active</option>
                                <option>Inactive</option>
                            </select>
                        </div>
                        
                        <!-- Students Table -->
                        <div class="overflow-x-auto">
                            <table class="table-hover w-full">
                                <thead>
                                    <tr class="text-left text-gray-500 border-b">
                                        <th class="pb-3">Photo</th>
                                        <th class="pb-3">Student Name</th>
                                        <th class="pb-3">Student ID</th>
                                        <th class="pb-3">Class</th>
                                        <th class="pb-3">Parent/Guardian</th>
                                        <th class="pb-3">Contact</th>
                                        <th class="pb-3">Status</th>
                                        <th class="pb-3">Actions</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr class="border-b">
                                        <td class="py-4">
                                            <img src="https://picsum.photos/seed/student5/40/40" alt="Student" class="w-10 h-10 rounded-full">
                                        </td>
                                        <td class="py-4">Alex Johnson</td>
                                        <td class="py-4">STU001</td>
                                        <td class="py-4">10A</td>
                                        <td class="py-4">John Johnson</td>
                                        <td class="py-4">john@example.com</td>
                                        <td class="py-4">
                                            <span class="status-badge status-paid">Active</span>
                                        </td>
                                        <td class="py-4">
                                            <div class="flex space-x-2">
                                                <button class="text-blue-500 hover:text-blue-700 transition-colors">
                                                    <i class="fas fa-edit"></i>
                                                </button>
                                                <button class="text-red-500 hover:text-red-700 transition-colors">
                                                    <i class="fas fa-trash-alt"></i>
                                                </button>
                                            </div>
                                        </td>
                                    </tr>
                                    <tr class="border-b">
                                        <td class="py-4">
                                            <img src="https://picsum.photos/seed/student6/40/40" alt="Student" class="w-10 h-10 rounded-full">
                                        </td>
                                        <td class="py-4">Sarah Miller</td>
                                        <td class="py-4">STU002</td>
                                        <td class="py-4">9B</td>
                                        <td class="py-4">Lisa Miller</td>
                                        <td class="py-4">lisa@example.com</td>
                                        <td class="py-4">
                                            <span class="status-badge status-paid">Active</span>
                                        </td>
                                        <td class="py-4">
                                            <div class="flex space-x-2">
                                                <button class="text-blue-500 hover:text-blue-700 transition-colors">
                                                    <i class="fas fa-edit"></i>
                                                </button>
                                                <button class="text-red-500 hover:text-red-700 transition-colors">
                                                    <i class="fas fa-trash-alt"></i>
                                                </button>
                                            </div>
                                        </td>
                                    </tr>
                                    <tr class="border-b">
                                        <td class="py-4">
                                            <img src="https://picsum.photos/seed/student7/40/40" alt="Student" class="w-10 h-10 rounded-full">
                                        </td>
                                        <td class="py-4">Michael Chen</td>
                                        <td class="py-4">STU003</td>
                                        <td class="py-4">11C</td>
                                        <td class="py-4">Robert Chen</td>
                                        <td class="py-4">robert@example.com</td>
                                        <td class="py-4">
                                            <span class="status-badge status-pending">Active</span>
                                        </td>
                                        <td class="py-4">
                                            <div class="flex space-x-2">
                                                <button class="text-blue-500 hover:text-blue-700 transition-colors">
                                                    <i class="fas fa-edit"></i>
                                                </button>
                                                <button class="text-red-500 hover:text-red-700 transition-colors">
                                                    <i class="fas fa-trash-alt"></i>
                                                </button>
                                            </div>
                                        </td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                        
                        <!-- Pagination -->
                        <div class="flex justify-end mt-6">
                            <nav class="flex items-center space-x-2">
                                <button class="px-3 py-1 rounded-md border border-gray-300 text-gray-700 hover:bg-gray-50 transition-colors">
                                    <i class="fas fa-chevron-left"></i>
                                </button>
                                <button class="px-3 py-1 rounded-md bg-primary text-white">1</button>
                                <button class="px-3 py-1 rounded-md border border-gray-300 text-gray-700 hover:bg-gray-50 transition-colors">2</button>
                                <button class="px-3 py-1 rounded-md border border-gray-300 text-gray-700 hover:bg-gray-50 transition-colors">3</button>
                                <button class="px-3 py-1 rounded-md border border-gray-300 text-gray-700 hover:bg-gray-50 transition-colors">
                                    <i class="fas fa-chevron-right"></i>
                                </button>
                            </nav>
                        </div>
                    </div>
                </div>
                
                <!-- Payments Page -->
                <div id="paymentsPage" class="page-content hidden fade-in">
                    <div class="bg-white rounded-lg shadow-md p-6 mb-6">
                        <div class="flex flex-col md:flex-row justify-between items-start md:items-center mb-6">
                            <h2 class="text-xl font-bold text-gray-800 mb-4 md:mb-0">Payment Management</h2>
                            <button class="btn-primary px-4 py-2 rounded-lg text-white font-medium flex items-center">
                                <i class="fas fa-plus mr-2"></i> Record New Payment
                            </button>
                        </div>
                        
                        <!-- Payment Form -->
                        <div class="bg-gray-50 p-6 rounded-lg mb-8">
                            <h3 class="text-lg font-semibold text-gray-800 mb-4">Record Payment</h3>
                            <form>
                                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                    <div>
                                        <label class="block text-gray-700 font-medium mb-2">Select Student</label>
                                        <select class="form-input">
                                            <option value="">Choose a student...</option>
                                            <option value="1">Alex Johnson - 10A</option>
                                            <option value="2">Sarah Miller - 9B</option>
                                            <option value="3">Michael Chen - 11C</option>
                                        </select>
                                    </div>
                                    <div>
                                        <label class="block text-gray-700 font-medium mb-2">Payment Method</label>
                                        <select class="form-input">
                                            <option value="">Select payment method</option>
                                            <option value="cash">Cash</option>
                                            <option value="bank">Bank Transfer</option>
                                            <option value="card">Credit/Debit Card</option>
                                            <option value="online">Online Payment</option>
                                        </select>
                                    </div>
                                    <div>
                                        <label class="block text-gray-700 font-medium mb-2">Amount Paid</label>
                                        <div class="relative">
                                            <span class="absolute left-3 top-3 text-gray-500">$</span>
                                            <input type="number" placeholder="0.00" class="form-input pl-8">
                                        </div>
                                    </div>
                                    <div>
                                        <label class="block text-gray-700 font-medium mb-2">Payment Date</label>
                                        <input type="date" class="form-input">
                                    </div>
                                    <div class="md:col-span-2">
                                        <label class="block text-gray-700 font-medium mb-2">Notes (Optional)</label>
                                        <textarea placeholder="Add any additional notes..." class="form-input h-24"></textarea>
                                    </div>
                                </div>
                                <div class="mt-6 flex justify-end">
                                    <button type="submit" class="btn-primary px-6 py-2 rounded-lg text-white font-medium">
                                        Save Payment
                                    </button>
                                </div>
                            </form>
                        </div>
                        
                        <!-- Payments Table -->
                        <div class="overflow-x-auto">
                            <table class="table-hover w-full">
                                <thead>
                                    <tr class="text-left text-gray-500 border-b">
                                        <th class="pb-3">Payment ID</th>
                                        <th class="pb-3">Student</th>
                                        <th class="pb-3">Amount</th>
                                        <th class="pb-3">Payment Method</th>
                                        <th class="pb-3">Date</th>
                                        <th class="pb-3">Status</th>
                                        <th class="pb-3">Actions</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr class="border-b">
                                        <td class="py-4">PAY001</td>
                                        <td class="py-4">Alex Johnson</td>
                                        <td class="py-4">$450.00</td>
                                        <td class="py-4">
                                            <span class="status-badge status-paid">Bank Transfer</span>
                                        </td>
                                        <td class="py-4">May 15, 2023</td>
                                        <td class="py-4">
                                            <span class="status-badge status-paid">Completed</span>
                                        </td>
                                        <td class="py-4">
                                            <div class="flex space-x-2">
                                                <button class="text-blue-500 hover:text-blue-700 transition-colors">
                                                    <i class="fas fa-receipt"></i>
                                                </button>
                                                <button class="text-red-500 hover:text-red-700 transition-colors">
                                                    <i class="fas fa-trash-alt"></i>
                                                </button>
                                            </div>
                                        </td>
                                    </tr>
                                    <tr class="border-b">
                                        <td class="py-4">PAY002</td>
                                        <td class="py-4">Sarah Miller</td>
                                        <td class="py-4">$380.00</td>
                                        <td class="py-4">
                                            <span class="status-badge status-pending">Credit Card</span>
                                        </td>
                                        <td class="py-4">May 14, 2023</td>
                                        <td class="py-4">
                                            <span class="status-badge status-pending">Processing</span>
                                        </td>
                                        <td class="py-4">
                                            <div class="flex space-x-2">
                                                <button class="text-blue-500 hover:text-blue-700 transition-colors">
                                                    <i class="fas fa-receipt"></i>
                                                </button>
                                                <button class="text-red-500 hover:text-red-700 transition-colors">
                                                    <i class="fas fa-trash-alt"></i>
                                                </button>
                                            </div>
                                        </td>
                                    </tr>
                                    <tr class="border-b">
                                        <td class="py-4">PAY003</td>
                                        <td class="py-4">Michael Chen</td>
                                        <td class="py-4">$520.00</td>
                                        <td class="py-4">
                                            <span class="status-badge status-overdue">Online Payment</span>
                                        </td>
                                        <td class="py-4">May 10, 2023</td>
                                        <td class="py-4">
                                            <span class="status-badge status-overdue">Failed</span>
                                        </td>
                                        <td class="py-4">
                                            <div class="flex space-x-2">
                                                <button class="text-blue-500 hover:text-blue-700 transition-colors">
                                                    <i class="fas fa-receipt"></i>
                                                </button>
                                                <button class="text-red-500 hover:text-red-700 transition-colors">
                                                    <i class="fas fa-trash-alt"></i>
                                                </button>
                                            </div>
                                        </td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
                
                <!-- Reports Page -->
                <div id="reportsPage" class="page-content hidden fade-in">
                    <div class="bg-white rounded-lg shadow-md p-6 mb-6">
                        <h2 class="text-xl font-bold text-gray-800 mb-6">Financial Reports</h2>
                        
                        <!-- Report Filters -->
                        <div class="grid grid-cols-1 md:grid-cols-4 gap-4 mb-8">
                            <div>
                                <label class="block text-gray-700 font-medium mb-2">Date Range</label>
                                <select class="form-input">
                                    <option>This Month</option>
                                    <option>Last Month</option>
                                    <option>This Quarter</option>
                                    <option>This Year</option>
                                    <option>Custom Range</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-gray-700 font-medium mb-2">Class</label>
                                <select class="form-input">
                                    <option>All Classes</option>
                                    <option>10A</option>
                                    <option>10B</option>
                                    <option>11A</option>
                                    <option>11B</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-gray-700 font-medium mb-2">Report Type</label>
                                <select class="form-input">
                                    <option>Payment Summary</option>
                                    <option>Outstanding Fees</option>
                                    <option>Monthly Revenue</option>
                                    <option>Student-wise Payments</option>
                                </select>
                            </div>
                            <div class="flex items-end">
                                <button class="btn-primary px-4 py-2 rounded-lg text-white font-medium w-full">
                                    Generate Report
                                </button>
                            </div>
                        </div>
                        
                        <!-- Charts Row -->
                        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8">
                            <div class="dashboard-card">
                                <h3 class="text-lg font-semibold text-gray-800 mb-4">Monthly Revenue</h3>
                                <div class="chart-container">
                                    <canvas id="monthlyRevenueChart"></canvas>
                                </div>
                            </div>
                            
                            <div class="dashboard-card">
                                <h3 class="text-lg font-semibold text-gray-800 mb-4">Payment Methods</h3>
                                <div class="chart-container">
                                    <canvas id="paymentMethodsChart"></canvas>
                                </div>
                            </div>
                        </div>
                        
                        <!-- Summary Cards -->
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                            <div class="dashboard-card">
                                <div class="flex justify-between items-center">
                                    <div>
                                        <p class="text-gray-500">Total Revenue</p>
                                        <p class="text-2xl font-bold text-gray-800 mt-2">$124,580</p>
                                    </div>
                                    <div class="w-16 h-16 rounded-full bg-blue-100 flex items-center justify-center">
                                        <i class="fas fa-dollar-sign text-blue-500 text-2xl"></i>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="dashboard-card">
                                <div class="flex justify-between items-center">
                                    <div>
                                        <p class="text-gray-500">Outstanding Fees</p>
                                        <p class="text-2xl font-bold text-gray-800 mt-2">$32,450</p>
                                    </div>
                                    <div class="w-16 h-16 rounded-full bg-orange-100 flex items-center justify-center">
                                        <i class="fas fa-exclamation-triangle text-orange-500 text-2xl"></i>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="dashboard-card">
                                <div class="flex justify-between items-center">
                                    <div>
                                        <p class="text-gray-500">Collection Rate</p>
                                        <p class="text-2xl font-bold text-gray-800 mt-2">79.2%</p>
                                    </div>
                                    <div class="w-16 h-16 rounded-full bg-green-100 flex items-center justify-center">
                                        <i class="fas fa-percentage text-green-500 text-2xl"></i>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Settings Page -->
                <div id="settingsPage" class="page-content hidden fade-in">
                    <div class="bg-white rounded-lg shadow-md p-6 mb-6">
                        <h2 class="text-xl font-bold text-gray-800 mb-6">Application Settings</h2>
                        
                        <!-- Settings Tabs -->
                        <div class="border-b mb-6">
                            <nav class="flex space-x-8">
                                <a href="#" class="pb-3 border-b-2 border-primary font-medium text-primary">General</a>
                                <a href="#" class="pb-3 text-gray-500 hover:text-gray-700 transition-colors">Payment Gateways</a>
                                <a href="#" class="pb-3 text-gray-500 hover:text-gray-700 transition-colors">Email Templates</a>
                                <a href="#" class="pb-3 text-gray-500 hover:text-gray-700 transition-colors">User Roles</a>
                            </nav>
                        </div>
                        
                        <!-- Settings Form -->
                        <form>
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                <div>
                                    <label class="block text-gray-700 font-medium mb-2">School/Institution Name</label>
                                    <input type="text" value="ABC School" class="form-input">
                                </div>
                                <div>
                                    <label class="block text-gray-700 font-medium mb-2">Currency</label>
                                    <select class="form-input">
                                        <option selected>US Dollar (USD)</option>
                                        <option>Euro (EUR)</option>
                                        <option>British Pound (GBP)</option>
                                        <option>Indian Rupee (INR)</option>
                                    </select>
                                </div>
                                <div>
                                    <label class="block text-gray-700 font-medium mb-2">Default Fee Structure</label>
                                    <select class="form-input">
                                        <option selected>Standard</option>
                                        <option>Premium</option>
                                        <option>Custom</option>
                                    </select>
                                </div>
                                <div>
                                    <label class="block text-gray-700 font-medium mb-2">Late Fee (%)</label>
                                    <input type="number" value="2" class="form-input">
                                </div>
                                <div class="md:col-span-2">
                                    <label class="block text-gray-700 font-medium mb-2">Email Notifications</label>
                                    <div class="space-y-3">
                                        <label class="flex items-center">
                                            <input type="checkbox" checked class="form-checkbox h-5 w-5 text-primary">
                                            <span class="ml-2 text-gray-700">Payment receipts</span>
                                        </label>
                                        <label class="flex items-center">
                                            <input type="checkbox" checked class="form-checkbox h-5 w-5 text-primary">
                                            <span class="ml-2 text-gray-700">Due date reminders</span>
                                        </label>
                                        <label class="flex items-center">
                                            <input type="checkbox" class="form-checkbox h-5 w-5 text-primary">
                                            <span class="ml-2 text-gray-700">New student registrations</span>
                                        </label>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="mt-8 flex justify-end">
                                <button type="submit" class="btn-primary px-6 py-2 rounded-lg text-white font-medium">
                                    Save Settings
                                </button>
                            </div>
                        </form>
                    </div>
                </div>
            </main>
        </div>
    </div>

    <script>
        // Mock database
        const mockDatabase = {
            students: [
                { id: 1, name: "Alex Johnson", class: "10A", parent: "John Johnson", contact: "john@example.com", status: "Active" },
                { id: 2, name: "Sarah Miller", class: "9B", parent: "Lisa Miller", contact: "lisa@example.com", status: "Active" },
                { id: 3, name: "Michael Chen", class: "11C", parent: "Robert Chen", contact: "robert@example.com", status: "Active" }
            ],
            payments: [
                { id: "PAY001", student: "Alex Johnson", amount: 450.00, method: "Bank Transfer", date: "2023-05-15", status: "Completed" },
                { id: "PAY002", student: "Sarah Miller", amount: 380.00, method: "Credit Card", date: "2023-05-14", status: "Processing" },
                { id: "PAY003", student: "Michael Chen", amount: 520.00, method: "Online Payment", date: "2023-05-10", status: "Failed" }
            ],
            fees: [
                { id: 1, studentId: 1, amount: 450.00, dueDate: "2023-05-30", status: "Paid" },
                { id: 2, studentId: 2, amount: 380.00, dueDate: "2023-05-28", status: "Paid" },
                { id: 3, studentId: 3, amount: 520.00, dueDate: "2023-05-25", status: "Pending" }
            ]
        };

        // Navigation functionality
        document.querySelectorAll('.sidebar-item').forEach(item => {
            item.addEventListener('click', function(e) {
                e.preventDefault();
                
                // Remove active class from all items
                document.querySelectorAll('.sidebar-item').forEach(navItem => {
                    navItem.classList.remove('active-nav');
                });
                
                // Add active class to clicked item
                this.classList.add('active-nav');
                
                // Hide all pages
                document.querySelectorAll('.page-content').forEach(page => {
                    page.classList.add('hidden');
                });
                
                // Show selected page
                const pageId = this.getAttribute('data-page') + 'Page';
                const selectedPage = document.getElementById(pageId);
                if (selectedPage) {
                    selectedPage.classList.remove('hidden');
                    
                    // Update page title
                    const pageTitle = this.textContent.trim();
                    document.getElementById('pageTitle').textContent = pageTitle;
                }
            });
        });

        // Notification system
        function showNotification(message, type = 'success') {
            const notification = document.getElementById('notification');
            const notificationMessage = document.getElementById('notificationMessage');
            
            notificationMessage.textContent = message;
            
            // Set background based on type
            if (type === 'success') {
                notification.style.backgroundColor = '#4caf50';
            } else if (type === 'error') {
                notification.style.backgroundColor = '#f44336';
            } else if (type === 'warning') {
                notification.style.backgroundColor = '#ff9800';
            }
            
            // Show notification
            notification.classList.add('show');
            
            // Hide after 3 seconds
            setTimeout(() => {
                notification.classList.remove('show');
            }, 3000);
        }

        // Initialize charts
        function initializeCharts() {
            // Payment Trends Chart
            const paymentTrendsCtx = document.getElementById('paymentTrendsChart');
            if (paymentTrendsCtx) {
                new Chart(paymentTrendsCtx, {
                    type: 'line',
                    data: {
                        labels: ['Jan', 'Feb', 'Mar', 'Apr', 'May'],
                        datasets: [{
                            label: 'Monthly Revenue',
                            data: [65, 78, 90, 81, 96],
                            borderColor: '#4361ee',
                            backgroundColor: 'rgba(67, 97, 238, 0.1)',
                            tension: 0.3,
                            fill: true
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: {
                                display: false
                            }
                        },
                        scales: {
                            y: {
                                beginAtZero: true,
                                grid: {
                                    borderDash: [5, 5]
                                }
                            },
                            x: {
                                grid: {
                                    display: false
                                }
                            }
                        }
                    }
                });
            }
            
            // Fee Status Chart
            const feeStatusCtx = document.getElementById('feeStatusChart');
            if (feeStatusCtx) {
                new Chart(feeStatusCtx, {
                    type: 'doughnut',
                    data: {
                        labels: ['Paid', 'Pending', 'Overdue'],
                        datasets: [{
                            data: [65, 20, 15],
                            backgroundColor: [
                                '#4caf50',
                                '#ff9800',
                                '#f44336'
                            ],
                            borderWidth: 0
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: {
                                position: 'bottom',
                                labels: {
                                    padding: 20,
                                    font: {
                                        size: 12
                                    }
                                }
                            }
                        },
                        cutout: '70%'
                    }
                });
            }
            
            // Monthly Revenue Chart
            const monthlyRevenueCtx = document.getElementById('monthlyRevenueChart');
            if (monthlyRevenueCtx) {
                new Chart(monthlyRevenueCtx, {
                    type: 'bar',
                    data: {
                        labels: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun'],
                        datasets: [{
                            label: 'Revenue',
                            data: [12000, 19000, 15000, 25000, 22000, 30000],
                            backgroundColor: '#4361ee',
                            borderRadius: 8
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: {
                                display: false
                            }
                        },
                        scales: {
                            y: {
                                beginAtZero: true,
                                grid: {
                                    borderDash: [5, 5]
                                },
                                ticks: {
                                    callback: function(value) {
                                        return '$' + value.toLocaleString();
                                    }
                                }
                            },
                            x: {
                                grid: {
                                    display: false
                                }
                            }
                        }
                    }
                });
            }
            
            // Payment Methods Chart
            const paymentMethodsCtx = document.getElementById('paymentMethodsChart');
            if (paymentMethodsCtx) {
                new Chart(paymentMethodsCtx, {
                    type: 'pie',
                    data: {
                        labels: ['Bank Transfer', 'Credit Card', 'Online Payment', 'Cash'],
                        datasets: [{
                            data: [45, 30, 15, 10],
                            backgroundColor: [
                                '#4361ee',
                                '#3f37c9',
                                '#4cc9f0',
                                '#7209b7'
                            ],
                            borderWidth: 0
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: {
                                position: 'bottom',
                                labels: {
                                    padding: 20,
                                    font: {
                                        size: 12
                                    }
                                }
                            }
                        }
                    }
                });
            }
        }

        // Form submission handling
        document.querySelectorAll('form').forEach(form => {
            form.addEventListener('submit', function(e) {
                e.preventDefault();
                showNotification('Data saved successfully!', 'success');
                this.reset();
            });
        });

        // Initialize app
        document.addEventListener('DOMContentLoaded', function() {
            initializeCharts();
        });
    </script>
</body>
</html># Everest_Fee
