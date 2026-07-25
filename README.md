<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Pokémon TCG Single Card POS</title>

    <!-- Google Fonts & Font Awesome -->
    <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
    <!-- html2canvas -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js">
    </script>

    <style>
        :root {
            --primary: #E3350D;
            --primary-hover: #C6280B;
            --secondary: #FFCC00;
            --dark: #1F2937;
            --light: #F4F6F8;
            --card-bg: #FFFFFF;
            --success: #10B981;
            --danger: #EF4444;
            --warning: #F59E0B;
            --text-main: #111827;
            --text-muted: #6B7280;
            --border: #E5E7EB;
            --shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
            --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
            --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
            --radius-md: 12px;
            --radius-lg: 20px;
            --transition: all 0.25s ease;
        }

        [data-theme="dark"] {
            --light: #111827;
            --card-bg: #1F2937;
            --text-main: #F9FAFB;
            --text-muted: #9CA3AF;
            --border: #374151;
            --shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.5);
            --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.5);
            --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.5);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Kanit', sans-serif;
        }

        body {
            background-color: var(--light);
            color: var(--text-main);
            display: flex;
            height: 100vh;
            overflow: hidden;
            transition: var(--transition);
        }

        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: var(--border);
            border-radius: 10px;
        }

        .sidebar {
            width: 260px;
            background: var(--card-bg);
            border-right: 1px solid var(--border);
            display: flex;
            flex-direction: column;
            padding: 20px;
            z-index: 100;
            transition: var(--transition);
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 1.4rem;
            font-weight: 600;
            color: var(--primary);
            margin-bottom: 30px;
        }

        .nav-menu {
            display: flex;
            flex-direction: column;
            gap: 8px;
            flex: 1;
        }

        .nav-item {
            display: flex;
            align-items: center;
            gap: 15px;
            padding: 12px 16px;
            border-radius: var(--radius-md);
            color: var(--text-muted);
            text-decoration: none;
            cursor: pointer;
            transition: var(--transition);
            font-weight: 500;
        }
        .nav-item:hover {
            background: var(--light);
            color: var(--primary);
        }
        .nav-item.active {
            background: var(--primary);
            color: white;
            box-shadow: var(--shadow-md);
        }

        .theme-toggle {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 12px 16px;
            background: var(--light);
            border-radius: var(--radius-md);
            cursor: pointer;
            font-size: 0.9rem;
            font-weight: 500;
        }

        .main-content {
            flex: 1;
            overflow-y: auto;
            padding: 30px;
            position: relative;
        }

        .bottom-nav {
            display: none;
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            background: var(--card-bg);
            border-top: 1px solid var(--border);
            justify-content: space-around;
            padding: 10px 0;
            z-index: 1000;
        }
        .bottom-nav .nav-item {
            flex-direction: column;
            gap: 4px;
            padding: 6px;
            font-size: 0.75rem;
            background: transparent;
            color: var(--text-muted);
        }
        .bottom-nav .nav-item.active {
            color: var(--primary);
            background: transparent;
            box-shadow: none;
        }

        .page {
            display: none;
            animation: fadeIn 0.3s ease;
        }
        .page.active {
            display: block;
        }
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(5px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .header-flex {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 15px;
            margin-bottom: 25px;
        }
        .page-title {
            font-size: 1.8rem;
            font-weight: 600;
            color: var(--text-main);
        }

        .btn {
            border: none;
            padding: 10px 20px;
            border-radius: var(--radius-md);
            cursor: pointer;
            font-weight: 500;
            font-size: 0.95rem;
            transition: var(--transition);
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }
        .btn-primary {
            background: var(--primary);
            color: white;
        }
        .btn-primary:hover {
            background: var(--primary-hover);
            box-shadow: var(--shadow-md);
        }
        .btn-secondary {
            background: var(--light);
            color: var(--text-main);
            border: 1px solid var(--border);
        }
        .btn-secondary:hover {
            opacity: 0.8;
        }
        .btn-icon {
            padding: 8px;
            border-radius: 50%;
            width: 38px;
            height: 38px;
            justify-content: center;
        }
        .btn-success {
            background: var(--success);
            color: white;
        }
        .btn-success:hover {
            opacity: 0.85;
        }
        .btn-warning {
            background: var(--warning);
            color: #000;
        }
        .btn-warning:hover {
            opacity: 0.85;
        }

        .form-control {
            width: 100%;
            padding: 12px 16px;
            border: 1px solid var(--border);
            border-radius: var(--radius-md);
            background: var(--light);
            color: var(--text-main);
            transition: var(--transition);
            outline: none;
            font-size: 0.95rem;
        }
        .form-control:focus {
            border-color: var(--primary);
            background: var(--card-bg);
        }
        .form-control-sm {
            padding: 8px 12px;
            font-size: 0.85rem;
        }
        .form-label {
            font-size: 0.85rem;
            color: var(--text-muted);
            display: block;
            margin-bottom: 4px;
            font-weight: 500;
        }

        .badge {
            position: absolute;
            top: 12px;
            right: 12px;
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 600;
            color: white;
            z-index: 2;
            box-shadow: var(--shadow-sm);
        }
        .bg-success {
            background: var(--success);
        }
        .bg-danger {
            background: var(--danger);
        }
        .bg-warning {
            background: var(--warning);
            color: #000;
        }

        /* Filter Bar */
        .filter-bar {
            background: var(--card-bg);
            padding: 20px;
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-sm);
            margin-bottom: 25px;
            display: grid;
            grid-template-columns: 2fr repeat(4, 1fr) auto;
            gap: 12px;
            align-items: center;
            border: 1px solid var(--border);
        }

        .grid-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
            gap: 20px;
        }

        .product-card {
            background: var(--card-bg);
            border-radius: var(--radius-lg);
            padding: 16px;
            box-shadow: var(--shadow-sm);
            position: relative;
            border: 1px solid var(--border);
            transition: var(--transition);
            display: flex;
            flex-direction: column;
        }
        .product-card:hover {
            transform: translateY(-4px);
            box-shadow: var(--shadow-lg);
            border-color: var(--primary);
        }

        .product-image-wrap {
            width: 100%;
            aspect-ratio: 2.5/3.5;
            border-radius: var(--radius-md);
            background: var(--light);
            margin-bottom: 12px;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 1px solid var(--border);
            position: relative;
        }
        .product-image {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        .product-name {
            font-size: 1.05rem;
            font-weight: 600;
            margin-bottom: 4px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        .product-tags {
            display: flex;
            gap: 6px;
            flex-wrap: wrap;
            margin-bottom: 10px;
            font-size: 0.75rem;
        }
        .tag {
            background: var(--light);
            padding: 2px 8px;
            border-radius: 6px;
            color: var(--text-muted);
            border: 1px solid var(--border);
            font-size: 0.75rem;
        }

        .product-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: auto;
            padding-top: 10px;
            border-top: 1px solid var(--border);
        }
        .product-price {
            font-size: 1.15rem;
            font-weight: 700;
            color: var(--primary);
        }

        .stock-top-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-bottom: 25px;
        }
        .card-panel {
            background: var(--card-bg);
            padding: 20px;
            border-radius: var(--radius-lg);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-sm);
        }

        .stock-upload-box {
            width: 100%;
            max-width: 220px;
            height: 280px;
            border: 2px dashed var(--border);
            border-radius: var(--radius-md);
            background: var(--light);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            overflow: hidden;
            position: relative;
            transition: var(--transition);
            margin: 0 auto;
        }
        .stock-upload-box:hover {
            border-color: var(--primary);
            background: var(--card-bg);
            box-shadow: var(--shadow-sm);
        }

        /* ===== NEW: Drag-over style ===== */
        .stock-upload-box.drag-over {
            border-color: var(--success);
            background: rgba(16, 185, 129, 0.1);
            box-shadow: 0 0 0 3px rgba(16, 185, 129, 0.3);
            transform: scale(1.02);
            transition: var(--transition);
        }

        /* POS Layout */
        .pos-layout {
            display: grid;
            grid-template-columns: 1fr 440px;
            gap: 25px;
            height: calc(100vh - 100px);
        }
        .pos-left {
            display: flex;
            flex-direction: column;
            overflow: hidden;
            background: var(--card-bg);
            border-radius: var(--radius-lg);
            border: 1px solid var(--border);
            padding: 20px;
            box-shadow: var(--shadow-sm);
        }
        .pos-search-box {
            display: flex;
            gap: 12px;
            margin-bottom: 15px;
        }
        .pos-product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(190px, 1fr));
            gap: 15px;
            overflow-y: auto;
            padding-right: 5px;
            flex: 1;
        }

        .pos-right {
            background: var(--card-bg);
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-md);
            display: flex;
            flex-direction: column;
            padding: 24px;
            border: 1px solid var(--border);
            overflow: hidden;
        }
        .pos-cart-items {
            flex: 1;
            overflow-y: auto;
            margin: 15px 0;
            padding-right: 5px;
            border-top: 1px solid var(--border);
            border-bottom: 1px solid var(--border);
        }
        .cart-row {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 10px 0;
            border-bottom: 1px dashed var(--border);
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
            margin-bottom: 25px;
        }
        .stat-card {
            background: var(--card-bg);
            padding: 20px;
            border-radius: var(--radius-lg);
            border: 1px solid var(--border);
            box-shadow: var(--shadow-sm);
            display: flex;
            align-items: center;
            gap: 15px;
        }
        .stat-icon {
            width: 50px;
            height: 50px;
            border-radius: var(--radius-md);
            background: rgba(227, 53, 13, 0.1);
            color: var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.4rem;
        }
        .stat-info h4 {
            font-size: 0.85rem;
            color: var(--text-muted);
            font-weight: 500;
            margin-bottom: 4px;
        }
        .stat-info p {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--text-main);
        }

        .table-container {
            background: var(--card-bg);
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-md);
            overflow-x: auto;
            border: 1px solid var(--border);
        }
        table {
            width: 100%;
            border-collapse: collapse;
        }
        th,
        td {
            padding: 14px 18px;
            text-align: left;
            border-bottom: 1px solid var(--border);
            font-size: 0.95rem;
            vertical-align: middle;
        }
        th {
            background: var(--light);
            font-weight: 600;
            color: var(--text-muted);
            text-transform: uppercase;
            font-size: 0.75rem;
            letter-spacing: 0.5px;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.6);
            backdrop-filter: blur(4px);
            z-index: 2000;
            justify-content: center;
            align-items: center;
        }
        .modal-content {
            background: var(--card-bg);
            width: 95%;
            max-width: 600px;
            border-radius: var(--radius-lg);
            padding: 25px;
            box-shadow: var(--shadow-lg);
            max-height: 90vh;
            overflow-y: auto;
            border: 1px solid var(--border);
        }
        .modal-content-wide {
            max-width: 920px;
        }

        /* Delete confirmation modal custom styles */
        #delete-confirm-modal .modal-content {
            max-width: 480px;
            text-align: center;
        }
        #delete-confirm-modal .product-preview {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 16px;
            margin: 16px 0;
            padding: 12px;
            background: var(--light);
            border-radius: var(--radius-md);
            border: 1px solid var(--border);
        }
        #delete-confirm-modal .product-preview img {
            width: 60px;
            height: 80px;
            object-fit: cover;
            border-radius: 6px;
            border: 1px solid var(--border);
        }
        #delete-confirm-modal .product-preview .info {
            text-align: left;
        }
        #delete-confirm-modal .product-preview .info .name {
            font-weight: 600;
            font-size: 1.1rem;
        }
        #delete-confirm-modal .product-preview .info .detail {
            font-size: 0.85rem;
            color: var(--text-muted);
        }
        .modal-actions {
            display: flex;
            gap: 12px;
            justify-content: center;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        .modal-actions .btn {
            min-width: 100px;
            justify-content: center;
        }
        .btn-danger {
            background: var(--danger);
            color: white;
        }
        .btn-danger:hover {
            opacity: 0.85;
        }

        #toast-container {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 3000;
        }
        .toast {
            background: var(--dark);
            color: white;
            padding: 14px 22px;
            border-radius: var(--radius-md);
            margin-bottom: 10px;
            box-shadow: var(--shadow-lg);
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 0.95rem;
            animation: slideIn 0.3s ease forwards;
        }
        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateX(100%);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        /* ===== BILL CUSTOMIZATION PAGE ===== */
        .bill-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
        }
        .bill-controls {
            display: flex;
            flex-direction: column;
            gap: 20px;
            max-height: calc(100vh - 200px);
            overflow-y: auto;
            padding-right: 8px;
        }
        .bill-section {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: var(--radius-md);
            padding: 16px 18px;
        }
        .bill-section-title {
            font-weight: 600;
            font-size: 0.95rem;
            color: var(--primary);
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            gap: 8px;
            border-bottom: 1px solid var(--border);
            padding-bottom: 8px;
        }
        .bill-section .form-group {
            margin-bottom: 10px;
        }
        .bill-section .form-group:last-child {
            margin-bottom: 0;
        }
        .bill-section .form-group label {
            font-size: 0.82rem;
            color: var(--text-muted);
            font-weight: 500;
            display: block;
            margin-bottom: 3px;
        }
        .bill-section .form-group .form-control {
            padding: 8px 12px;
            font-size: 0.85rem;
        }
        .bill-section .form-group .form-control-sm {
            padding: 6px 10px;
            font-size: 0.8rem;
        }
        .checkbox-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 6px 16px;
        }
        .checkbox-grid label {
            display: flex;
            align-items: center;
            gap: 6px;
            font-size: 0.85rem;
            color: var(--text-main);
            cursor: pointer;
        }
        .checkbox-grid input[type="checkbox"] {
            accent-color: var(--primary);
            width: 16px;
            height: 16px;
            cursor: pointer;
        }

        .bill-preview-wrap {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: var(--radius-md);
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 500px;
            position: relative;
        }
        .bill-preview-wrap .preview-label {
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-bottom: 12px;
            align-self: flex-start;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        #bill-preview-content {
            width: 100%;
            max-width: 500px;
            background: white;
            color: #000;
            padding: 20px;
            border-radius: 6px;
            font-family: 'Kanit', monospace;
            box-shadow: var(--shadow-md);
            transition: all 0.3s ease;
            font-size: 14px;
            margin: 0 auto;
        }
        #bill-preview-content .receipt-store-name {
            font-size: 1.2em;
            font-weight: 700;
            text-align: center;
        }
        #bill-preview-content .receipt-divider {
            border-top: 1px dashed #aaa;
            margin: 10px 0;
        }
        #bill-preview-content .receipt-item {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 4px 0;
            border-bottom: 1px dotted #e5e7eb;
        }
        #bill-preview-content .receipt-item-img {
            width: 32px;
            height: 42px;
            flex-shrink: 0;
            background: #f3f4f6;
            border-radius: 4px;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 1px solid #e5e7eb;
        }
        #bill-preview-content .receipt-item-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        #bill-preview-content .receipt-item-detail {
            flex: 1;
            overflow: hidden;
        }
        #bill-preview-content .receipt-item-name {
            font-weight: 600;
            font-size: 0.9em;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        #bill-preview-content .receipt-item-meta {
            font-size: 0.75em;
            color: #6b7280;
        }
        #bill-preview-content .receipt-item-price {
            font-weight: 600;
            font-family: monospace;
        }
        #bill-preview-content .receipt-total {
            border-top: 1px solid #000;
            padding-top: 8px;
            margin-top: 8px;
            font-weight: 700;
            display: flex;
            justify-content: space-between;
            font-size: 1.05em;
        }
        #bill-preview-content .receipt-footer {
            text-align: center;
            font-size: 0.85em;
            color: #555;
            margin-top: 10px;
            border-top: 1px dashed #aaa;
            padding-top: 10px;
        }

        /* Template management */
        .template-badge {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            background: var(--light);
            padding: 4px 12px;
            border-radius: 20px;
            border: 1px solid var(--border);
            font-size: 0.8rem;
            cursor: pointer;
            transition: var(--transition);
        }
        .template-badge:hover {
            border-color: var(--primary);
        }
        .template-badge .fa-times {
            color: var(--danger);
            cursor: pointer;
            font-size: 0.7rem;
        }
        .template-badge.active-template {
            border-color: var(--primary);
            background: rgba(227, 53, 13, 0.08);
        }

        .file-status-bar {
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
            padding: 10px 16px;
            background: var(--card-bg);
            border-radius: var(--radius-md);
            border: 1px solid var(--border);
            margin-bottom: 20px;
            font-size: 0.9rem;
        }
        .file-status-bar .status-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            display: inline-block;
        }
        .file-status-bar .status-dot.saved {
            background: var(--success);
        }
        .file-status-bar .status-dot.unsaved {
            background: var(--warning);
        }
        .file-status-bar .status-dot.error {
            background: var(--danger);
        }

        /* Responsive */
        @media (max-width: 1024px) {
            .stock-top-grid {
                grid-template-columns: 1fr;
            }
            .bill-grid {
                grid-template-columns: 1fr;
            }
            .bill-controls {
                max-height: none;
            }
        }

        @media (max-width: 900px) {
            .sidebar {
                display: none;
            }
            .bottom-nav {
                display: flex;
            }
            body {
                height: auto;
                overflow: auto;
            }
            .main-content {
                padding: 15px;
                padding-bottom: 80px;
                height: 100vh;
            }
            .pos-layout {
                grid-template-columns: 1fr;
                height: auto;
            }
            .pos-right {
                margin-top: 20px;
                height: 500px;
            }
            .filter-bar {
                grid-template-columns: 1fr;
            }
            .modal-content {
                max-width: 100%;
                margin: 10px;
                padding: 18px;
            }
            .checkbox-grid {
                grid-template-columns: 1fr;
            }
            .file-status-bar {
                flex-direction: column;
                align-items: flex-start;
            }
        }
        @media (max-width: 480px) {
            .main-content {
                padding: 10px;
                padding-bottom: 70px;
            }
            .header-flex {
                flex-direction: column;
                align-items: flex-start;
            }
            .page-title {
                font-size: 1.3rem;
            }
            .btn {
                padding: 8px 14px;
                font-size: 0.85rem;
            }
            .pos-product-grid {
                grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            }
            .grid-container {
                grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
            }
        }

        /* POS Filter Bar - same as catalog */
        .pos-filter-bar {
            background: var(--card-bg);
            padding: 16px;
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-sm);
            margin-bottom: 18px;
            display: grid;
            grid-template-columns: 2fr repeat(4, 1fr) auto;
            gap: 10px;
            align-items: center;
            border: 1px solid var(--border);
        }
        .pos-filter-bar .form-control {
            padding: 8px 12px;
            font-size: 0.85rem;
        }
        @media (max-width: 768px) {
            .pos-filter-bar {
                grid-template-columns: 1fr 1fr;
                gap: 10px;
            }
            .pos-filter-bar .btn {
                grid-column: span 2;
            }
        }
    </style>
</head>
<body data-theme="dark">

    <!-- ========== SIDEBAR ========== -->
    <nav class="sidebar">
        <div class="brand">
            <i class="fas fa-compact-disc"></i> TCG POS Pro
        </div>
        <div class="nav-menu">
            <a class="nav-item active" onclick="switchPage('home', this)"><i class="fas fa-th-large"></i><span>แคตตาล็อก</span></a>
            <a class="nav-item" onclick="switchPage('pos', this)"><i class="fas fa-cash-register"></i><span>POS</span></a>
            <a class="nav-item" onclick="switchPage('stock', this)"><i class="fas fa-boxes"></i><span>สต๊อก</span></a>
            <a class="nav-item" onclick="switchPage('history', this)"><i class="fas fa-history"></i><span>ประวัติ</span></a>
            <a class="nav-item" onclick="switchPage('bill', this)"><i class="fas fa-receipt"></i><span>ปรับแต่งบิล</span></a>
            <a class="nav-item" onclick="switchPage('settings', this)"><i class="fas fa-cog"></i><span>ตั้งค่า</span></a>
        </div>
        <div class="theme-toggle" onclick="toggleTheme()">
            <span><i class="fas fa-sun" id="theme-icon"></i> โหมดกลางคืน</span>
            <span style="font-size:0.8rem;color:var(--text-muted);" id="theme-text">On</span>
        </div>
    </nav>

    <!-- ========== MAIN CONTENT ========== -->
    <main class="main-content">

        <!-- ===== HOME ===== -->
        <section id="home" class="page active">
            <div class="header-flex">
                <h2 class="page-title">แคตตาล็อกสินค้า</h2>
                <button class="btn btn-success" onclick="saveDataToFile()"><i class="fas fa-save"></i> บันทึกข้อมูล</button>
            </div>

            <div class="filter-bar">
                <input type="text" id="filter-search" class="form-control" placeholder="🔍 ค้นหาชื่อการ์ด..." oninput="applyFilters()" />
                <select id="filter-element" class="form-control" onchange="applyFilters()"><option value="">ธาตุทั้งหมด</option></select>
                <select id="filter-category" class="form-control" onchange="applyFilters()"><option value="">ประเภททั้งหมด</option></select>
                <select id="filter-rarity" class="form-control" onchange="applyFilters()"><option value="">ระดับความหายาก</option></select>
                <select id="filter-sort" class="form-control" onchange="applyFilters()">
                    <option value="newest">ใหม่ล่าสุด</option>
                    <option value="price-asc">ราคา: น้อย ➔ มาก</option>
                    <option value="price-desc">ราคา: มาก ➔ น้อย</option>
                    <option value="stock-asc">สต๊อก: น้อย ➔ มาก</option>
                </select>
                <button class="btn btn-secondary" onclick="resetFilters()"><i class="fas fa-redo"></i></button>
            </div>

            <div class="grid-container" id="home-product-grid"></div>
        </section>

        <!-- ===== POS ===== -->
        <section id="pos" class="page">
            <div class="header-flex">
                <h2 class="page-title">ระบบขาย (POS)</h2>
                <button class="btn btn-success" onclick="saveDataToFile()"><i class="fas fa-save"></i> บันทึกข้อมูล</button>
            </div>
            <div class="pos-layout">
                <div class="pos-left">
                    <!-- ตัวกรองแบบเต็มเหมือนแคตตาล็อก -->
                    <div class="pos-filter-bar">
                        <input type="text" id="pos-filter-search" class="form-control" placeholder="🔍 ค้นหาชื่อการ์ด..." oninput="renderPOSProducts()" />
                        <select id="pos-filter-element" class="form-control" onchange="renderPOSProducts()"><option value="">ธาตุทั้งหมด</option></select>
                        <select id="pos-filter-category" class="form-control" onchange="renderPOSProducts()"><option value="">ประเภททั้งหมด</option></select>
                        <select id="pos-filter-rarity" class="form-control" onchange="renderPOSProducts()"><option value="">ระดับความหายาก</option></select>
                        <select id="pos-filter-sort" class="form-control" onchange="renderPOSProducts()">
                            <option value="newest">ใหม่ล่าสุด</option>
                            <option value="price-asc">ราคา: น้อย➔มาก</option>
                            <option value="price-desc">ราคา: มาก➔น้อย</option>
                            <option value="stock-asc">สต๊อก: น้อย➔มาก</option>
                        </select>
                        <button class="btn btn-secondary" onclick="resetPOSFilters()"><i class="fas fa-redo"></i></button>
                    </div>
                    <!-- สินค้าแบบ Grid -->
                    <div class="pos-product-grid" id="pos-product-grid"></div>
                </div>
                <div class="pos-right">
                    <div class="header-flex" style="margin-bottom:0;">
                        <h3 style="font-size:1.3rem;"><i class="fas fa-shopping-cart"></i> ตะกร้า</h3>
                        <button class="btn btn-secondary" style="padding:6px 12px;font-size:0.85rem;color:var(--danger);" onclick="clearCart()">ล้างตะกร้า</button>
                    </div>
                    <div class="pos-cart-items" id="pos-cart-items"></div>
                    <div style="display:flex;flex-direction:column;gap:10px;">
                        <div style="display:flex;justify-content:space-between;align-items:center;">
                            <span style="font-size:0.9rem;color:var(--text-muted);">ค่าจัดส่ง (฿)</span>
                            <input type="number" id="pos-shipping" class="form-control" style="width:120px;padding:8px;" value="50" onchange="updatePOSCalculation()" />
                        </div>
                        <div style="display:flex;justify-content:space-between;align-items:center;">
                            <span style="font-size:0.9rem;color:var(--text-muted);">ส่วนลด (฿)</span>
                            <input type="number" id="pos-discount" class="form-control" style="width:120px;padding:8px;" value="0" onchange="updatePOSCalculation()" />
                        </div>
                        <div style="display:flex;justify-content:space-between;align-items:center;margin-top:8px;border-top:1px solid var(--border);padding-top:12px;">
                            <span style="font-weight:600;font-size:1.1rem;">ยอดสุทธิ:</span>
                            <h3 id="pos-grand-total" style="color:var(--primary);font-size:1.4rem;">0 ฿</h3>
                        </div>
                    </div>
                    <button class="btn btn-primary" style="width:100%;justify-content:center;margin-top:20px;padding:14px;" onclick="confirmOrder()">
                        <i class="fas fa-check-circle"></i> ยืนยันการชำระเงิน
                    </button>
                </div>
            </div>
        </section>

        <!-- ===== STOCK ===== -->
        <section id="stock" class="page">
            <div class="header-flex">
                <h2 class="page-title">จัดการสต๊อก</h2>
                <button class="btn btn-success" onclick="saveDataToFile()"><i class="fas fa-save"></i> บันทึกข้อมูล</button>
            </div>

            <div class="stock-top-grid">
                <div class="card-panel">
                    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:15px;border-bottom:1px solid var(--border);padding-bottom:10px;">
                        <h3 id="stock-form-title" style="font-size:1.1rem;color:var(--primary);"><i class="fas fa-plus-circle"></i> เพิ่มสินค้า</h3>
                        <button type="button" class="btn btn-secondary" style="padding:4px 10px;font-size:0.8rem;" onclick="resetStockForm()">ล้างฟอร์ม</button>
                    </div>
                    <form id="stock-product-form" onsubmit="saveProductFromStock(event)">
                        <input type="hidden" id="stock-prod-id" />
                        <input type="hidden" id="stock-prod-image-base64" />
                        <div style="display:flex;gap:20px;margin-bottom:15px;flex-wrap:wrap;">
                            <div style="flex:0 0 220px;width:100%;display:flex;flex-direction:column;align-items:center;gap:8px;">
                                <label style="font-size:0.85rem;color:var(--text-muted);font-weight:500;">รูปภาพการ์ด</label>
                                <div id="stock-upload-box" class="stock-upload-box" onclick="document.getElementById('stock-prod-image-file').click()">
                                    <input type="file" id="stock-prod-image-file" style="display:none;" accept="image/*" onchange="handleStockImageUpload(event)" />
                                    <img id="stock-prod-img-preview" src="" style="width:100%;height:100%;object-fit:cover;display:none;" />
                                    <div id="stock-prod-img-placeholder" style="display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;color:var(--text-muted);text-align:center;padding:15px;">
                                        <i class="fas fa-camera fa-2x" style="color:var(--primary);"></i>
                                        <span style="font-size:0.85rem;font-weight:500;">คลิกอัปโหลด</span>
                                        <span style="font-size:0.7rem;opacity:0.7;">(หรือลากรูปมาวาง)</span>
                                    </div>
                                </div>
                                <button type="button" class="btn btn-secondary" style="padding:4px 10px;font-size:0.75rem;width:100%;" onclick="clearStockImage(event)"><i class="fas fa-trash"></i> ลบรูป</button>
                            </div>
                            <div style="flex:1;min-width:240px;display:flex;flex-direction:column;gap:12px;">
                                <div>
                                    <label style="font-size:0.85rem;color:var(--text-muted);display:block;margin-bottom:4px;">ชื่อการ์ด</label>
                                    <input type="text" id="stock-prod-name" class="form-control" placeholder="เช่น Pikachu VMAX" required />
                                </div>
                                <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:10px;">
                                    <div><label style="font-size:0.85rem;color:var(--text-muted);display:block;margin-bottom:4px;">ธาตุ</label><select id="stock-prod-element" class="form-control"></select></div>
                                    <div><label style="font-size:0.85rem;color:var(--text-muted);display:block;margin-bottom:4px;">ประเภท</label><select id="stock-prod-category" class="form-control"></select></div>
                                    <div><label style="font-size:0.85rem;color:var(--text-muted);display:block;margin-bottom:4px;">ความหายาก</label><select id="stock-prod-rarity" class="form-control"></select></div>
                                </div>
                                <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:10px;">
                                    <div><label style="font-size:0.85rem;color:var(--text-muted);display:block;margin-bottom:4px;">ต้นทุน (฿)</label><input type="number" id="stock-prod-cost" class="form-control" required /></div>
                                    <div><label style="font-size:0.85rem;color:var(--text-muted);display:block;margin-bottom:4px;">ราคาขาย (฿)</label><input type="number" id="stock-prod-price" class="form-control" required /></div>
                                    <div><label style="font-size:0.85rem;color:var(--text-muted);display:block;margin-bottom:4px;">จำนวน</label><input type="number" id="stock-prod-stock" class="form-control" required /></div>
                                    <div><label style="font-size:0.85rem;color:var(--text-muted);display:block;margin-bottom:4px;">สถานะ</label><select id="stock-prod-status" class="form-control"><option value="พร้อมขาย">พร้อมขาย</option><option value="จอง">จอง</option><option value="เก็บสะสม">เก็บสะสม</option></select></div>
                                </div>
                            </div>
                        </div>
                        <button type="submit" class="btn btn-primary" style="width:100%;justify-content:center;padding:12px;"><i class="fas fa-save"></i> บันทึกสินค้า</button>
                    </form>
                </div>

                <div class="card-panel">
                    <h3 style="font-size:1.1rem;color:var(--primary);margin-bottom:15px;border-bottom:1px solid var(--border);padding-bottom:10px;"><i class="fas fa-sliders-h"></i> จัดการตัวเลือกฟิลเตอร์</h3>
                    <div style="display:flex;flex-direction:column;gap:15px;">
                        <div><label style="font-weight:500;font-size:0.85rem;display:block;margin-bottom:6px;">ธาตุ (Elements)</label>
                            <div style="display:flex;gap:8px;margin-bottom:6px;"><input type="text" id="stock-new-element-input" class="form-control" placeholder="ชื่อธาตุใหม่..." /><button class="btn btn-primary" style="padding:6px 14px;font-size:0.85rem;" onclick="addMetaOptionStock('elements')">เพิ่ม</button></div>
                            <div id="stock-elements-tags" style="display:flex;gap:6px;flex-wrap:wrap;"></div>
                        </div>
                        <div><label style="font-weight:500;font-size:0.85rem;display:block;margin-bottom:6px;">ประเภท (Categories)</label>
                            <div style="display:flex;gap:8px;margin-bottom:6px;"><input type="text" id="stock-new-category-input" class="form-control" placeholder="ชื่อประเภทใหม่..." /><button class="btn btn-primary" style="padding:6px 14px;font-size:0.85rem;" onclick="addMetaOptionStock('categories')">เพิ่ม</button></div>
                            <div id="stock-categories-tags" style="display:flex;gap:6px;flex-wrap:wrap;"></div>
                        </div>
                        <div><label style="font-weight:500;font-size:0.85rem;display:block;margin-bottom:6px;">ระดับความหายาก (Rarities)</label>
                            <div style="display:flex;gap:8px;margin-bottom:6px;"><input type="text" id="stock-new-rarity-input" class="form-control" placeholder="ความหายากใหม่..." /><button class="btn btn-primary" style="padding:6px 14px;font-size:0.85rem;" onclick="addMetaOptionStock('rarities')">เพิ่ม</button></div>
                            <div id="stock-rarities-tags" style="display:flex;gap:6px;flex-wrap:wrap;"></div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="filter-bar">
                <input type="text" id="stock-filter-search" class="form-control" placeholder="🔍 ค้นหาในสต๊อก..." oninput="renderStockTable()" />
                <select id="stock-filter-element" class="form-control" onchange="renderStockTable()"><option value="">ธาตุทั้งหมด</option></select>
                <select id="stock-filter-category" class="form-control" onchange="renderStockTable()"><option value="">ประเภททั้งหมด</option></select>
                <select id="stock-filter-rarity" class="form-control" onchange="renderStockTable()"><option value="">ระดับความหายาก</option></select>
                <select id="stock-filter-sort" class="form-control" onchange="renderStockTable()"><option value="newest">ใหม่ล่าสุด</option><option value="price-asc">ราคา: น้อย➔มาก</option><option value="price-desc">ราคา: มาก➔น้อย</option><option value="stock-asc">สต๊อก: น้อย➔มาก</option></select>
                <button class="btn btn-secondary" onclick="resetStockFilters()"><i class="fas fa-redo"></i></button>
            </div>

            <div class="table-container">
                <table>
                    <thead><tr><th>รูป</th><th>ชื่อ</th><th>ธาตุ/ประเภท/ความหายาก</th><th>ราคาขาย</th><th>ต้นทุน</th><th>คงเหลือ</th><th>สถานะ</th><th style="text-align:right;">จัดการ</th></tr></thead>
                    <tbody id="stock-table-body"></tbody>
                </table>
            </div>
        </section>

        <!-- ===== HISTORY ===== -->
        <section id="history" class="page">
            <div class="header-flex">
                <h2 class="page-title">ประวัติการขาย &amp; สรุป</h2>
                <button class="btn btn-success" onclick="saveDataToFile()"><i class="fas fa-save"></i> บันทึกข้อมูล</button>
            </div>
            <div class="stats-grid">
                <div class="stat-card"><div class="stat-icon"><i class="fas fa-wallet"></i></div><div class="stat-info"><h4>ยอดขายรวม</h4><p id="stat-total-sales">0 ฿</p></div></div>
                <div class="stat-card"><div class="stat-icon" style="background:rgba(16,185,129,0.1);color:var(--success);"><i class="fas fa-chart-line"></i></div><div class="stat-info"><h4>กำไรสุทธิรวม</h4><p id="stat-total-profit" style="color:var(--success);">0 ฿</p></div></div>
                <div class="stat-card"><div class="stat-icon" style="background:rgba(245,158,11,0.1);color:var(--warning);"><i class="fas fa-receipt"></i></div><div class="stat-info"><h4>จำนวนออเดอร์</h4><p id="stat-total-orders">0 บิล</p></div></div>
            </div>
            <div class="table-container">
                <table>
                    <thead><tr><th>Order No.</th><th>วันที่/เวลา</th><th>ยอดรวม</th><th>กำไร</th><th>สถานะ</th><th style="text-align:right;">ใบเสร็จ</th></tr></thead>
                    <tbody id="history-table-body"></tbody>
                </table>
            </div>
        </section>

        <!-- ===== BILL CUSTOMIZATION ===== -->
        <section id="bill" class="page">
            <div class="header-flex">
                <h2 class="page-title"><i class="fas fa-receipt"></i> ปรับแต่งใบเสร็จ (Bill)</h2>
                <div style="display:flex;gap:10px;flex-wrap:wrap;">
                    <button class="btn btn-success" onclick="saveBillTemplate()"><i class="fas fa-save"></i> บันทึกเทมเพลต</button>
                    <button class="btn btn-primary" onclick="previewBillModal()"><i class="fas fa-eye"></i> แสดงตัวอย่าง</button>
                    <button class="btn btn-secondary" onclick="printBillPreview()"><i class="fas fa-print"></i> พิมพ์</button>
                </div>
            </div>

            <!-- File status bar -->
            <div class="file-status-bar" id="file-status-bar">
                <span class="status-dot saved" id="file-status-dot"></span>
                <span id="file-status-text">ข้อมูลบันทึกใน LocalStorage แล้ว</span>
                <span style="color:var(--text-muted);font-size:0.8rem;" id="file-last-saved"></span>
                <button class="btn btn-secondary" style="padding:4px 12px;font-size:0.8rem;margin-left:auto;" onclick="saveDataToFile()"><i class="fas fa-download"></i> บันทึกเป็นไฟล์ .txt</button>
                <button class="btn btn-secondary" style="padding:4px 12px;font-size:0.8rem;" onclick="document.getElementById('file-import-input').click()"><i class="fas fa-upload"></i> นำเข้าไฟล์</button>
                <input type="file" id="file-import-input" style="display:none;" accept=".txt" onchange="importDataFromFile(event)" />
            </div>

            <div class="bill-grid">
                <!-- Controls -->
                <div class="bill-controls">
                    <!-- Header -->
                    <div class="bill-section">
                        <div class="bill-section-title"><i class="fas fa-heading"></i> หัวข้อใบเสร็จ (Header)</div>
                        <div class="form-group">
                            <label>ชื่อร้านค้า</label>
                            <input type="text" id="bill-store-name" class="form-control" placeholder="ชื่อร้านค้า..." onchange="updateBillPreview()" />
                        </div>
                        <div class="form-group">
                            <label>ที่อยู่ร้านค้า</label>
                            <input type="text" id="bill-store-address" class="form-control" placeholder="ที่อยู่..." onchange="updateBillPreview()" />
                        </div>
                        <div class="form-group">
                            <label>เบอร์โทรติดต่อ</label>
                            <input type="text" id="bill-store-phone" class="form-control" placeholder="เบอร์โทร..." onchange="updateBillPreview()" />
                        </div>
                        <div class="form-group">
                            <label>โลโก้ร้าน (URL หรือ Base64)</label>
                            <input type="text" id="bill-store-logo" class="form-control" placeholder="URL รูปภาพ..." onchange="updateBillPreview()" />
                            <small style="color:var(--text-muted);font-size:0.75rem;">วาง URL หรือ Base64 ของโลโก้</small>
                        </div>
                        <div class="form-group">
                            <label>ข้อความส่วนหัวเพิ่มเติม</label>
                            <input type="text" id="bill-header-msg" class="form-control" placeholder="เช่น ขอบคุณที่ใช้บริการ..." onchange="updateBillPreview()" />
                        </div>
                    </div>

                    <!-- Product Display -->
                    <div class="bill-section">
                        <div class="bill-section-title"><i class="fas fa-table"></i> รูปแบบการแสดงผลสินค้า</div>
                        <div class="form-group">
                            <label>ขนาดฟอนต์</label>
                            <select id="bill-font-size" class="form-control" onchange="updateBillPreview()">
                                <option value="small">เล็ก (Small)</option>
                                <option value="medium" selected>กลาง (Medium)</option>
                                <option value="large">ใหญ่ (Large)</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>สีหลักของบิล</label>
                            <input type="color" id="bill-primary-color" value="#E3350D" onchange="updateBillPreview()" style="width:100%;height:40px;padding:4px;border-radius:var(--radius-md);border:1px solid var(--border);cursor:pointer;" />
                        </div>
                        <div class="form-group">
                            <label>แสดง/ซ่อน คอลัมน์</label>
                            <div class="checkbox-grid">
                                <label><input type="checkbox" id="bill-show-unit-price" checked onchange="updateBillPreview()" /> ราคาต่อหน่วย</label>
                                <label><input type="checkbox" id="bill-show-qty" checked onchange="updateBillPreview()" /> จำนวน</label>
                                <label><input type="checkbox" id="bill-show-total" checked onchange="updateBillPreview()" /> ราคารวม</label>
                                <label><input type="checkbox" id="bill-show-img" checked onchange="updateBillPreview()" /> รูปภาพสินค้า</label>
                            </div>
                        </div>
                        <div class="form-group">
                            <label><input type="checkbox" id="bill-show-decimals" checked onchange="updateBillPreview()" /> แสดงจุดทศนิยม (บาท)</label>
                        </div>
                    </div>

                    <!-- Footer -->
                    <div class="bill-section">
                        <div class="bill-section-title"><i class="fas fa-flag"></i> ส่วนท้ายบิล (Footer)</div>
                        <div class="form-group">
                            <label>ข้อความขอบคุณ</label>
                            <input type="text" id="bill-thanks-msg" class="form-control" placeholder="ขอบคุณที่ใช้บริการ..." onchange="updateBillPreview()" />
                        </div>
                        <div class="form-group">
                            <label>ข้อความนโยบาย/เงื่อนไข</label>
                            <input type="text" id="bill-policy-msg" class="form-control" placeholder="นโยบายการรับประกัน..." onchange="updateBillPreview()" />
                        </div>
                        <div class="form-group">
                            <label><input type="checkbox" id="bill-show-additional" checked onchange="updateBillPreview()" /> แสดงข้อความเพิ่มเติม</label>
                        </div>
                        <div class="form-group">
                            <label><input type="checkbox" id="bill-show-contact" checked onchange="updateBillPreview()" /> แสดงข้อมูลติดต่อร้าน</label>
                        </div>
                    </div>

                    <!-- Printing -->
                    <div class="bill-section">
                        <div class="bill-section-title"><i class="fas fa-print"></i> การตั้งค่าการพิมพ์</div>
                        <div class="form-group">
                            <label>ขนาดกระดาษ</label>
                            <select id="bill-paper-size" class="form-control" onchange="updateBillPreview()">
                                <option value="A4">A4</option>
                                <option value="A5">A5</option>
                                <option value="80mm">80mm (ใบเสร็จ)</option>
                                <option value="58mm">58mm (ใบเสร็จเล็ก)</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>การจัดตำแหน่งข้อความ</label>
                            <select id="bill-text-align" class="form-control" onchange="updateBillPreview()">
                                <option value="left">ซ้าย</option>
                                <option value="center" selected>กลาง</option>
                                <option value="right">ขวา</option>
                            </select>
                        </div>
                        <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;">
                            <div class="form-group"><label>ขอบบน (px)</label><input type="number" id="bill-margin-top" class="form-control" value="20" onchange="updateBillPreview()" /></div>
                            <div class="form-group"><label>ขอบล่าง (px)</label><input type="number" id="bill-margin-bottom" class="form-control" value="20" onchange="updateBillPreview()" /></div>
                            <div class="form-group"><label>ขอบซ้าย (px)</label><input type="number" id="bill-margin-left" class="form-control" value="20" onchange="updateBillPreview()" /></div>
                            <div class="form-group"><label>ขอบขวา (px)</label><input type="number" id="bill-margin-right" class="form-control" value="20" onchange="updateBillPreview()" /></div>
                        </div>
                    </div>

                    <!-- Template Management -->
                    <div class="bill-section">
                        <div class="bill-section-title"><i class="fas fa-copy"></i> จัดการเทมเพลต</div>
                        <div style="display:flex;flex-wrap:wrap;gap:8px;margin-bottom:10px;">
                            <button class="btn btn-secondary" style="padding:6px 14px;font-size:0.8rem;" onclick="saveBillTemplate()"><i class="fas fa-save"></i> บันทึกเทมเพลต</button>
                            <button class="btn btn-secondary" style="padding:6px 14px;font-size:0.8rem;" onclick="resetBillToDefault()"><i class="fas fa-undo"></i> รีเซ็ตค่าเริ่มต้น</button>
                            <button class="btn btn-secondary" style="padding:6px 14px;font-size:0.8rem;" onclick="setCurrentAsDefault()"><i class="fas fa-star"></i> ตั้งเป็นค่าเริ่มต้น</button>
                        </div>
                        <div id="bill-template-list" style="display:flex;flex-wrap:wrap;gap:8px;margin-top:6px;"></div>
                    </div>
                </div>

                <!-- Preview -->
                <div class="bill-preview-wrap">
                    <div class="preview-label"><i class="fas fa-eye"></i> ตัวอย่างใบเสร็จ (Real-time Preview)</div>
                    <div id="bill-preview-content">
                        <!-- Rendered by JS -->
                    </div>
                </div>
            </div>
        </section>

        <!-- ===== SETTINGS ===== -->
        <section id="settings" class="page">
            <div class="header-flex">
                <h2 class="page-title">ตั้งค่าร้านค้า</h2>
                <button class="btn btn-success" onclick="saveDataToFile()"><i class="fas fa-save"></i> บันทึกข้อมูล</button>
            </div>

            <div class="card-panel" style="max-width:600px;">
                <h3 style="font-size:1.1rem;color:var(--primary);margin-bottom:15px;border-bottom:1px solid var(--border);padding-bottom:10px;"><i class="fas fa-store"></i> ข้อมูลร้านค้า</h3>
                <div style="display:flex;flex-direction:column;gap:15px;">
                    <div>
                        <label style="font-size:0.9rem;color:var(--text-muted);display:block;margin-bottom:6px;font-weight:500;">ชื่อร้านค้า</label>
                        <input type="text" id="store-name-input" class="form-control" placeholder="ชื่อร้าน..." />
                        <small style="color:var(--text-muted);margin-top:4px;display:block;">ชื่อร้านจะแสดงในใบเสร็จ</small>
                    </div>
                    <button class="btn btn-primary" onclick="saveStoreSettings()" style="width:fit-content;"><i class="fas fa-save"></i> บันทึกข้อมูล</button>
                </div>
            </div>

            <div class="card-panel" style="max-width:600px;margin-top:20px;">
                <h3 style="font-size:1.1rem;color:var(--primary);margin-bottom:15px;border-bottom:1px solid var(--border);padding-bottom:10px;"><i class="fas fa-file-alt"></i> การจัดการข้อมูล</h3>
                <div style="display:flex;flex-wrap:wrap;gap:12px;">
                    <button class="btn btn-primary" onclick="saveDataToFile()"><i class="fas fa-download"></i> ส่งออกข้อมูล (.txt)</button>
                    <button class="btn btn-secondary" onclick="document.getElementById('file-import-input-settings').click()"><i class="fas fa-upload"></i> นำเข้าข้อมูล (.txt)</button>
                    <input type="file" id="file-import-input-settings" style="display:none;" accept=".txt" onchange="importDataFromFile(event)" />
                    <button class="btn btn-secondary" onclick="resetAllData()" style="color:var(--danger);"><i class="fas fa-trash-alt"></i> รีเซ็ตข้อมูลทั้งหมด</button>
                </div>
                <div style="margin-top:12px;font-size:0.85rem;color:var(--text-muted);">
                    <span>สถานะ: </span><span id="settings-file-status">พร้อมใช้งาน</span>
                </div>
            </div>
        </section>

    </main>

    <!-- ========== BOTTOM NAV ========== -->
    <nav class="bottom-nav">
        <a class="nav-item active" onclick="switchPage('home', this)"><i class="fas fa-th-large fa-lg"></i><span>แคตตาล็อก</span></a>
        <a class="nav-item" onclick="switchPage('pos', this)"><i class="fas fa-cash-register fa-lg"></i><span>POS</span></a>
        <a class="nav-item" onclick="switchPage('stock', this)"><i class="fas fa-boxes fa-lg"></i><span>สต๊อก</span></a>
        <a class="nav-item" onclick="switchPage('history', this)"><i class="fas fa-history fa-lg"></i><span>ประวัติ</span></a>
        <a class="nav-item" onclick="switchPage('bill', this)"><i class="fas fa-receipt fa-lg"></i><span>บิล</span></a>
        <a class="nav-item" onclick="switchPage('settings', this)"><i class="fas fa-cog fa-lg"></i><span>ตั้งค่า</span></a>
    </nav>

    <!-- ========== DELETE CONFIRMATION MODAL ========== -->
    <div id="delete-confirm-modal" class="modal">
        <div class="modal-content">
            <h3 style="color:var(--danger);margin-bottom:8px;"><i class="fas fa-exclamation-triangle"></i> ยืนยันการลบสินค้า</h3>
            <p style="color:var(--text-muted);">คุณแน่ใจว่าต้องการลบสินค้านี้? การกระทำนี้ไม่สามารถย้อนกลับได้</p>
            <div class="product-preview" id="delete-product-preview">
                <img id="delete-product-img" src="" alt="รูปสินค้า" style="display:none;" />
                <div class="info">
                    <div class="name" id="delete-product-name">ชื่อสินค้า</div>
                    <div class="detail" id="delete-product-detail">รายละเอียดเพิ่มเติม</div>
                </div>
            </div>
            <div class="modal-actions">
                <button class="btn btn-secondary" onclick="closeDeleteModal()">ยกเลิก</button>
                <button class="btn btn-danger" onclick="confirmDeleteProduct()">ยืนยันการลบ</button>
            </div>
        </div>
    </div>

    <!-- ========== RECEIPT MODAL ========== -->
    <div id="receipt-modal" class="modal">
        <div class="modal-content modal-content-wide">
            <div class="header-flex" style="border-bottom:1px solid var(--border);padding-bottom:12px;margin-bottom:15px;">
                <h3 style="font-size:1.1rem;"><i class="fas fa-receipt"></i> ใบเสร็จรับเงิน</h3>
                <div style="display:flex;gap:8px;">
                    <button class="btn btn-secondary" style="padding:6px 12px;font-size:0.8rem;" onclick="printReceiptFromModal()"><i class="fas fa-print"></i> พิมพ์</button>
                    <button class="btn btn-icon btn-secondary" onclick="closeModal('receipt-modal')"><i class="fas fa-times"></i></button>
                </div>
            </div>
            <div id="receipt-content" style="background:white;padding:20px;color:#000;font-family:monospace;border-radius:6px;max-width:500px;margin:0 auto;"></div>
            <button class="btn btn-primary" style="width:100%;justify-content:center;margin-top:15px;" onclick="downloadReceipt()"><i class="fas fa-download"></i> ดาวน์โหลด PNG</button>
        </div>
    </div>

    <!-- ========== TOAST ========== -->
    <div id="toast-container"></div>

    <!-- ========== SCRIPT ========== -->
    <script>
        // ========================================================================
        //  DATABASE
        // ========================================================================
        const DB_KEY = 'pokemon_tcg_pos_pro_db_v3';
        const STORE_NAME_KEY = 'pokemon_tcg_store_name';
        const BILL_SETTINGS_KEY = 'pokemon_tcg_bill_settings';

        let db = {
            products: [],
            cart: [],
            orders: [],
            meta: {
                elements: ['พืช', 'ไฟ', 'น้ำ', 'สายฟ้า', 'พลังจิต', 'ต่อสู้', 'ความมืด', 'โลหะ', 'ไร้สี'],
                categories: ['โปเกมอน V', 'โปเกมอน VMAX', 'โปเกมอน VSTAR', 'โปเกมอน ex', 'เทรนเนอร์', 'ไอเท็ม', 'พลังงาน'],
                rarities: ['Common', 'Uncommon', 'Rare', 'Ultra Rare', 'Secret Rare']
            },
            billSettings: null // loaded from localStorage
        };

        let billSettings = {
            storeName: 'TCG SHOP POS',
            storeAddress: '123 Main St, Bangkok, Thailand',
            storePhone: '02-123-4567',
            storeLogo: '',
            headerMessage: 'ขอบคุณที่ใช้บริการ',
            fontSize: 'medium',
            primaryColor: '#E3350D',
            showUnitPrice: true,
            showQty: true,
            showTotal: true,
            showImg: true,
            showDecimals: true,
            thanksMsg: 'ขอบคุณที่ใช้บริการ',
            policyMsg: 'สินค้าทุกชิ้นรับประกันคุณภาพ 100%',
            showAdditional: true,
            showContact: true,
            paperSize: 'A4',
            textAlign: 'center',
            marginTop: 20,
            marginBottom: 20,
            marginLeft: 20,
            marginRight: 20,
            templates: [],
            defaultTemplate: null
        };

        // ========================================================================
        //  INIT
        // ========================================================================
        function loadDB() {
            const data = localStorage.getItem(DB_KEY);
            if (data) {
                try { db = JSON.parse(data); } catch (e) { seedMockData(); }
            } else {
                seedMockData();
            }
            // load bill settings
            const bs = localStorage.getItem(BILL_SETTINGS_KEY);
            if (bs) {
                try {
                    const parsed = JSON.parse(bs);
                    billSettings = { ...billSettings, ...parsed };
                } catch (e) {}
            }
            updateFilterDropdowns();
            renderStockMetaTags();
            loadStoreSettings();
            applyFilters();
            renderPOSProducts();
            renderCartUI();
            renderStockTable();
            renderHistoryTable();
            updateBillPreview();
            renderBillTemplates();
            updateFileStatus('saved', 'ข้อมูลโหลดจาก LocalStorage แล้ว');
        }

        function saveDB() {
            localStorage.setItem(DB_KEY, JSON.stringify(db));
            localStorage.setItem(BILL_SETTINGS_KEY, JSON.stringify(billSettings));
            updateFilterDropdowns();
            renderStockMetaTags();
            updateFileStatus('saved', 'บันทึกข้อมูลลง LocalStorage แล้ว');
        }

        function seedMockData() {
            db.products = [
                { id: 'PROD_1', name: "Pikachu VMAX", element: "สายฟ้า", category: "โปเกมอน VMAX", rarity: "Ultra Rare",
                    image: "", price: 1500, cost: 900, stock: 5, status: 'พร้อมขาย', createdAt: new Date().toISOString() },
                { id: 'PROD_2', name: "Charizard VSTAR", element: "ไฟ", category: "โปเกมอน VSTAR", rarity: "Secret Rare",
                    image: "", price: 2200, cost: 1500, stock: 2, status: 'พร้อมขาย', createdAt: new Date().toISOString() },
                { id: 'PROD_3', name: "Mewtwo V", element: "พลังจิต", category: "โปเกมอน V", rarity: "Ultra Rare",
                    image: "", price: 800, cost: 500, stock: 10, status: 'พร้อมขาย', createdAt: new Date().toISOString() }
            ];
            saveDB();
        }

        function getStoreName() {
            return localStorage.getItem(STORE_NAME_KEY) || 'TCG SHOP POS';
        }

        function saveStoreSettings() {
            const val = document.getElementById('store-name-input').value.trim();
            const storeName = val || 'TCG SHOP POS';
            localStorage.setItem(STORE_NAME_KEY, storeName);
            document.getElementById('store-name-input').value = storeName;
            billSettings.storeName = storeName;
            localStorage.setItem(BILL_SETTINGS_KEY, JSON.stringify(billSettings));
            showToast('บันทึกชื่อร้านค้าเรียบร้อย');
            updateBillPreview();
        }

        function loadStoreSettings() {
            const input = document.getElementById('store-name-input');
            if (input) input.value = getStoreName();
        }

        // ========================================================================
        //  FILE SYSTEM: Export / Import .txt
        // ========================================================================
        function saveDataToFile() {
            try {
                const data = {
                    version: '3.0',
                    exportedAt: new Date().toISOString(),
                    products: db.products,
                    orders: db.orders,
                    meta: db.meta,
                    storeName: getStoreName(),
                    billSettings: billSettings
                };
                const json = JSON.stringify(data, null, 2);
                const blob = new Blob([json], { type: 'text/plain;charset=utf-8' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = `pokemon_tcg_data_${new Date().toISOString().slice(0,10)}.txt`;
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                URL.revokeObjectURL(url);
                showToast('ส่งออกข้อมูลสำเร็จ!');
                updateFileStatus('saved', `ส่งออกไฟล์ ${a.download} แล้ว`);
            } catch (e) {
                showToast('เกิดข้อผิดพลาดในการส่งออก: ' + e.message, 'danger');
                updateFileStatus('error', 'ส่งออกล้มเหลว');
            }
        }

        function importDataFromFile(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const raw = e.target.result;
                    const data = JSON.parse(raw);
                    if (!data.products || !data.orders || !data.meta) {
                        throw new Error('โครงสร้างข้อมูลไม่ถูกต้อง');
                    }
                    if (!Array.isArray(data.products) || !Array.isArray(data.orders)) {
                        throw new Error('products หรือ orders ไม่ใช่ Array');
                    }
                    db.products = data.products;
                    db.orders = data.orders;
                    if (data.meta) {
                        if (data.meta.elements) db.meta.elements = data.meta.elements;
                        if (data.meta.categories) db.meta.categories = data.meta.categories;
                        if (data.meta.rarities) db.meta.rarities = data.meta.rarities;
                    }
                    if (data.billSettings) {
                        billSettings = { ...billSettings, ...data.billSettings };
                        localStorage.setItem(BILL_SETTINGS_KEY, JSON.stringify(billSettings));
                    }
                    if (data.storeName) {
                        localStorage.setItem(STORE_NAME_KEY, data.storeName);
                    }
                    saveDB();
                    applyFilters();
                    renderPOSProducts();
                    renderCartUI();
                    renderStockTable();
                    renderHistoryTable();
                    updateBillPreview();
                    renderBillTemplates();
                    loadStoreSettings();
                    showToast('นำเข้าข้อมูลสำเร็จ!');
                    updateFileStatus('saved', `นำเข้าไฟล์ ${file.name} สำเร็จ`);
                } catch (err) {
                    showToast('นำเข้าข้อมูลล้มเหลว: ' + err.message, 'danger');
                    updateFileStatus('error', 'นำเข้าล้มเหลว');
                }
            };
            reader.readAsText(file);
            event.target.value = '';
        }

        function resetAllData() {
            if (!confirm('คุณแน่ใจว่าต้องการลบข้อมูลทั้งหมด? การกระทำนี้ไม่สามารถย้อนกลับได้!')) return;
            if (!confirm('ยืนยันอีกครั้ง: ลบข้อมูลทั้งหมดในระบบ?')) return;
            localStorage.removeItem(DB_KEY);
            localStorage.removeItem(BILL_SETTINGS_KEY);
            db.products = [];
            db.orders = [];
            db.cart = [];
            seedMockData();
            billSettings = { ...billSettings };
            localStorage.setItem(BILL_SETTINGS_KEY, JSON.stringify(billSettings));
            saveDB();
            applyFilters();
            renderPOSProducts();
            renderCartUI();
            renderStockTable();
            renderHistoryTable();
            updateBillPreview();
            renderBillTemplates();
            showToast('รีเซ็ตข้อมูลทั้งหมดเรียบร้อย');
        }

        let fileStatusTimeout = null;

        function updateFileStatus(status, msg) {
            const dot = document.getElementById('file-status-dot');
            const text = document.getElementById('file-status-text');
            const saved = document.getElementById('file-last-saved');
            if (!dot || !text) return;
            dot.className = 'status-dot ' + status;
            if (status === 'saved') {
                text.textContent = msg || 'ข้อมูลบันทึกแล้ว';
                if (saved) saved.textContent = 'ปรับปรุงล่าสุด: ' + new Date().toLocaleTimeString('th-TH');
            } else if (status === 'unsaved') {
                text.textContent = msg || 'มีการเปลี่ยนแปลง ยังไม่ได้บันทึก';
                if (saved) saved.textContent = '';
            } else {
                text.textContent = msg || 'เกิดข้อผิดพลาด';
                if (saved) saved.textContent = '';
            }
            if (fileStatusTimeout) clearTimeout(fileStatusTimeout);
            if (status === 'unsaved') {
                fileStatusTimeout = setTimeout(() => {
                    updateFileStatus('saved', 'บันทึกข้อมูลอัตโนมัติ');
                }, 5000);
            }
        }

        // ========================================================================
        //  THEME
        // ========================================================================
        function toggleTheme() {
            const body = document.body;
            const icon = document.getElementById('theme-icon');
            const text = document.getElementById('theme-text');
            if (body.getAttribute('data-theme') === 'light') {
                body.setAttribute('data-theme', 'dark');
                icon.className = 'fas fa-sun';
                text.innerText = 'On';
            } else {
                body.setAttribute('data-theme', 'light');
                icon.className = 'fas fa-moon';
                text.innerText = 'Off';
            }
        }

        // ========================================================================
        //  NAVIGATION
        // ========================================================================
        function switchPage(pageId, element) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
            const target = document.getElementById(pageId);
            if (target) target.classList.add('active');
            document.querySelectorAll(`.nav-item[onclick*="${pageId}"]`).forEach(el => el.classList.add('active'));

            if (pageId === 'home') applyFilters();
            if (pageId === 'pos') renderPOSProducts();
            if (pageId === 'stock') { renderStockTable();
                renderStockMetaTags(); }
            if (pageId === 'history') renderHistoryTable();
            if (pageId === 'settings') loadStoreSettings();
            if (pageId === 'bill') { updateBillPreview();
                renderBillTemplates(); }
        }

        // ========================================================================
        //  TOAST
        // ========================================================================
        function showToast(msg, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            toast.className = 'toast';
            toast.style.borderLeft = `4px solid var(--${type})`;
            const icon = type === 'success' ? 'fa-check-circle' : type === 'danger' ? 'fa-exclamation-circle' :
                'fa-info-circle';
            toast.innerHTML = `<i class="fas ${icon}"></i> ${msg}`;
            container.appendChild(toast);
            setTimeout(() => { toast.style.opacity = '0';
                setTimeout(() => toast.remove(), 300); }, 2800);
        }

        function openModal(id) { document.getElementById(id).style.display = 'flex'; }

        function closeModal(id) { document.getElementById(id).style.display = 'none'; }

        // ========================================================================
        //  FILTER DROPDOWNS
        // ========================================================================
        function updateFilterDropdowns() {
            const populate = (id, list, defaultText) => {
                const el = document.getElementById(id);
                if (!el) return;
                const currentVal = el.value;
                el.innerHTML = `<option value="">${defaultText}</option>` +
                    list.map(item => `<option value="${item}">${item}</option>`).join('');
                el.value = currentVal;
            };
            populate('filter-element', db.meta.elements, 'ธาตุทั้งหมด');
            populate('filter-category', db.meta.categories, 'ประเภททั้งหมด');
            populate('filter-rarity', db.meta.rarities, 'ระดับความหายาก');
            populate('pos-filter-element', db.meta.elements, 'ธาตุทั้งหมด');
            populate('pos-filter-category', db.meta.categories, 'ประเภททั้งหมด');
            populate('pos-filter-rarity', db.meta.rarities, 'ระดับความหายาก');
            populate('stock-prod-element', db.meta.elements, 'เลือกธาตุ');
            populate('stock-prod-category', db.meta.categories, 'เลือกประเภท');
            populate('stock-prod-rarity', db.meta.rarities, 'เลือกระดับความหายาก');
            populate('stock-filter-element', db.meta.elements, 'ธาตุทั้งหมด');
            populate('stock-filter-category', db.meta.categories, 'ประเภททั้งหมด');
            populate('stock-filter-rarity', db.meta.rarities, 'ระดับความหายาก');
        }

        // ========================================================================
        //  STOCK IMAGE
        // ========================================================================
        function handleStockImageUpload(e) {
            const file = e.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(ev) {
                    const result = ev.target.result;
                    document.getElementById('stock-prod-image-base64').value = result;
                    setStockImagePreview(result);
                };
                reader.readAsDataURL(file);
            }
        }

        function setStockImagePreview(src) {
            const preview = document.getElementById('stock-prod-img-preview');
            const placeholder = document.getElementById('stock-prod-img-placeholder');
            if (src) {
                preview.src = src;
                preview.style.display = 'block';
                placeholder.style.display = 'none';
            } else {
                preview.src = '';
                preview.style.display = 'none';
                placeholder.style.display = 'flex';
            }
        }

        function clearStockImage(e) {
            if (e) e.stopPropagation();
            document.getElementById('stock-prod-image-file').value = '';
            document.getElementById('stock-prod-image-base64').value = '';
            setStockImagePreview(null);
        }

        // ========================================================================
        //  DRAG & DROP SETUP (NEW)
        // ========================================================================
        function setupDragDrop() {
            const uploadBox = document.getElementById('stock-upload-box');
            if (!uploadBox) return;

            // Prevent default browser behavior for drag events
            ['dragenter', 'dragover', 'dragleave', 'drop'].forEach(eventName => {
                uploadBox.addEventListener(eventName, (e) => {
                    e.preventDefault();
                    e.stopPropagation();
                });
            });

            // Visual feedback when dragging over
            uploadBox.addEventListener('dragenter', () => {
                uploadBox.classList.add('drag-over');
            });

            uploadBox.addEventListener('dragover', () => {
                uploadBox.classList.add('drag-over');
            });

            // Remove feedback when leaving
            uploadBox.addEventListener('dragleave', () => {
                uploadBox.classList.remove('drag-over');
            });

            // Handle drop
            uploadBox.addEventListener('drop', (e) => {
                uploadBox.classList.remove('drag-over');
                const files = e.dataTransfer.files;
                if (files.length > 0) {
                    const file = files[0];
                    if (!file.type.startsWith('image/')) {
                        showToast('กรุณาลากไฟล์รูปภาพเท่านั้น', 'danger');
                        return;
                    }

                    const reader = new FileReader();
                    reader.onload = function(ev) {
                        const result = ev.target.result;
                        document.getElementById('stock-prod-image-base64').value = result;
                        setStockImagePreview(result);
                        showToast('อัปโหลดรูปภาพเรียบร้อย');
                    };
                    reader.readAsDataURL(file);
                }
            });
        }

        // ========================================================================
        //  HOME - CATALOG
        // ========================================================================
        function applyFilters() {
            const query = document.getElementById('filter-search').value.toLowerCase();
            const element = document.getElementById('filter-element').value;
            const category = document.getElementById('filter-category').value;
            const rarity = document.getElementById('filter-rarity').value;
            const sortBy = document.getElementById('filter-sort').value;

            let list = db.products.filter(p => {
                return p.name.toLowerCase().includes(query) &&
                    (!element || p.element === element) &&
                    (!category || p.category === category) &&
                    (!rarity || p.rarity === rarity);
            });

            if (sortBy === 'newest') list.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
            else if (sortBy === 'price-asc') list.sort((a, b) => a.price - b.price);
            else if (sortBy === 'price-desc') list.sort((a, b) => b.price - a.price);
            else if (sortBy === 'stock-asc') list.sort((a, b) => a.stock - b.stock);

            const container = document.getElementById('home-product-grid');
            container.innerHTML = list.map(p => `
                    <div class="product-card">
                        ${p.stock === 0 ? '<span class="badge bg-danger">หมด</span>' : `<span class="badge bg-success">คงเหลือ: ${p.stock}</span>`}
                        <div class="product-image-wrap">
                            ${p.image ? `<img src="${p.image}" class="product-image">` : '<i class="fas fa-image fa-2x" style="color:var(--text-muted);"></i>'}
                        </div>
                        <div class="product-name">${p.name}</div>
                        <div class="product-tags">
                            ${p.element ? `<span class="tag">${p.element}</span>` : ''}
                            ${p.category ? `<span class="tag">${p.category}</span>` : ''}
                            ${p.rarity ? `<span class="tag" style="color:var(--warning);">${p.rarity}</span>` : ''}
                        </div>
                        <div class="product-footer">
                            <span class="product-price">${p.price.toLocaleString()} ฿</span>
                            <div style="display:flex;gap:6px;">
                                <button class="btn btn-primary" style="padding:6px 12px;font-size:0.85rem;" onclick="addToCart('${p.id}')"><i class="fas fa-cart-plus"></i></button>
                                <button class="btn btn-secondary btn-icon" style="width:32px;height:32px;" onclick="editProduct('${p.id}')"><i class="fas fa-edit" style="font-size:0.8rem"></i></button>
                            </div>
                        </div>
                    </div>
                `).join('');
        }

        function resetFilters() {
            document.getElementById('filter-search').value = '';
            document.getElementById('filter-element').value = '';
            document.getElementById('filter-category').value = '';
            document.getElementById('filter-rarity').value = '';
            applyFilters();
        }

        // ========================================================================
        //  POS - ตัวกรองและ Grid
        // ========================================================================
        function resetPOSFilters() {
            document.getElementById('pos-filter-search').value = '';
            document.getElementById('pos-filter-element').value = '';
            document.getElementById('pos-filter-category').value = '';
            document.getElementById('pos-filter-rarity').value = '';
            document.getElementById('pos-filter-sort').value = 'newest';
            renderPOSProducts();
        }

        function renderPOSProducts() {
            const query = document.getElementById('pos-filter-search').value.toLowerCase();
            const element = document.getElementById('pos-filter-element').value;
            const category = document.getElementById('pos-filter-category').value;
            const rarity = document.getElementById('pos-filter-rarity').value;
            const sortBy = document.getElementById('pos-filter-sort').value;

            let list = db.products.filter(p => {
                return p.name.toLowerCase().includes(query) &&
                    (!element || p.element === element) &&
                    (!category || p.category === category) &&
                    (!rarity || p.rarity === rarity);
            });

            if (sortBy === 'newest') list.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
            else if (sortBy === 'price-asc') list.sort((a, b) => a.price - b.price);
            else if (sortBy === 'price-desc') list.sort((a, b) => b.price - a.price);
            else if (sortBy === 'stock-asc') list.sort((a, b) => a.stock - b.stock);

            const container = document.getElementById('pos-product-grid');
            if (list.length === 0) {
                container.innerHTML =
                    '<div style="grid-column:1/-1;text-align:center;color:var(--text-muted);padding:40px 0;">ไม่พบสินค้า</div>';
                return;
            }

            container.innerHTML = list.map(p => {
                const isOut = p.stock <= 0;
                return `
                        <div class="product-card" style="${isOut ? 'opacity:0.6;' : ''}">
                            ${isOut ? '<span class="badge bg-danger">หมด</span>' : `<span class="badge bg-success">คงเหลือ: ${p.stock}</span>`}
                            <div class="product-image-wrap">
                                ${p.image ? `<img src="${p.image}" class="product-image">` : '<i class="fas fa-image fa-2x" style="color:var(--text-muted);"></i>'}
                            </div>
                            <div class="product-name">${p.name}</div>
                            <div class="product-tags">
                                ${p.element ? `<span class="tag">${p.element}</span>` : ''}
                                ${p.category ? `<span class="tag">${p.category}</span>` : ''}
                                ${p.rarity ? `<span class="tag" style="color:var(--warning);">${p.rarity}</span>` : ''}
                            </div>
                            <div class="product-footer">
                                <span class="product-price">${p.price.toLocaleString()} ฿</span>
                                <button class="btn btn-primary" style="padding:6px 12px;font-size:0.85rem;" onclick="${isOut ? "showToast('สินค้าหมด','danger')" : `addToCart('${p.id}')`}" ${isOut ? 'disabled' : ''}>
                                    <i class="fas fa-cart-plus"></i> เพิ่ม
                                </button>
                            </div>
                        </div>
                    `;
            }).join('');
        }

        function addToCart(productId) {
            const product = db.products.find(p => p.id === productId);
            if (!product || product.stock <= 0) return showToast('สินค้าหมด', 'danger');

            const item = db.cart.find(c => c.productId === productId);
            if (item) {
                if (item.qty < product.stock) item.qty++;
                else return showToast('สต๊อกไม่พอ', 'danger');
            } else {
                db.cart.push({ ...product, productId: product.id, qty: 1 });
            }
            renderCartUI();
            showToast(`เพิ่ม ${product.name} ลงตะกร้าแล้ว`);
        }

        function renderCartUI() {
            const container = document.getElementById('pos-cart-items');
            if (db.cart.length === 0) {
                container.innerHTML =
                    '<div style="text-align:center;color:var(--text-muted);padding:50px 0;">ยังไม่มีสินค้าในตะกร้า</div>';
                return;
            }
            container.innerHTML = db.cart.map((item, idx) => `
                    <div class="cart-row">
                        <div style="width:44px;height:58px;min-width:44px;background:var(--light);border-radius:6px;overflow:hidden;border:1px solid var(--border);display:flex;align-items:center;justify-content:center;">
                            ${item.image ? `<img src="${item.image}" style="width:100%;height:100%;object-fit:cover;">` : '<i class="fas fa-image" style="color:var(--text-muted);font-size:0.9rem;"></i>'}
                        </div>
                        <div style="flex:1;overflow:hidden;">
                            <div style="font-weight:600;font-size:0.92rem;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;color:var(--text-main);">${item.name}</div>
                            <div style="font-size:0.82rem;color:var(--text-muted);">${item.price.toLocaleString()} ฿</div>
                        </div>
                        <div style="display:flex;align-items:center;gap:6px;background:var(--light);padding:4px 8px;border-radius:var(--radius-md);border:1px solid var(--border);">
                            <button class="btn btn-secondary btn-icon" style="width:24px;height:24px;padding:0;" onclick="changeQty(${idx}, -1)"><i class="fas fa-minus" style="font-size:0.65rem;"></i></button>
                            <span style="font-weight:600;font-size:0.85rem;width:22px;text-align:center;">${item.qty}</span>
                            <button class="btn btn-secondary btn-icon" style="width:24px;height:24px;padding:0;" onclick="changeQty(${idx}, 1)"><i class="fas fa-plus" style="font-size:0.65rem;"></i></button>
                        </div>
                    </div>
                `).join('');
            updatePOSCalculation();
        }

        function changeQty(idx, amount) {
            db.cart[idx].qty += amount;
            const prod = db.products.find(p => p.id === db.cart[idx].productId);
            if (db.cart[idx].qty > prod.stock) db.cart[idx].qty = prod.stock;
            if (db.cart[idx].qty <= 0) db.cart.splice(idx, 1);
            renderCartUI();
        }

        function clearCart() { db.cart = [];
            renderCartUI(); }

        function updatePOSCalculation() {
            const subtotal = db.cart.reduce((sum, item) => sum + (item.price * item.qty), 0);
            const shipping = parseFloat(document.getElementById('pos-shipping').value) || 0;
            const discount = parseFloat(document.getElementById('pos-discount').value) || 0;
            const total = Math.max(0, subtotal + shipping - discount);
            document.getElementById('pos-grand-total').innerText = total.toLocaleString() + ' ฿';
        }

        function confirmOrder() {
            if (db.cart.length === 0) return showToast('ตะกร้าว่างเปล่า', 'danger');

            const subtotal = db.cart.reduce((sum, item) => sum + (item.price * item.qty), 0);
            const totalCost = db.cart.reduce((sum, item) => sum + (item.cost * item.qty), 0);
            const shipping = parseFloat(document.getElementById('pos-shipping').value) || 0;
            const discount = parseFloat(document.getElementById('pos-discount').value) || 0;
            const total = subtotal + shipping - discount;
            const profit = (subtotal - discount) - totalCost;

            const order = {
                id: 'ORD_' + Date.now(),
                orderNumber: 'INV-' + Math.floor(100000 + Math.random() * 900000),
                items: [...db.cart],
                subtotal,
                shipping,
                discount,
                total,
                profit,
                status: 'สำเร็จ',
                createdAt: new Date().toISOString()
            };

            db.cart.forEach(item => {
                const p = db.products.find(prod => prod.id === item.productId);
                if (p) {
                    p.stock -= item.qty;
                    if (p.stock === 0) p.status = 'ขายหมด';
                }
            });

            db.orders.push(order);
            db.cart = [];
            saveDB();
            renderPOSProducts();
            renderCartUI();
            showToast('บันทึกการขายสำเร็จ');
            generateReceipt(order);
        }

        // ========================================================================
        //  RECEIPT GENERATION (with Bill Settings)
        // ========================================================================
        function generateReceipt(order) {
            const container = document.getElementById('receipt-content');
            const bs = billSettings;
            const storeName = bs.storeName || getStoreName();

            let itemsHtml = order.items.map(i => {
                const showImg = bs.showImg !== false;
                const showUnit = bs.showUnitPrice !== false;
                const showQty = bs.showQty !== false;
                const showTotal = bs.showTotal !== false;
                const decimals = bs.showDecimals !== false;

                const fmt = (v) => decimals ? v.toFixed(2) : Math.round(v).toString();

                return `
                        <div style="display:flex;align-items:center;gap:10px;margin-bottom:8px;border-bottom:1px dotted #e5e7eb;padding-bottom:6px;">
                            ${showImg ? `<div style="width:32px;height:42px;flex-shrink:0;background:#f3f4f6;border-radius:4px;overflow:hidden;display:flex;align-items:center;justify-content:center;border:1px solid #e5e7eb;">
                                ${i.image ? `<img src="${i.image}" style="width:100%;height:100%;object-fit:cover;">` : '<i class="fas fa-image" style="color:#9ca3af;font-size:0.7rem;"></i>'}
                            </div>` : ''}
                            <div style="flex:1;overflow:hidden;">
                                <div style="font-weight:600;font-size:0.85rem;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;color:#111;">${i.name}</div>
                                <div style="font-size:0.75rem;color:#6b7280;">
                                    ${showUnit ? `${fmt(i.price)} ฿` : ''} ${showQty ? `x ${i.qty}` : ''}
                                </div>
                            </div>
                            ${showTotal ? `<div style="font-weight:600;font-size:0.85rem;color:#111;font-family:monospace;">${fmt(i.price * i.qty)}</div>` : ''}
                        </div>
                    `;
            }).join('');

            const fmt2 = (v) => (bs.showDecimals !== false) ? v.toFixed(2) : Math.round(v).toString();

            container.innerHTML = `
                    <div style="text-align:${bs.textAlign || 'center'};border-bottom:1px dashed #000;padding-bottom:10px;margin-bottom:12px;color:#000;">
                        ${bs.storeLogo ? `<img src="${bs.storeLogo}" style="max-width:120px;max-height:60px;object-fit:contain;margin-bottom:6px;display:block;margin-left:auto;margin-right:auto;">` : ''}
                        <strong style="font-size:${bs.fontSize === 'large' ? '1.4rem' : bs.fontSize === 'small' ? '0.9rem' : '1.1rem'};text-transform:uppercase;color:${bs.primaryColor || '#E3350D'};">${storeName}</strong><br>
                        ${bs.storeAddress ? `<small style="color:#555;">${bs.storeAddress}</small><br>` : ''}
                        ${bs.storePhone ? `<small style="color:#555;">${bs.storePhone}</small><br>` : ''}
                        ${bs.headerMessage ? `<small style="color:#888;">${bs.headerMessage}</small><br>` : ''}
                        <small style="color:#555;">${order.orderNumber}</small><br>
                        <small style="color:#555;">${new Date(order.createdAt).toLocaleString('th-TH')}</small>
                    </div>
                    <div style="margin-bottom:10px;color:#000;">
                        ${itemsHtml}
                    </div>
                    <div style="border-top:1px dashed #000;padding-top:10px;font-size:0.88rem;color:#000;">
                        <div style="display:flex;justify-content:space-between;margin-bottom:2px;"><span>ค่าจัดส่ง:</span><span>${fmt2(order.shipping)} ฿</span></div>
                        <div style="display:flex;justify-content:space-between;margin-bottom:2px;"><span>ส่วนลด:</span><span>-${fmt2(order.discount)} ฿</span></div>
                        <div style="display:flex;justify-content:space-between;font-weight:bold;margin-top:6px;font-size:1.05rem;border-top:1px solid #000;padding-top:6px;">
                            <span>ยอดรวมสุทธิ:</span><span style="color:${bs.primaryColor || '#E3350D'};">${fmt2(order.total)} ฿</span>
                        </div>
                    </div>
                    ${bs.showAdditional !== false ? `<div style="text-align:center;font-size:0.8rem;color:#555;margin-top:10px;border-top:1px dashed #aaa;padding-top:10px;">
                        ${bs.thanksMsg || 'ขอบคุณที่ใช้บริการ'}
                        ${bs.policyMsg ? `<br><small>${bs.policyMsg}</small>` : ''}
                    </div>` : ''}
                    ${bs.showContact !== false ? `<div style="text-align:center;font-size:0.7rem;color:#999;margin-top:6px;">
                        ${bs.storeAddress || ''} ${bs.storePhone ? '| ' + bs.storePhone : ''}
                    </div>` : ''}
                `;
            openModal('receipt-modal');
        }

        function downloadReceipt() {
            const el = document.querySelector('#receipt-content');
            if (!el) return;
            html2canvas(el, { scale: 2, backgroundColor: '#ffffff' }).then(canvas => {
                const link = document.createElement('a');
                link.download = `Receipt_${Date.now()}.png`;
                link.href = canvas.toDataURL();
                link.click();
            });
        }

        function printReceiptFromModal() {
            const content = document.querySelector('#receipt-content');
            if (!content) return;
            const win = window.open('', '_blank', 'width=600,height=800');
            if (!win) return showToast('กรุณาอนุญาต pop-up', 'danger');
            win.document.write(
                `<html><head><title>ใบเสร็จ</title><style>body{font-family:monospace;padding:20px;margin:0;background:#fff;color:#000;}</style></head><body>${content.innerHTML}</body></html>`
                );
            win.document.close();
            win.print();
        }

        // ========================================================================
        //  STOCK TABLE
        // ========================================================================
        function resetStockFilters() {
            document.getElementById('stock-filter-search').value = '';
            document.getElementById('stock-filter-element').value = '';
            document.getElementById('stock-filter-category').value = '';
            document.getElementById('stock-filter-rarity').value = '';
            document.getElementById('stock-filter-sort').value = 'newest';
            renderStockTable();
        }

        // ---- ฟังก์ชันลบสินค้าแบบ Modal (แทน confirm) ----
        let deleteTargetId = null;

        function openDeleteModal(productId) {
            const product = db.products.find(p => p.id === productId);
            if (!product) return showToast('ไม่พบสินค้า', 'danger');

            deleteTargetId = productId;
            document.getElementById('delete-product-name').textContent = product.name;
            // แสดงรายละเอียดเพิ่มเติม
            const detail = document.getElementById('delete-product-detail');
            detail.textContent = `ธาตุ: ${product.element || '-'} | ประเภท: ${product.category || '-'} | ราคา: ${product.price.toLocaleString()} ฿`;
            // รูปภาพ
            const img = document.getElementById('delete-product-img');
            if (product.image) {
                img.src = product.image;
                img.style.display = 'block';
            } else {
                img.style.display = 'none';
            }
            openModal('delete-confirm-modal');
        }

        function closeDeleteModal() {
            closeModal('delete-confirm-modal');
            deleteTargetId = null;
        }

        function confirmDeleteProduct() {
            if (!deleteTargetId) return;
            const index = db.products.findIndex(p => p.id === deleteTargetId);
            if (index === -1) {
                showToast('ไม่พบสินค้า', 'danger');
                closeDeleteModal();
                return;
            }
            db.products.splice(index, 1);
            saveDB();
            renderStockTable();
            applyFilters();
            renderPOSProducts();
            showToast('ลบสินค้าเรียบร้อย');
            closeDeleteModal();
        }

        // ฟังก์ชันลบแบบเดิม (เปลี่ยนเป็นการเรียกใช้ Modal)
        function deleteProduct(id) {
            openDeleteModal(id);
        }

        function renderStockTable() {
            const query = (document.getElementById('stock-filter-search')?.value || '').toLowerCase();
            const element = document.getElementById('stock-filter-element')?.value || '';
            const category = document.getElementById('stock-filter-category')?.value || '';
            const rarity = document.getElementById('stock-filter-rarity')?.value || '';
            const sortBy = document.getElementById('stock-filter-sort')?.value || 'newest';

            let list = db.products.filter(p => {
                return p.name.toLowerCase().includes(query) &&
                    (!element || p.element === element) &&
                    (!category || p.category === category) &&
                    (!rarity || p.rarity === rarity);
            });

            if (sortBy === 'newest') list.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
            else if (sortBy === 'price-asc') list.sort((a, b) => a.price - b.price);
            else if (sortBy === 'price-desc') list.sort((a, b) => b.price - a.price);
            else if (sortBy === 'stock-asc') list.sort((a, b) => a.stock - b.stock);

            const tbody = document.getElementById('stock-table-body');
            if (list.length === 0) {
                tbody.innerHTML =
                    `<tr><td colspan="8" style="text-align:center;color:var(--text-muted);padding:30px;">ไม่พบสินค้า</td></tr>`;
                return;
            }
            tbody.innerHTML = list.map(p => `
                    <tr>
                        <td><div class="product-image-wrap" style="width:42px;height:58px;margin-bottom:0;">${p.image ? `<img src="${p.image}" class="product-image">` : '<i class="fas fa-image" style="font-size:0.8rem;color:var(--text-muted);"></i>'}</div></td>
                        <td><strong>${p.name}</strong></td>
                        <td><span class="tag">${p.element || '-'}</span> <span class="tag">${p.category || '-'}</span> <span class="tag" style="color:var(--warning);">${p.rarity || '-'}</span></td>
                        <td style="font-weight:600;color:var(--primary);">${p.price.toLocaleString()} ฿</td>
                        <td>${p.cost.toLocaleString()} ฿</td>
                        <td><strong>${p.stock}</strong></td>
                        <td><span class="badge" style="position:static;background:${p.stock > 0 ? 'var(--success)' : 'var(--danger)'};">${p.status}</span></td>
                        <td style="text-align:right;">
                            <button class="btn btn-secondary btn-icon" onclick="editProduct('${p.id}')" title="แก้ไข"><i class="fas fa-edit"></i></button>
                            <button class="btn btn-secondary btn-icon" onclick="deleteProduct('${p.id}')" title="ลบ" style="color:var(--danger);"><i class="fas fa-trash"></i></button>
                        </td>
                    </tr>
                `).join('');
        }

        function resetStockForm() {
            document.getElementById('stock-product-form').reset();
            document.getElementById('stock-prod-id').value = '';
            document.getElementById('stock-prod-image-base64').value = '';
            document.getElementById('stock-prod-image-file').value = '';
            setStockImagePreview(null);
            document.getElementById('stock-form-title').innerHTML = '<i class="fas fa-plus-circle"></i> เพิ่มสินค้าใหม่';
        }

        function editProduct(id) {
            const p = db.products.find(x => x.id === id);
            if (!p) return;
            switchPage('stock', document.querySelector('.nav-item[onclick*="stock"]'));
            updateFilterDropdowns();
            document.getElementById('stock-prod-id').value = p.id;
            document.getElementById('stock-prod-name').value = p.name;
            document.getElementById('stock-prod-element').value = p.element || '';
            document.getElementById('stock-prod-category').value = p.category || '';
            document.getElementById('stock-prod-rarity').value = p.rarity || '';
            document.getElementById('stock-prod-cost').value = p.cost;
            document.getElementById('stock-prod-price').value = p.price;
            document.getElementById('stock-prod-stock').value = p.stock;
            document.getElementById('stock-prod-status').value = p.status;
            document.getElementById('stock-prod-image-base64').value = p.image || '';
            setStockImagePreview(p.image || null);
            document.getElementById('stock-form-title').innerHTML = '<i class="fas fa-edit"></i> แก้ไขสินค้า';
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ================================================================
        //  FIXED: saveProductFromStock - Reset filters after saving
        // ================================================================
        function saveProductFromStock(e) {
            e.preventDefault();
            const id = document.getElementById('stock-prod-id').value;
            const imgBase64 = document.getElementById('stock-prod-image-base64').value;
            const data = {
                name: document.getElementById('stock-prod-name').value,
                element: document.getElementById('stock-prod-element').value,
                category: document.getElementById('stock-prod-category').value,
                rarity: document.getElementById('stock-prod-rarity').value,
                cost: parseFloat(document.getElementById('stock-prod-cost').value),
                price: parseFloat(document.getElementById('stock-prod-price').value),
                stock: parseInt(document.getElementById('stock-prod-stock').value),
                status: document.getElementById('stock-prod-status').value
            };
            if (!id) {
                db.products.unshift({
                    id: 'PROD_' + Date.now(),
                    ...data,
                    image: imgBase64,
                    createdAt: new Date().toISOString()
                });
                showToast('เพิ่มสินค้าเรียบร้อย');
            } else {
                const idx = db.products.findIndex(x => x.id === id);
                if (idx !== -1) {
                    db.products[idx] = { ...db.products[idx], ...data, image: imgBase64 || db.products[idx].image };
                    showToast('อัปเดตสินค้าเรียบร้อย');
                }
            }
            saveDB();
            resetStockForm();

            // ===== FIX: Reset stock filters to show all products =====
            resetStockFilters(); // This will clear filters and call renderStockTable()

            // Update catalog and POS pages
            applyFilters();
            renderPOSProducts();
        }

        // ========================================================================
        //  STOCK META TAGS
        // ========================================================================
        function renderStockMetaTags() {
            const renderTags = (type, containerId) => {
                const container = document.getElementById(containerId);
                if (!container) return;
                container.innerHTML = db.meta[type].map((item, idx) => `
                        <span class="tag" style="display:inline-flex;align-items:center;gap:6px;padding:4px 10px;">
                            ${item} 
                            <i class="fas fa-times" style="cursor:pointer;color:var(--danger);" onclick="deleteMetaOptionStock('${type}', ${idx})"></i>
                        </span>
                    `).join('');
            };
            renderTags('elements', 'stock-elements-tags');
            renderTags('categories', 'stock-categories-tags');
            renderTags('rarities', 'stock-rarities-tags');
        }

        function addMetaOptionStock(type) {
            const map = {
                elements: 'stock-new-element-input',
                categories: 'stock-new-category-input',
                rarities: 'stock-new-rarity-input'
            };
            const inputId = map[type];
            const val = document.getElementById(inputId).value.trim();
            if (!val) return;
            if (db.meta[type].includes(val)) return showToast('มีข้อมูลนี้อยู่แล้ว', 'danger');
            db.meta[type].push(val);
            document.getElementById(inputId).value = '';
            saveDB();
            renderStockMetaTags();
            showToast('เพิ่มตัวเลือกเรียบร้อย');
        }

        function deleteMetaOptionStock(type, idx) {
            if (db.meta[type].length <= 1) return showToast('ต้องเหลือไว้อย่างน้อย 1 รายการ', 'danger');
            db.meta[type].splice(idx, 1);
            saveDB();
            renderStockMetaTags();
            showToast('ลบรายการเรียบร้อย');
        }

        // ========================================================================
        //  HISTORY
        // ========================================================================
        function renderHistoryTable() {
            const totalSales = db.orders.reduce((sum, o) => sum + o.total, 0);
            const totalProfit = db.orders.reduce((sum, o) => sum + o.profit, 0);
            const totalOrders = db.orders.length;

            document.getElementById('stat-total-sales').innerText = totalSales.toLocaleString() + ' ฿';
            document.getElementById('stat-total-profit').innerText = '+' + totalProfit.toLocaleString() + ' ฿';
            document.getElementById('stat-total-orders').innerText = totalOrders.toLocaleString() + ' บิล';

            const tbody = document.getElementById('history-table-body');
            const sorted = [...db.orders].sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));

            if (sorted.length === 0) {
                tbody.innerHTML =
                    `<tr><td colspan="6" style="text-align:center;color:var(--text-muted);padding:30px;">ยังไม่มีประวัติการขาย</td></tr>`;
                return;
            }
            tbody.innerHTML = sorted.map(o => `
                    <tr>
                        <td><strong>${o.orderNumber}</strong></td>
                        <td>${new Date(o.createdAt).toLocaleString('th-TH')}</td>
                        <td>${o.total.toLocaleString()} ฿</td>
                        <td style="color:var(--success);">+${o.profit.toLocaleString()} ฿</td>
                        <td><span class="badge" style="position:static;background:var(--success);">${o.status}</span></td>
                        <td style="text-align:right;"><button class="btn btn-secondary btn-icon" onclick="viewReceiptHistory('${o.id}')"><i class="fas fa-file-invoice"></i></button></td>
                    </tr>
                `).join('');
        }

        function viewReceiptHistory(orderId) {
            const order = db.orders.find(o => o.id === orderId);
            if (order) generateReceipt(order);
        }

        // ========================================================================
        //  BILL CUSTOMIZATION
        // ========================================================================
        function getBillSettingsFromUI() {
            return {
                storeName: document.getElementById('bill-store-name').value || billSettings.storeName,
                storeAddress: document.getElementById('bill-store-address').value || billSettings.storeAddress,
                storePhone: document.getElementById('bill-store-phone').value || billSettings.storePhone,
                storeLogo: document.getElementById('bill-store-logo').value || billSettings.storeLogo,
                headerMessage: document.getElementById('bill-header-msg').value || billSettings.headerMessage,
                fontSize: document.getElementById('bill-font-size').value,
                primaryColor: document.getElementById('bill-primary-color').value,
                showUnitPrice: document.getElementById('bill-show-unit-price').checked,
                showQty: document.getElementById('bill-show-qty').checked,
                showTotal: document.getElementById('bill-show-total').checked,
                showImg: document.getElementById('bill-show-img').checked,
                showDecimals: document.getElementById('bill-show-decimals').checked,
                thanksMsg: document.getElementById('bill-thanks-msg').value || billSettings.thanksMsg,
                policyMsg: document.getElementById('bill-policy-msg').value || billSettings.policyMsg,
                showAdditional: document.getElementById('bill-show-additional').checked,
                showContact: document.getElementById('bill-show-contact').checked,
                paperSize: document.getElementById('bill-paper-size').value,
                textAlign: document.getElementById('bill-text-align').value,
                marginTop: parseInt(document.getElementById('bill-margin-top').value) || 20,
                marginBottom: parseInt(document.getElementById('bill-margin-bottom').value) || 20,
                marginLeft: parseInt(document.getElementById('bill-margin-left').value) || 20,
                marginRight: parseInt(document.getElementById('bill-margin-right').value) || 20,
                templates: billSettings.templates || [],
                defaultTemplate: billSettings.defaultTemplate || null
            };
        }

        function applyBillSettingsToUI(settings) {
            const s = settings || billSettings;
            document.getElementById('bill-store-name').value = s.storeName || '';
            document.getElementById('bill-store-address').value = s.storeAddress || '';
            document.getElementById('bill-store-phone').value = s.storePhone || '';
            document.getElementById('bill-store-logo').value = s.storeLogo || '';
            document.getElementById('bill-header-msg').value = s.headerMessage || '';
            document.getElementById('bill-font-size').value = s.fontSize || 'medium';
            document.getElementById('bill-primary-color').value = s.primaryColor || '#E3350D';
            document.getElementById('bill-show-unit-price').checked = s.showUnitPrice !== false;
            document.getElementById('bill-show-qty').checked = s.showQty !== false;
            document.getElementById('bill-show-total').checked = s.showTotal !== false;
            document.getElementById('bill-show-img').checked = s.showImg !== false;
            document.getElementById('bill-show-decimals').checked = s.showDecimals !== false;
            document.getElementById('bill-thanks-msg').value = s.thanksMsg || '';
            document.getElementById('bill-policy-msg').value = s.policyMsg || '';
            document.getElementById('bill-show-additional').checked = s.showAdditional !== false;
            document.getElementById('bill-show-contact').checked = s.showContact !== false;
            document.getElementById('bill-paper-size').value = s.paperSize || 'A4';
            document.getElementById('bill-text-align').value = s.textAlign || 'center';
            document.getElementById('bill-margin-top').value = s.marginTop || 20;
            document.getElementById('bill-margin-bottom').value = s.marginBottom || 20;
            document.getElementById('bill-margin-left').value = s.marginLeft || 20;
            document.getElementById('bill-margin-right').value = s.marginRight || 20;
        }

        function updateBillPreview() {
            const settings = getBillSettingsFromUI();
            const storeNameFromSettings = getStoreName();
            if (!settings.storeName) settings.storeName = storeNameFromSettings;

            const preview = document.getElementById('bill-preview-content');
            if (!preview) return;

            const bs = settings;
            const fmt = (v) => bs.showDecimals !== false ? v.toFixed(2) : Math.round(v).toString();

            const mockItems = [
                { name: 'Pikachu VMAX', price: 1500, qty: 2, image: '' },
                { name: 'Charizard VSTAR', price: 2200, qty: 1, image: '' }
            ];

            let itemsHtml = mockItems.map(i => {
                const showImg = bs.showImg !== false;
                const showUnit = bs.showUnitPrice !== false;
                const showQty = bs.showQty !== false;
                const showTotal = bs.showTotal !== false;
                return `
                        <div style="display:flex;align-items:center;gap:8px;padding:4px 0;border-bottom:1px dotted #e5e7eb;">
                            ${showImg ? `<div style="width:28px;height:38px;flex-shrink:0;background:#f3f4f6;border-radius:4px;overflow:hidden;display:flex;align-items:center;justify-content:center;border:1px solid #e5e7eb;">
                                <i class="fas fa-image" style="color:#9ca3af;font-size:0.6rem;"></i>
                            </div>` : ''}
                            <div style="flex:1;overflow:hidden;">
                                <div style="font-weight:600;font-size:0.82rem;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;color:#111;">${i.name}</div>
                                <div style="font-size:0.7rem;color:#6b7280;">
                                    ${showUnit ? `${fmt(i.price)} ฿` : ''} ${showQty ? `x ${i.qty}` : ''}
                                </div>
                            </div>
                            ${showTotal ? `<div style="font-weight:600;font-size:0.82rem;color:#111;font-family:monospace;">${fmt(i.price * i.qty)}</div>` : ''}
                        </div>
                    `;
            }).join('');

            const storeName = bs.storeName || getStoreName();
            const align = bs.textAlign || 'center';
            const fontSizeClass = bs.fontSize === 'large' ? '1.2rem' : bs.fontSize === 'small' ? '0.8rem' : '1rem';

            preview.innerHTML = `
                    <div style="font-size:${fontSizeClass};font-family:'Kanit',monospace;padding:${bs.marginTop}px ${bs.marginRight}px ${bs.marginBottom}px ${bs.marginLeft}px;color:#000;">
                        <div style="text-align:${align};border-bottom:1px dashed #aaa;padding-bottom:10px;margin-bottom:10px;">
                            ${bs.storeLogo ? `<img src="${bs.storeLogo}" style="max-width:100px;max-height:50px;object-fit:contain;margin-bottom:4px;display:block;margin-left:${align === 'center' ? 'auto' : align === 'right' ? 'auto' : '0'};margin-right:${align === 'center' ? 'auto' : align === 'left' ? 'auto' : '0'};">
                            ` : ''}
                            <div style="font-weight:700;font-size:${bs.fontSize === 'large' ? '1.4em' : bs.fontSize === 'small' ? '0.9em' : '1.1em'};color:${bs.primaryColor || '#E3350D'};">${storeName}</div>
                            ${bs.storeAddress ? `<div style="font-size:0.75em;color:#555;">${bs.storeAddress}</div>` : ''}
                            ${bs.storePhone ? `<div style="font-size:0.75em;color:#555;">${bs.storePhone}</div>` : ''}
                            ${bs.headerMessage ? `<div style="font-size:0.7em;color:#888;">${bs.headerMessage}</div>` : ''}
                            <div style="font-size:0.7em;color:#555;margin-top:2px;">INV-PREVIEW-001</div>
                            <div style="font-size:0.7em;color:#555;">${new Date().toLocaleString('th-TH')}</div>
                        </div>
                        <div style="margin-bottom:8px;">
                            ${itemsHtml}
                        </div>
                        <div style="border-top:1px dashed #aaa;padding-top:8px;font-size:0.85em;">
                            <div style="display:flex;justify-content:space-between;"><span>ค่าจัดส่ง:</span><span>50.00 ฿</span></div>
                            <div style="display:flex;justify-content:space-between;"><span>ส่วนลด:</span><span>0.00 ฿</span></div>
                            <div style="display:flex;justify-content:space-between;font-weight:700;margin-top:4px;font-size:1.05em;border-top:1px solid #000;padding-top:4px;">
                                <span>ยอดรวมสุทธิ:</span><span style="color:${bs.primaryColor || '#E3350D'};">5,200.00 ฿</span>
                            </div>
                        </div>
                        ${bs.showAdditional !== false ? `<div style="text-align:center;font-size:0.75em;color:#555;margin-top:10px;border-top:1px dashed #aaa;padding-top:8px;">
                            ${bs.thanksMsg || 'ขอบคุณที่ใช้บริการ'}
                            ${bs.policyMsg ? `<br><small>${bs.policyMsg}</small>` : ''}
                        </div>` : ''}
                        ${bs.showContact !== false ? `<div style="text-align:center;font-size:0.65em;color:#999;margin-top:4px;">
                            ${bs.storeAddress || ''} ${bs.storePhone ? '| ' + bs.storePhone : ''}
                        </div>` : ''}
                    </div>
                `;
        }

        function previewBillModal() {
            const settings = getBillSettingsFromUI();
            const mockOrder = {
                orderNumber: 'INV-PREVIEW-001',
                items: [
                    { name: 'Pikachu VMAX', price: 1500, qty: 2, image: '', cost: 900 },
                    { name: 'Charizard VSTAR', price: 2200, qty: 1, image: '', cost: 1500 }
                ],
                subtotal: 5200,
                shipping: 50,
                discount: 0,
                total: 5250,
                profit: 2800,
                status: 'สำเร็จ',
                createdAt: new Date().toISOString()
            };
            const oldSettings = { ...billSettings };
            billSettings = { ...billSettings, ...settings };
            generateReceipt(mockOrder);
            billSettings = oldSettings;
        }

        function printBillPreview() {
            const preview = document.getElementById('bill-preview-content');
            if (!preview) return;
            const content = preview.innerHTML;
            const win = window.open('', '_blank', 'width=600,height=800');
            if (!win) return showToast('กรุณาอนุญาต pop-up', 'danger');
            const styles = `
                    body { font-family: 'Kanit', monospace; padding: 20px; margin: 0; background: #fff; color: #000; }
                    * { box-sizing: border-box; }
                `;
            win.document.write(
                `<html><head><title>ใบเสร็จ</title><style>${styles}</style></head><body>${content}</body></html>`);
            win.document.close();
            win.print();
        }

        // ========================================================================
        //  BILL TEMPLATES
        // ========================================================================
        function saveBillTemplate() {
            const settings = getBillSettingsFromUI();
            if (!billSettings.templates) billSettings.templates = [];
            const name = prompt('ชื่อเทมเพลต:', 'เทมเพลตของฉัน');
            if (!name) return;
            if (billSettings.templates.find(t => t.name === name)) {
                return showToast('มีชื่อเทมเพลตนี้แล้ว', 'danger');
            }
            billSettings.templates.push({
                name: name,
                settings: { ...settings }
            });
            localStorage.setItem(BILL_SETTINGS_KEY, JSON.stringify(billSettings));
            renderBillTemplates();
            showToast('บันทึกเทมเพลต "' + name + '" เรียบร้อย');
        }

        function loadBillTemplate(name) {
            const tmpl = billSettings.templates.find(t => t.name === name);
            if (!tmpl) return showToast('ไม่พบเทมเพลต', 'danger');
            applyBillSettingsToUI(tmpl.settings);
            billSettings = { ...billSettings, ...tmpl.settings };
            localStorage.setItem(BILL_SETTINGS_KEY, JSON.stringify(billSettings));
            updateBillPreview();
            renderBillTemplates();
            showToast('โหลดเทมเพลต "' + name + '" เรียบร้อย');
        }

        function deleteBillTemplate(name) {
            if (!confirm('ลบเทมเพลต "' + name + '" ?')) return;
            billSettings.templates = billSettings.templates.filter(t => t.name !== name);
            localStorage.setItem(BILL_SETTINGS_KEY, JSON.stringify(billSettings));
            renderBillTemplates();
            showToast('ลบเทมเพลต "' + name + '" เรียบร้อย');
        }

        function setCurrentAsDefault() {
            const settings = getBillSettingsFromUI();
            billSettings.defaultTemplate = null;
            billSettings = { ...billSettings, ...settings };
            localStorage.setItem(BILL_SETTINGS_KEY, JSON.stringify(billSettings));
            renderBillTemplates();
            showToast('ตั้งค่าปัจจุบันเป็นค่าเริ่มต้นเรียบร้อย');
        }

        function resetBillToDefault() {
            const defaultSettings = {
                storeName: getStoreName(),
                storeAddress: '123 Main St, Bangkok, Thailand',
                storePhone: '02-123-4567',
                storeLogo: '',
                headerMessage: 'ขอบคุณที่ใช้บริการ',
                fontSize: 'medium',
                primaryColor: '#E3350D',
                showUnitPrice: true,
                showQty: true,
                showTotal: true,
                showImg: true,
                showDecimals: true,
                thanksMsg: 'ขอบคุณที่ใช้บริการ',
                policyMsg: 'สินค้าทุกชิ้นรับประกันคุณภาพ 100%',
                showAdditional: true,
                showContact: true,
                paperSize: 'A4',
                textAlign: 'center',
                marginTop: 20,
                marginBottom: 20,
                marginLeft: 20,
                marginRight: 20,
                templates: billSettings.templates || [],
                defaultTemplate: null
            };
            billSettings = { ...defaultSettings };
            localStorage.setItem(BILL_SETTINGS_KEY, JSON.stringify(billSettings));
            applyBillSettingsToUI(billSettings);
            updateBillPreview();
            renderBillTemplates();
            showToast('รีเซ็ตเป็นค่าเริ่มต้นเรียบร้อย');
        }

        function renderBillTemplates() {
            const container = document.getElementById('bill-template-list');
            if (!container) return;
            const templates = billSettings.templates || [];
            if (templates.length === 0) {
                container.innerHTML = '<span style="color:var(--text-muted);font-size:0.85rem;">ยังไม่มีเทมเพลตที่บันทึกไว้</span>';
                return;
            }
            container.innerHTML = templates.map(t => `
                    <span class="template-badge ${billSettings.defaultTemplate === t.name ? 'active-template' : ''}" onclick="loadBillTemplate('${t.name}')">
                        <i class="fas fa-copy"></i> ${t.name}
                        ${billSettings.defaultTemplate === t.name ? ' ⭐' : ''}
                        <i class="fas fa-times" onclick="event.stopPropagation();deleteBillTemplate('${t.name}')"></i>
                    </span>
                `).join('');
        }

        // ========================================================================
        //  BILL PREVIEW AUTO-UPDATE
        // ========================================================================
        document.addEventListener('DOMContentLoaded', function() {
            const billInputs = document.querySelectorAll('#bill input, #bill select, #bill textarea');
            billInputs.forEach(el => {
                el.addEventListener('change', updateBillPreview);
                el.addEventListener('input', updateBillPreview);
            });
            applyBillSettingsToUI(billSettings);
            updateBillPreview();
            renderBillTemplates();

            const origSaveDB = saveDB;
            saveDB = function() {
                origSaveDB();
                updateFileStatus('saved', 'บันทึกข้อมูลอัตโนมัติ');
            };

            const origSaveProduct = saveProductFromStock;
            saveProductFromStock = function(e) {
                origSaveProduct(e);
                saveDB();
            };
            const origConfirmOrder = confirmOrder;
            confirmOrder = function() {
                origConfirmOrder();
                saveDB();
            };
        });

        // ========================================================================
        //  START
        // ========================================================================
        window.onload = function() {
            loadDB();
            const billInputs = document.querySelectorAll('#bill input, #bill select');
            billInputs.forEach(el => {
                el.addEventListener('change', function() {
                    const settings = getBillSettingsFromUI();
                    billSettings = { ...billSettings, ...settings };
                    localStorage.setItem(BILL_SETTINGS_KEY, JSON.stringify(billSettings));
                    updateFileStatus('unsaved', 'มีการเปลี่ยนแปลงบิล');
                });
            });
            // เรียกใช้ Drag & Drop setup
            setupDragDrop();
            updateFileStatus('saved', 'ระบบพร้อมใช้งาน');
        };
    </script>
</body>
</html>