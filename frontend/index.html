<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>California Real Estate Advisor</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --bg-primary: #0a0a0a;
            --bg-secondary: #141414;
            --bg-tertiary: #1a1a1a;
            --bg-hover: #242424;
            --text-primary: #ffffff;
            --text-secondary: #a1a1aa;
            --text-muted: #71717a;
            --accent: #10b981;
            --accent-hover: #059669;
            --accent-light: rgba(16, 185, 129, 0.1);
            --border: rgba(255, 255, 255, 0.08);
            --shadow: rgba(0, 0, 0, 0.4);
            --glass: rgba(20, 20, 20, 0.8);
            --danger: #ef4444;
            --warning: #f59e0b;
        }

        [data-theme="light"] {
            --bg-primary: #fafafa;
            --bg-secondary: #ffffff;
            --bg-tertiary: #f4f4f5;
            --bg-hover: #e4e4e7;
            --text-primary: #18181b;
            --text-secondary: #52525b;
            --text-muted: #a1a1aa;
            --accent: #059669;
            --accent-hover: #047857;
            --accent-light: rgba(5, 150, 105, 0.1);
            --border: rgba(0, 0, 0, 0.08);
            --shadow: rgba(0, 0, 0, 0.1);
            --glass: rgba(255, 255, 255, 0.85);
        }

        [data-theme="midnight"] {
            --bg-primary: #020617;
            --bg-secondary: #0f172a;
            --bg-tertiary: #1e293b;
            --bg-hover: #334155;
            --text-primary: #f8fafc;
            --text-secondary: #94a3b8;
            --text-muted: #64748b;
            --accent: #38bdf8;
            --accent-hover: #0ea5e9;
            --accent-light: rgba(56, 189, 248, 0.1);
            --border: rgba(148, 163, 184, 0.1);
            --shadow: rgba(2, 6, 23, 0.5);
            --glass: rgba(15, 23, 42, 0.85);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
        }

        *::selection {
            background: var(--accent);
            color: white;
        }

        body {
            background: var(--bg-primary);
            color: var(--text-primary);
            height: 100vh;
            overflow: hidden;
            transition: background 0.3s ease, color 0.3s ease;
        }

        /* Scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: var(--text-muted);
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: var(--text-secondary);
        }

        /* Layout */
        .app {
            display: flex;
            height: 100vh;
            width: 100vw;
        }

        /* Sidebar */
        .sidebar {
            width: 300px;
            background: var(--bg-secondary);
            border-right: 1px solid var(--border);
            display: flex;
            flex-direction: column;
            transition: all 0.3s ease;
            z-index: 100;
        }

        .sidebar-header {
            padding: 16px 20px;
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 700;
            font-size: 15px;
            color: var(--text-primary);
            letter-spacing: -0.3px;
        }

        .brand-icon {
            width: 32px;
            height: 32px;
            background: linear-gradient(135deg, var(--accent), var(--accent-hover));
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 14px;
        }

        .sidebar-actions {
            display: flex;
            gap: 6px;
        }

        .icon-btn {
            width: 32px;
            height: 32px;
            border-radius: 8px;
            border: none;
            background: transparent;
            color: var(--text-secondary);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s;
            font-size: 13px;
            position: relative;
        }

        .icon-btn:hover {
            background: var(--bg-hover);
            color: var(--text-primary);
        }

        .icon-btn.active {
            background: var(--accent-light);
            color: var(--accent);
        }

        .tooltip {
            position: absolute;
            bottom: -30px;
            left: 50%;
            transform: translateX(-50%);
            background: var(--bg-tertiary);
            color: var(--text-primary);
            padding: 4px 8px;
            border-radius: 6px;
            font-size: 11px;
            white-space: nowrap;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.2s;
            border: 1px solid var(--border);
            z-index: 1000;
        }

        .icon-btn:hover .tooltip {
            opacity: 1;
        }

        .search-box {
            padding: 12px 16px;
            position: relative;
        }

        .search-box input {
            width: 100%;
            padding: 8px 12px 8px 32px;
            border-radius: 8px;
            border: 1px solid var(--border);
            background: var(--bg-primary);
            color: var(--text-primary);
            font-size: 13px;
            outline: none;
            transition: all 0.2s;
        }

        .search-box input:focus {
            border-color: var(--accent);
            box-shadow: 0 0 0 3px var(--accent-light);
        }

        .search-box i {
            position: absolute;
            left: 26px;
            top: 50%;
            transform: translateY(-50%);
            color: var(--text-muted);
            font-size: 12px;
        }

        .new-chat-btn {
            margin: 0 16px 12px;
            padding: 10px;
            border-radius: 8px;
            border: 1px dashed var(--border);
            background: transparent;
            color: var(--text-secondary);
            font-size: 13px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            transition: all 0.2s;
            font-weight: 500;
        }

        .new-chat-btn:hover {
            border-color: var(--accent);
            color: var(--accent);
            background: var(--accent-light);
        }

        .chats-list {
            flex: 1;
            overflow-y: auto;
            padding: 0 8px;
        }

        .chat-item {
            padding: 10px 12px;
            border-radius: 8px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 2px;
            transition: all 0.2s;
            position: relative;
            group: true;
        }

        .chat-item:hover {
            background: var(--bg-hover);
        }

        .chat-item.active {
            background: var(--accent-light);
        }

        .chat-item.active .chat-title {
            color: var(--accent);
        }

        .chat-icon {
            width: 28px;
            height: 28px;
            border-radius: 6px;
            background: var(--bg-tertiary);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 11px;
            color: var(--text-muted);
            flex-shrink: 0;
        }

        .chat-info {
            flex: 1;
            min-width: 0;
        }

        .chat-title {
            font-size: 13px;
            font-weight: 500;
            color: var(--text-primary);
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .chat-meta {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-top: 2px;
        }

        .chat-time {
            font-size: 11px;
            color: var(--text-muted);
        }

        .chat-actions {
            display: flex;
            gap: 4px;
            opacity: 0;
            transition: opacity 0.2s;
        }

        .chat-item:hover .chat-actions {
            opacity: 1;
        }

        .chat-action-btn {
            width: 20px;
            height: 20px;
            border-radius: 4px;
            border: none;
            background: transparent;
            color: var(--text-muted);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 10px;
        }

        .chat-action-btn:hover {
            background: var(--bg-primary);
            color: var(--text-primary);
        }

        .sidebar-footer {
            padding: 12px 16px;
            border-top: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .user-profile {
            display: flex;
            align-items: center;
            gap: 10px;
            cursor: pointer;
            padding: 6px;
            border-radius: 8px;
            transition: background 0.2s;
        }

        .user-profile:hover {
            background: var(--bg-hover);
        }

        .avatar {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--accent), var(--accent-hover));
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: 600;
            font-size: 12px;
        }

        .user-info {
            display: flex;
            flex-direction: column;
        }

        .user-name {
            font-size: 13px;
            font-weight: 600;
            color: var(--text-primary);
        }

        .user-status {
            font-size: 11px;
            color: var(--text-muted);
        }

        /* Main Content */
        .main {
            flex: 1;
            display: flex;
            flex-direction: column;
            background: var(--bg-primary);
            position: relative;
            overflow: hidden;
        }

        .main-header {
            height: 60px;
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 24px;
            background: var(--glass);
            backdrop-filter: blur(20px);
            z-index: 50;
        }

        .header-left {
            display: flex;
            align-items: center;
            gap: 16px;
        }

        .menu-toggle {
            display: none;
            width: 32px;
            height: 32px;
            border-radius: 8px;
            border: none;
            background: transparent;
            color: var(--text-secondary);
            cursor: pointer;
            align-items: center;
            justify-content: center;
        }

        .header-title {
            font-size: 15px;
            font-weight: 600;
            color: var(--text-primary);
        }

        .header-subtitle {
            font-size: 12px;
            color: var(--text-muted);
            margin-top: 2px;
        }

        .header-right {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .incognito-badge {
            display: flex;
            align-items: center;
            gap: 6px;
            padding: 6px 12px;
            border-radius: 20px;
            background: var(--accent-light);
            color: var(--accent);
            font-size: 12px;
            font-weight: 600;
            opacity: 0;
            transform: scale(0.9);
            transition: all 0.3s ease;
        }

        .incognito-badge.show {
            opacity: 1;
            transform: scale(1);
        }

        .theme-selector {
            position: relative;
        }

        .theme-dropdown {
            position: absolute;
            top: 40px;
            right: 0;
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 8px;
            min-width: 160px;
            box-shadow: 0 10px 40px var(--shadow);
            opacity: 0;
            pointer-events: none;
            transform: translateY(-10px);
            transition: all 0.2s ease;
            z-index: 200;
        }

        .theme-dropdown.show {
            opacity: 1;
            pointer-events: all;
            transform: translateY(0);
        }

        .theme-option {
            padding: 8px 12px;
            border-radius: 8px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 13px;
            color: var(--text-secondary);
            transition: all 0.2s;
        }

        .theme-option:hover {
            background: var(--bg-hover);
            color: var(--text-primary);
        }

        .theme-option.active {
            color: var(--accent);
            background: var(--accent-light);
        }

        .theme-dot {
            width: 14px;
            height: 14px;
            border-radius: 50%;
            border: 2px solid var(--border);
        }

        /* Chat Area */
        .chat-container {
            flex: 1;
            overflow-y: auto;
            padding: 24px;
            display: flex;
            flex-direction: column;
            gap: 24px;
            scroll-behavior: smooth;
        }

        .welcome-screen {
            flex: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            max-width: 600px;
            margin: 0 auto;
            padding: 40px 20px;
        }

        .welcome-icon {
            width: 80px;
            height: 80px;
            border-radius: 24px;
            background: linear-gradient(135deg, var(--accent), var(--accent-hover));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 32px;
            color: white;
            margin-bottom: 24px;
            box-shadow: 0 20px 40px rgba(16, 185, 129, 0.2);
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }

        .welcome-title {
            font-size: 32px;
            font-weight: 700;
            margin-bottom: 12px;
            letter-spacing: -0.5px;
            background: linear-gradient(135deg, var(--text-primary), var(--text-secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .welcome-desc {
            font-size: 16px;
            color: var(--text-secondary);
            line-height: 1.6;
            margin-bottom: 32px;
        }

        .suggestions {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
            width: 100%;
        }

        .suggestion-card {
            padding: 16px;
            border-radius: 12px;
            border: 1px solid var(--border);
            background: var(--bg-secondary);
            cursor: pointer;
            transition: all 0.2s;
            text-align: left;
        }

        .suggestion-card:hover {
            border-color: var(--accent);
            transform: translateY(-2px);
            box-shadow: 0 8px 24px var(--shadow);
        }

        .suggestion-icon {
            width: 36px;
            height: 36px;
            border-radius: 10px;
            background: var(--accent-light);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--accent);
            font-size: 14px;
            margin-bottom: 10px;
        }

        .suggestion-text {
            font-size: 13px;
            font-weight: 500;
            color: var(--text-primary);
            line-height: 1.4;
        }

        /* Messages */
        .message {
            display: flex;
            gap: 16px;
            max-width: 800px;
            width: 100%;
            margin: 0 auto;
            animation: messageSlide 0.3s ease;
        }

        @keyframes messageSlide {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .message.user {
            flex-direction: row-reverse;
        }

        .message-avatar {
            width: 36px;
            height: 36px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 14px;
            flex-shrink: 0;
            margin-top: 4px;
        }

        .message.bot .message-avatar {
            background: linear-gradient(135deg, var(--accent), var(--accent-hover));
            color: white;
        }

        .message.user .message-avatar {
            background: var(--bg-tertiary);
            color: var(--text-secondary);
        }

        .message-content {
            flex: 1;
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .message.user .message-content {
            align-items: flex-end;
        }

        .message-bubble {
            padding: 14px 18px;
            border-radius: 18px;
            font-size: 14px;
            line-height: 1.6;
            color: var(--text-primary);
            position: relative;
            max-width: 100%;
            word-wrap: break-word;
        }

        .message.bot .message-bubble {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-bottom-left-radius: 4px;
        }

        .message.user .message-bubble {
            background: var(--accent);
            color: white;
            border-bottom-right-radius: 4px;
        }

        .message-time {
            font-size: 11px;
            color: var(--text-muted);
            padding: 0 4px;
        }

        .message-actions {
            display: flex;
            gap: 4px;
            opacity: 0;
            transition: opacity 0.2s;
            margin-top: 4px;
        }

        .message:hover .message-actions {
            opacity: 1;
        }

        .msg-action-btn {
            padding: 4px 8px;
            border-radius: 6px;
            border: none;
            background: transparent;
            color: var(--text-muted);
            cursor: pointer;
            font-size: 11px;
            display: flex;
            align-items: center;
            gap: 4px;
            transition: all 0.2s;
        }

        .msg-action-btn:hover {
            background: var(--bg-hover);
            color: var(--text-primary);
        }

        .typing-indicator {
            display: flex;
            gap: 4px;
            padding: 18px;
            align-items: center;
        }

        .typing-dot {
            width: 6px;
            height: 6px;
            border-radius: 50%;
            background: var(--text-muted);
            animation: typing 1.4s infinite;
        }

        .typing-dot:nth-child(2) { animation-delay: 0.2s; }
        .typing-dot:nth-child(3) { animation-delay: 0.4s; }

        @keyframes typing {
            0%, 60%, 100% { transform: translateY(0); }
            30% { transform: translateY(-6px); }
        }

        /* Input Area */
        .input-area {
            padding: 16px 24px 24px;
            background: var(--glass);
            backdrop-filter: blur(20px);
            border-top: 1px solid var(--border);
        }

        .input-container {
            max-width: 800px;
            margin: 0 auto;
            position: relative;
        }

        .input-box {
            display: flex;
            align-items: flex-end;
            gap: 12px;
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 12px 16px;
            transition: all 0.2s;
        }

        .input-box:focus-within {
            border-color: var(--accent);
            box-shadow: 0 0 0 3px var(--accent-light);
        }

        .input-box textarea {
            flex: 1;
            background: transparent;
            border: none;
            outline: none;
            color: var(--text-primary);
            font-size: 14px;
            resize: none;
            max-height: 120px;
            min-height: 24px;
            line-height: 1.5;
            font-family: inherit;
        }

        .input-box textarea::placeholder {
            color: var(--text-muted);
        }

        .input-actions {
            display: flex;
            gap: 8px;
            align-items: center;
        }

        .send-btn {
            width: 32px;
            height: 32px;
            border-radius: 8px;
            border: none;
            background: var(--accent);
            color: white;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s;
            font-size: 13px;
        }

        .send-btn:hover {
            background: var(--accent-hover);
            transform: scale(1.05);
        }

        .send-btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none;
        }

        .input-hint {
            text-align: center;
            margin-top: 8px;
            font-size: 11px;
            color: var(--text-muted);
        }

        .input-hint a {
            color: var(--accent);
            text-decoration: none;
        }

        /* Modals */
        .modal-overlay {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.6);
            backdrop-filter: blur(8px);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            opacity: 0;
            pointer-events: none;
            transition: all 0.3s ease;
        }

        .modal-overlay.show {
            opacity: 1;
            pointer-events: all;
        }

        .modal {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 20px;
            width: 90%;
            max-width: 420px;
            padding: 32px;
            transform: scale(0.95) translateY(10px);
            transition: all 0.3s ease;
            box-shadow: 0 24px 48px var(--shadow);
        }

        .modal-overlay.show .modal {
            transform: scale(1) translateY(0);
        }

        .modal-header {
            text-align: center;
            margin-bottom: 24px;
        }

        .modal-icon {
            width: 56px;
            height: 56px;
            border-radius: 16px;
            background: var(--accent-light);
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 16px;
            color: var(--accent);
            font-size: 24px;
        }

        .modal-title {
            font-size: 22px;
            font-weight: 700;
            margin-bottom: 8px;
        }

        .modal-subtitle {
            font-size: 14px;
            color: var(--text-secondary);
        }

        .form-group {
            margin-bottom: 16px;
        }

        .form-label {
            display: block;
            font-size: 13px;
            font-weight: 500;
            margin-bottom: 6px;
            color: var(--text-primary);
        }

        .form-input {
            width: 100%;
            padding: 10px 14px;
            border-radius: 10px;
            border: 1px solid var(--border);
            background: var(--bg-primary);
            color: var(--text-primary);
            font-size: 14px;
            outline: none;
            transition: all 0.2s;
        }

        .form-input:focus {
            border-color: var(--accent);
            box-shadow: 0 0 0 3px var(--accent-light);
        }

        .form-input::placeholder {
            color: var(--text-muted);
        }

        .btn-primary {
            width: 100%;
            padding: 12px;
            border-radius: 10px;
            border: none;
            background: var(--accent);
            color: white;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
            margin-top: 8px;
        }

        .btn-primary:hover {
            background: var(--accent-hover);
            transform: translateY(-1px);
        }

        .modal-footer {
            text-align: center;
            margin-top: 20px;
            font-size: 13px;
            color: var(--text-secondary);
        }

        .modal-footer a {
            color: var(--accent);
            text-decoration: none;
            font-weight: 600;
            cursor: pointer;
        }

        .modal-footer a:hover {
            text-decoration: underline;
        }

        .close-modal {
            position: absolute;
            top: 16px;
            right: 16px;
            width: 32px;
            height: 32px;
            border-radius: 8px;
            border: none;
            background: transparent;
            color: var(--text-muted);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s;
        }

        .close-modal:hover {
            background: var(--bg-hover);
            color: var(--text-primary);
        }

        .modal-relative {
            position: relative;
        }

        /* Toast */
        .toast-container {
            position: fixed;
            top: 24px;
            right: 24px;
            z-index: 2000;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .toast {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 12px 16px;
            display: flex;
            align-items: center;
            gap: 10px;
            box-shadow: 0 8px 24px var(--shadow);
            animation: toastSlide 0.3s ease;
            min-width: 280px;
        }

        @keyframes toastSlide {
            from {
                transform: translateX(100%);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        .toast-icon {
            width: 28px;
            height: 28px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 13px;
            flex-shrink: 0;
        }

        .toast-success .toast-icon { background: var(--accent-light); color: var(--accent); }
        .toast-error .toast-icon { background: rgba(239, 68, 68, 0.1); color: var(--danger); }

        .toast-content {
            flex: 1;
        }

        .toast-title {
            font-size: 13px;
            font-weight: 600;
            color: var(--text-primary);
        }

        .toast-desc {
            font-size: 12px;
            color: var(--text-secondary);
            margin-top: 2px;
        }

        /* Mobile */
        @media (max-width: 768px) {
            .sidebar {
                position: fixed;
                left: -300px;
                height: 100vh;
            }
            .sidebar.open {
                left: 0;
            }
            .menu-toggle {
                display: flex;
            }
            .main {
                width: 100%;
            }
            .suggestions {
                grid-template-columns: 1fr;
            }
            .welcome-title {
                font-size: 24px;
            }
        }

        /* Empty state */
        .empty-chats {
            text-align: center;
            padding: 40px 20px;
            color: var(--text-muted);
            font-size: 13px;
        }

        .empty-chats i {
            font-size: 24px;
            margin-bottom: 8px;
            display: block;
        }

        /* Context Menu */
        .context-menu {
            position: fixed;
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 10px;
            padding: 6px;
            box-shadow: 0 8px 24px var(--shadow);
            z-index: 3000;
            min-width: 160px;
            display: none;
        }

        .context-menu.show {
            display: block;
        }

        .context-item {
            padding: 8px 12px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 13px;
            color: var(--text-secondary);
            display: flex;
            align-items: center;
            gap: 8px;
            transition: all 0.2s;
        }

        .context-item:hover {
            background: var(--bg-hover);
            color: var(--text-primary);
        }

        .context-divider {
            height: 1px;
            background: var(--border);
            margin: 6px 0;
        }

        /* Overlay for mobile */
        .overlay {
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.5);
            z-index: 99;
            display: none;
        }
        .overlay.show {
            display: block;
        }

        /* Animations */
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .fade-in {
            animation: fadeIn 0.3s ease;
        }

        /* Custom selection for copy */
        .selectable {
            user-select: text;
        }
    </style>
</head>
<body data-theme="dark">

    <!-- Context Menu -->
    <div class="context-menu" id="contextMenu">
        <div class="context-item" onclick="copySelection()">
            <i class="fas fa-copy"></i> Copy
        </div>
        <div class="context-item" onclick="selectAllText()">
            <i class="fas fa-align-left"></i> Select All
        </div>
        <div class="context-divider"></div>
        <div class="context-item" onclick="searchGoogle()">
            <i class="fas fa-search"></i> Search Google
        </div>
    </div>

    <!-- Toast Container -->
    <div class="toast-container" id="toastContainer"></div>

    <!-- Mobile Overlay -->
    <div class="overlay" id="overlay" onclick="toggleSidebar()"></div>

    <div class="app">
        <!-- Sidebar -->
        <aside class="sidebar" id="sidebar">
            <div class="sidebar-header">
                <div class="brand">
                    <div class="brand-icon">
                        <i class="fas fa-home"></i>
                    </div>
                    <span>CA Real Estate</span>
                </div>
                <div class="sidebar-actions">
                    <button class="icon-btn" onclick="toggleIncognito()" id="incognitoBtn">
                        <i class="fas fa-user-secret"></i>
                        <span class="tooltip">Incognito</span>
                    </button>
                    <button class="icon-btn" onclick="toggleThemeMenu()">
                        <i class="fas fa-palette"></i>
                        <span class="tooltip">Theme</span>
                    </button>
                    <div class="theme-dropdown" id="themeDropdown">
                        <div class="theme-option active" onclick="setTheme('dark')">
                            <div class="theme-dot" style="background: #0a0a0a; border-color: #333;"></div>
                            Dark
                        </div>
                        <div class="theme-option" onclick="setTheme('light')">
                            <div class="theme-dot" style="background: #fafafa; border-color: #ddd;"></div>
                            Light
                        </div>
                        <div class="theme-option" onclick="setTheme('midnight')">
                            <div class="theme-dot" style="background: #020617; border-color: #1e293b;"></div>
                            Midnight
                        </div>
                    </div>
                </div>
            </div>

            <div class="search-box">
                <i class="fas fa-search"></i>
                <input type="text" placeholder="Search chats..." id="searchChats" oninput="filterChats()">
            </div>

            <button class="new-chat-btn" onclick="startNewChat()">
                <i class="fas fa-plus"></i>
                New Chat
            </button>

            <div class="chats-list" id="chatsList">
                <!-- Chats will be populated here -->
            </div>

            <div class="sidebar-footer">
                <div class="user-profile" onclick="showAuthModal()">
                    <div class="avatar" id="userAvatar">G</div>
                    <div class="user-info">
                        <span class="user-name" id="userName">Guest</span>
                        <span class="user-status">Click to sign in</span>
                    </div>
                </div>
                <button class="icon-btn" onclick="showSettings()">
                    <i class="fas fa-cog"></i>
                </button>
            </div>
        </aside>

        <!-- Main Content -->
        <main class="main">
            <header class="main-header">
                <div class="header-left">
                    <button class="menu-toggle" id="menuToggle" onclick="toggleSidebar()">
                        <i class="fas fa-bars"></i>
                    </button>
                    <div>
                        <div class="header-title" id="chatTitle">California Real Estate Advisor</div>
                        <div class="header-subtitle" id="chatSubtitle">AI-powered property insights</div>
                    </div>
                </div>
                <div class="header-right">
                    <div class="incognito-badge" id="incognitoBadge">
                        <i class="fas fa-user-secret"></i>
                        Incognito
                    </div>
                    <button class="icon-btn" onclick="showAuthModal()" title="Account">
                        <i class="fas fa-user"></i>
                    </button>
                </div>
            </header>

            <div class="chat-container" id="chatContainer">
                <!-- Welcome Screen -->
                <div class="welcome-screen" id="welcomeScreen">
                    <div class="welcome-icon">
                        <i class="fas fa-building"></i>
                    </div>
                    <h1 class="welcome-title">California Real Estate Advisor</h1>
                    <p class="welcome-desc">
                        Your intelligent companion for California property market. Get instant insights on listings, 
                        market trends, neighborhood analysis, and investment opportunities.
                    </p>
                    <div class="suggestions">
                        <div class="suggestion-card" onclick="sendSuggestion('What are the best neighborhoods to invest in Los Angeles?')">
                            <div class="suggestion-icon">
                                <i class="fas fa-chart-line"></i>
                            </div>
                            <div class="suggestion-text">Best investment neighborhoods in LA?</div>
                        </div>
                        <div class="suggestion-card" onclick="sendSuggestion('Current mortgage rates in California?')">
                            <div class="suggestion-icon">
                                <i class="fas fa-percentage"></i>
                            </div>
                            <div class="suggestion-text">Current CA mortgage rates?</div>
                        </div>
                        <div class="suggestion-card" onclick="sendSuggestion('How is the San Francisco Bay Area market?')">
                            <div class="suggestion-icon">
                                <i class="fas fa-city"></i>
                            </div>
                            <div class="suggestion-text">SF Bay Area market analysis</div>
                        </div>
                        <div class="suggestion-card" onclick="sendSuggestion('First-time buyer tips in California')">
                            <div class="suggestion-icon">
                                <i class="fas fa-key"></i>
                            </div>
                            <div class="suggestion-text">First-time buyer tips</div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="input-area">
                <div class="input-container">
                    <div class="input-box">
                        <textarea 
                            id="messageInput" 
                            placeholder="Ask about California real estate..." 
                            rows="1"
                            onkeydown="handleKeyDown(event)"
                            oninput="autoResize(this)"
                        ></textarea>
                        <div class="input-actions">
                            <button class="icon-btn" onclick="clearChat()" title="Clear chat">
                                <i class="fas fa-trash-alt"></i>
                            </button>
                            <button class="send-btn" id="sendBtn" onclick="sendMessage()">
                                <i class="fas fa-paper-plane"></i>
                            </button>
                        </div>
                    </div>
                    <div class="input-hint">
                        Press <strong>Enter</strong> to send, <strong>Shift+Enter</strong> for new line • 
                        <a href="#" onclick="showPrivacyModal()">Privacy Policy</a>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <!-- Auth Modal -->
    <div class="modal-overlay" id="authModal">
        <div class="modal modal-relative">
            <button class="close-modal" onclick="hideModal('authModal')">
                <i class="fas fa-times"></i>
            </button>
            <div class="modal-header">
                <div class="modal-icon">
                    <i class="fas fa-user-shield"></i>
                </div>
                <h2 class="modal-title" id="authTitle">Welcome Back</h2>
                <p class="modal-subtitle" id="authSubtitle">Sign in to sync your chats across devices</p>
            </div>
            
            <div id="signinForm">
                <div class="form-group">
                    <label class="form-label">Email Address</label>
                    <input type="email" class="form-input" placeholder="you@example.com" id="signinEmail">
                </div>
                <div class="form-group">
                    <label class="form-label">Password</label>
                    <input type="password" class="form-input" placeholder="••••••••" id="signinPassword">
                </div>
                <button class="btn-primary" onclick="handleSignIn()">Sign In</button>
                <div class="modal-footer">
                    Don't have an account? <a onclick="showSignup()">Sign Up</a>
                </div>
            </div>

            <div id="signupForm" style="display: none;">
                <div class="form-group">
                    <label class="form-label">Full Name</label>
                    <input type="text" class="form-input" placeholder="John Doe" id="signupName">
                </div>
                <div class="form-group">
                    <label class="form-label">Email Address</label>
                    <input type="email" class="form-input" placeholder="you@example.com" id="signupEmail">
                </div>
                <div class="form-group">
                    <label class="form-label">Password</label>
                    <input type="password" class="form-input" placeholder="Min 8 characters" id="signupPassword">
                </div>
                <button class="btn-primary" onclick="handleSignUp()">Create Account</button>
                <div class="modal-footer">
                    Already have an account? <a onclick="showSignin()">Sign In</a>
                </div>
            </div>
        </div>
    </div>

    <!-- Privacy Modal -->
    <div class="modal-overlay" id="privacyModal">
        <div class="modal modal-relative">
            <button class="close-modal" onclick="hideModal('privacyModal')">
                <i class="fas fa-times"></i>
            </button>
            <div class="modal-header">
                <div class="modal-icon">
                    <i class="fas fa-shield-alt"></i>
                </div>
                <h2 class="modal-title">Privacy & Security</h2>
                <p class="modal-subtitle">How we protect your data</p>
            </div>
            <div style="font-size: 13px; line-height: 1.8; color: var(--text-secondary); max-height: 300px; overflow-y: auto;">
                <p style="margin-bottom: 12px;"><strong style="color: var(--text-primary);">Data Collection:</strong> We only store chat history to improve your experience. You can delete chats anytime.</p>
                <p style="margin-bottom: 12px;"><strong style="color: var(--text-primary);">Incognito Mode:</strong> When enabled, no chat history is saved to our servers or your local storage.</p>
                <p style="margin-bottom: 12px;"><strong style="color: var(--text-primary);">Encryption:</strong> All communications are encrypted using industry-standard TLS protocols.</p>
                <p><strong style="color: var(--text-primary);">Third Parties:</strong> We do not sell your personal data to third parties.</p>
            </div>
            <button class="btn-primary" onclick="hideModal('privacyModal')" style="margin-top: 16px;">I Understand</button>
        </div>
    </div>

    <script>
        // State
        let currentChatId = null;
        let isIncognito = false;
        let chats = [];
        let currentUser = null;
        let isTyping = false;

        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            loadTheme();
            loadUser();
            loadChats();
            setupContextMenu();
            
            // Close dropdowns on click outside
            document.addEventListener('click', (e) => {
                if (!e.target.closest('.theme-selector')) {
                    document.getElementById('themeDropdown').classList.remove('show');
                }
                if (!e.target.closest('.context-menu')) {
                    document.getElementById('contextMenu').classList.remove('show');
                }
            });
        });

        // Theme Management
        function loadTheme() {
            const saved = localStorage.getItem('theme') || 'dark';
            document.body.setAttribute('data-theme', saved);
            updateThemeUI(saved);
        }

        function setTheme(theme) {
            document.body.setAttribute('data-theme', theme);
            localStorage.setItem('theme', theme);
            updateThemeUI(theme);
            document.getElementById('themeDropdown').classList.remove('show');
            showToast('Theme updated', `${theme.charAt(0).toUpperCase() + theme.slice(1)} mode activated`, 'success');
        }

        function updateThemeUI(theme) {
            document.querySelectorAll('.theme-option').forEach(opt => {
                opt.classList.toggle('active', opt.textContent.trim().toLowerCase() === theme);
            });
        }

        function toggleThemeMenu() {
            document.getElementById('themeDropdown').classList.toggle('show');
        }

        // Sidebar
        function toggleSidebar() {
            document.getElementById('sidebar').classList.toggle('open');
            document.getElementById('overlay').classList.toggle('show');
        }

        // Chat Management
        function loadChats() {
            if (isIncognito) {
                chats = [];
            } else {
                const saved = localStorage.getItem('chats');
                chats = saved ? JSON.parse(saved) : [];
            }
            renderChats();
        }

        function saveChats() {
            if (!isIncognito) {
                localStorage.setItem('chats', JSON.stringify(chats));
            }
        }

        function renderChats(filter = '') {
            const container = document.getElementById('chatsList');
            const filtered = chats.filter(c => c.title.toLowerCase().includes(filter.toLowerCase()));
            
            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="empty-chats">
                        <i class="fas fa-comments"></i>
                        ${filter ? 'No matching chats' : 'No recent chats'}
                    </div>
                `;
                return;
            }

            container.innerHTML = filtered.map(chat => `
                <div class="chat-item ${chat.id === currentChatId ? 'active' : ''}" onclick="loadChat('${chat.id}')">
                    <div class="chat-icon">
                        <i class="fas fa-comment"></i>
                    </div>
                    <div class="chat-info">
                        <div class="chat-title">${escapeHtml(chat.title)}</div>
                        <div class="chat-meta">
                            <span class="chat-time">${formatTime(chat.updatedAt)}</span>
                            <div class="chat-actions" onclick="event.stopPropagation()">
                                <button class="chat-action-btn" onclick="renameChat('${chat.id}')" title="Rename">
                                    <i class="fas fa-pen"></i>
                                </button>
                                <button class="chat-action-btn" onclick="deleteChat('${chat.id}')" title="Delete">
                                    <i class="fas fa-trash"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function startNewChat() {
            currentChatId = null;
            document.getElementById('chatTitle').textContent = 'California Real Estate Advisor';
            document.getElementById('chatSubtitle').textContent = 'AI-powered property insights';
            document.getElementById('chatContainer').innerHTML = `
                <div class="welcome-screen" id="welcomeScreen">
                    <div class="welcome-icon">
                        <i class="fas fa-building"></i>
                    </div>
                    <h1 class="welcome-title">California Real Estate Advisor</h1>
                    <p class="welcome-desc">
                        Your intelligent companion for California property market. Get instant insights on listings, 
                        market trends, neighborhood analysis, and investment opportunities.
                    </p>
                    <div class="suggestions">
                        <div class="suggestion-card" onclick="sendSuggestion('What are the best neighborhoods to invest in Los Angeles?')">
                            <div class="suggestion-icon"><i class="fas fa-chart-line"></i></div>
                            <div class="suggestion-text">Best investment neighborhoods in LA?</div>
                        </div>
                        <div class="suggestion-card" onclick="sendSuggestion('Current mortgage rates in California?')">
                            <div class="suggestion-icon"><i class="fas fa-percentage"></i></div>
                            <div class="suggestion-text">Current CA mortgage rates?</div>
                        </div>
                        <div class="suggestion-card" onclick="sendSuggestion('How is the San Francisco Bay Area market?')">
                            <div class="suggestion-icon"><i class="fas fa-city"></i></div>
                            <div class="suggestion-text">SF Bay Area market analysis</div>
                        </div>
                        <div class="suggestion-card" onclick="sendSuggestion('First-time buyer tips in California')">
                            <div class="suggestion-icon"><i class="fas fa-key"></i></div>
                            <div class="suggestion-text">First-time buyer tips</div>
                        </div>
                    </div>
                </div>
            `;
            renderChats();
            if (window.innerWidth < 768) toggleSidebar();
        }

        function loadChat(id) {
            const chat = chats.find(c => c.id === id);
            if (!chat) return;
            
            currentChatId = id;
            document.getElementById('chatTitle').textContent = chat.title;
            document.getElementById('chatSubtitle').textContent = `${chat.messages.length} messages`;
            
            const container = document.getElementById('chatContainer');
            container.innerHTML = '';
            
            chat.messages.forEach(msg => {
                appendMessage(msg.role, msg.content, msg.time, false);
            });
            
            renderChats();
            if (window.innerWidth < 768) toggleSidebar();
        }

        function createChat(title) {
            const chat = {
                id: Date.now().toString(),
                title: title,
                createdAt: Date.now(),
                updatedAt: Date.now(),
                messages: []
            };
            chats.unshift(chat);
            saveChats();
            return chat;
        }

        function deleteChat(id) {
            if (!confirm('Delete this chat?')) return;
            chats = chats.filter(c => c.id !== id);
            if (currentChatId === id) startNewChat();
            saveChats();
            renderChats();
            showToast('Deleted', 'Chat removed successfully', 'success');
        }

        function renameChat(id) {
            const chat = chats.find(c => c.id === id);
            if (!chat) return;
            const newTitle = prompt('New chat name:', chat.title);
            if (newTitle && newTitle.trim()) {
                chat.title = newTitle.trim();
                chat.updatedAt = Date.now();
                saveChats();
                renderChats();
                if (currentChatId === id) {
                    document.getElementById('chatTitle').textContent = chat.title;
                }
            }
        }

        function filterChats() {
            const query = document.getElementById('searchChats').value;
            renderChats(query);
        }

        // Messaging
        function handleKeyDown(e) {
            if (e.key === 'Enter' && !e.shiftKey) {
                e.preventDefault();
                sendMessage();
            }
        }

        function autoResize(textarea) {
            textarea.style.height = 'auto';
            textarea.style.height = Math.min(textarea.scrollHeight, 120) + 'px';
        }

        function sendSuggestion(text) {
            document.getElementById('messageInput').value = text;
            sendMessage();
        }

        function sendMessage() {
            const input = document.getElementById('messageInput');
            const text = input.value.trim();
            if (!text || isTyping) return;

            // Create chat if needed
            if (!currentChatId) {
                const title = text.length > 30 ? text.substring(0, 30) + '...' : text;
                const chat = createChat(title);
                currentChatId = chat.id;
                document.getElementById('chatTitle').textContent = chat.title;
            }

            const chat = chats.find(c => c.id === currentChatId);
            
            // Add user message
            const userMsg = {
                role: 'user',
                content: text,
                time: Date.now()
            };
            chat.messages.push(userMsg);
            chat.updatedAt = Date.now();
            
            appendMessage('user', text, Date.now(), true);
            input.value = '';
            input.style.height = 'auto';
            saveChats();
            renderChats();

            // Show typing
            showTyping();
            isTyping = true;

            // Simulate bot response
            setTimeout(() => {
                hideTyping();
                const response = generateResponse(text);
                const botMsg = {
                    role: 'bot',
                    content: response,
                    time: Date.now()
                };
                chat.messages.push(botMsg);
                chat.updatedAt = Date.now();
                appendMessage('bot', response, Date.now(), true);
                saveChats();
                document.getElementById('chatSubtitle').textContent = `${chat.messages.length} messages`;
                isTyping = false;
            }, 1500 + Math.random() * 1000);
        }

        function appendMessage(role, content, time, animate) {
            const container = document.getElementById('chatContainer');
            const welcome = document.getElementById('welcomeScreen');
            if (welcome) welcome.remove();

            const div = document.createElement('div');
            div.className = `message ${role} ${animate ? 'fade-in' : ''}`;
            div.innerHTML = `
                <div class="message-avatar">
                    <i class="fas ${role === 'user' ? 'fa-user' : 'fa-robot'}"></i>
                </div>
                <div class="message-content">
                    <div class="message-bubble selectable">${formatMessage(content)}</div>
                    <div class="message-time">${formatTime(time)}</div>
                    <div class="message-actions">
                        <button class="msg-action-btn" onclick="copyMessage(this)" title="Copy">
                            <i class="fas fa-copy"></i> Copy
                        </button>
                        <button class="msg-action-btn" onclick="shareMessage('${escapeHtml(content)}')" title="Share">
                            <i class="fas fa-share"></i> Share
                        </button>
                    </div>
                </div>
            `;
            container.appendChild(div);
            container.scrollTop = container.scrollHeight;
        }

        function showTyping() {
            const container = document.getElementById('chatContainer');
            const welcome = document.getElementById('welcomeScreen');
            if (welcome) welcome.remove();

            const div = document.createElement('div');
            div.className = 'message bot fade-in';
            div.id = 'typingIndicator';
            div.innerHTML = `
                <div class="message-avatar">
                    <i class="fas fa-robot"></i>
                </div>
                <div class="message-content">
                    <div class="message-bubble">
                        <div class="typing-indicator">
                            <div class="typing-dot"></div>
                            <div class="typing-dot"></div>
                            <div class="typing-dot"></div>
                        </div>
                    </div>
                </div>
            `;
            container.appendChild(div);
            container.scrollTop = container.scrollHeight;
        }

        function hideTyping() {
            const el = document.getElementById('typingIndicator');
            if (el) el.remove();
        }

        function generateResponse(input) {
            const lower = input.toLowerCase();
            
            if (lower.includes('mortgage') || lower.includes('rate')) {
                return "As of June 2026, California mortgage rates are averaging around 6.8% for 30-year fixed loans. However, rates vary significantly based on credit score, down payment, and lender. For jumbo loans (common in CA), rates might be slightly higher. Would you like me to connect you with preferred lenders in your area?";
            }
            if (lower.includes('los angeles') || lower.includes('la')) {
                return "Los Angeles offers diverse investment opportunities. Currently, neighborhoods like Eagle Rock, Highland Park, and West Adams are seeing strong appreciation. The median home price in LA County is around $890,000. For investors, multi-family properties in up-and-coming areas are showing 8-12% annual returns. What specific area interests you?";
            }
            if (lower.includes('san francisco') || lower.includes('bay area')) {
                return "The Bay Area market remains competitive despite recent adjustments. San Francisco's median home price is approximately $1.4M, while Oakland and San Jose offer relatively more affordable options at $750K-$950K. Tech industry fluctuations have created some buying opportunities. Are you looking for residential or commercial properties?";
            }
            if (lower.includes('first time') || lower.includes('first-time') || lower.includes('buyer')) {
                return "Great question! For first-time buyers in California: 1) Look into CalHFA programs offering down payment assistance, 2) Consider FHA loans with 3.5% down, 3) Don't skip the inspection—CA properties often have unique issues (earthquake, foundation), 4) Budget for property taxes (avg 0.73% but can vary), 5) Act fast in competitive markets. Would you like a personalized buying roadmap?";
            }
            if (lower.includes('invest') || lower.includes('investment')) {
                return "California real estate investment strategies vary by region. For cash flow: consider Sacramento, Riverside, or Central Valley. For appreciation: coastal markets (LA, SD, Bay Area). Current hot spots include Bakersfield (rental yield ~7%) and Fresno (gentrification potential). Short-term rentals perform well in tourist areas but check local regulations. What's your investment budget?";
            }
            if (lower.includes('price') || lower.includes('cost') || lower.includes('market')) {
                return "California's housing market varies dramatically by region. Statewide median: ~$785,000. Breakdown: Bay Area $1.2M+, LA County $890K, San Diego $825K, Sacramento $520K, Central Valley $380K. The market has stabilized after 2024-2025 corrections, with modest 3-5% annual growth projected. Which region are you monitoring?";
            }
            
            return "That's a great question about California real estate! To give you the most accurate and helpful information, could you provide a bit more detail? For example, are you looking to buy, sell, invest, or rent? And which specific area of California interests you? I can provide neighborhood-specific data, market trends, or connect you with local experts.";
        }

        function formatMessage(text) {
            // Basic markdown-like formatting
            return escapeHtml(text)
                .replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')
                .replace(/\n/g, '<br>');
        }

        function formatTime(timestamp) {
            const date = new Date(timestamp);
            const now = new Date();
            const diff = now - date;
            
            if (diff < 60000) return 'Just now';
            if (diff < 3600000) return `${Math.floor(diff/60000)}m ago`;
            if (diff < 86400000) return `${Math.floor(diff/3600000)}h ago`;
            return date.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });
        }

        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }

        // Incognito Mode
        function toggleIncognito() {
            isIncognito = !isIncognito;
            const btn = document.getElementById('incognitoBtn');
            const badge = document.getElementById('incognitoBadge');
            
            if (isIncognito) {
                btn.classList.add('active');
                badge.classList.add('show');
                chats = [];
                currentChatId = null;
                startNewChat();
                showToast('Incognito On', 'Chats will not be saved', 'success');
            } else {
                btn.classList.remove('active');
                badge.classList.remove('show');
                loadChats();
                showToast('Incognito Off', 'Chat history is now being saved', 'success');
            }
        }

        // Auth
        function showAuthModal() {
            document.getElementById('authModal').classList.add('show');
            showSignin();
        }

        function hideModal(id) {
            document.getElementById(id).classList.remove('show');
        }

        function showSignin() {
            document.getElementById('signinForm').style.display = 'block';
            document.getElementById('signupForm').style.display = 'none';
            document.getElementById('authTitle').textContent = 'Welcome Back';
            document.getElementById('authSubtitle').textContent = 'Sign in to sync your chats across devices';
        }

        function showSignup() {
            document.getElementById('signinForm').style.display = 'none';
            document.getElementById('signupForm').style.display = 'block';
            document.getElementById('authTitle').textContent = 'Create Account';
            document.getElementById('authSubtitle').textContent = 'Join thousands of California real estate professionals';
        }

        function handleSignIn() {
            const email = document.getElementById('signinEmail').value;
            const password = document.getElementById('signinPassword').value;
            
            if (!email || !password) {
                showToast('Error', 'Please fill all fields', 'error');
                return;
            }
            
            // Simulate auth
            const user = { name: email.split('@')[0], email };
            currentUser = user;
            localStorage.setItem('user', JSON.stringify(user));
            updateUserUI();
            hideModal('authModal');
            showToast('Welcome back!', `Signed in as ${user.email}`, 'success');
        }

        function handleSignUp() {
            const name = document.getElementById('signupName').value;
            const email = document.getElementById('signupEmail').value;
            const password = document.getElementById('signupPassword').value;
            
            if (!name || !email || !password) {
                showToast('Error', 'Please fill all fields', 'error');
                return;
            }
            if (password.length < 8) {
                showToast('Error', 'Password must be at least 8 characters', 'error');
                return;
            }
            
            const user = { name, email };
            currentUser = user;
            localStorage.setItem('user', JSON.stringify(user));
            updateUserUI();
            hideModal('authModal');
            showToast('Account created!', 'Welcome to CA Real Estate Advisor', 'success');
        }

        function loadUser() {
            const saved = localStorage.getItem('user');
            if (saved) {
                currentUser = JSON.parse(saved);
                updateUserUI();
            }
        }

        function updateUserUI() {
            if (currentUser) {
                document.getElementById('userName').textContent = currentUser.name;
                document.getElementById('userAvatar').textContent = currentUser.name.charAt(0).toUpperCase();
                document.querySelector('.user-status').textContent = 'Signed in';
            }
        }

        // Utilities
        function clearChat() {
            if (!currentChatId) {
                startNewChat();
                return;
            }
            if (confirm('Clear all messages in this chat?')) {
                const chat = chats.find(c => c.id === currentChatId);
                if (chat) {
                    chat.messages = [];
                    chat.updatedAt = Date.now();
                    saveChats();
                    loadChat(currentChatId);
                    showToast('Cleared', 'Chat messages removed', 'success');
                }
            }
        }

        function copyMessage(btn) {
            const bubble = btn.closest('.message-content').querySelector('.message-bubble');
            navigator.clipboard.writeText(bubble.innerText).then(() => {
                showToast('Copied', 'Message copied to clipboard', 'success');
            });
        }

        function shareMessage(text) {
            if (navigator.share) {
                navigator.share({ title: 'CA Real Estate Advisor', text });
            } else {
                navigator.clipboard.writeText(text);
                showToast('Copied', 'Message ready to share', 'success');
            }
        }

        function showPrivacyModal() {
            document.getElementById('privacyModal').classList.add('show');
        }

        function showSettings() {
            showToast('Coming Soon', 'Settings panel is under development', 'success');
        }

        // Toast Notifications
        function showToast(title, description, type = 'success') {
            const container = document.getElementById('toastContainer');
            const toast = document.createElement('div');
            toast.className = `toast toast-${type}`;
            toast.innerHTML = `
                <div class="toast-icon">
                    <i class="fas ${type === 'success' ? 'fa-check' : 'fa-exclamation'}"></i>
                </div>
                <div class="toast-content">
                    <div class="toast-title">${title}</div>
                    <div class="toast-desc">${description}</div>
                </div>
            `;
            container.appendChild(toast);
            
            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateX(100%)';
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        // Context Menu
        function setupContextMenu() {
            document.addEventListener('contextmenu', (e) => {
                if (e.target.closest('.selectable') || e.target.closest('.message-bubble')) {
                    e.preventDefault();
                    const menu = document.getElementById('contextMenu');
                    menu.style.left = e.pageX + 'px';
                    menu.style.top = e.pageY + 'px';
                    menu.classList.add('show');
                }
            });
        }

        function copySelection() {
            const selection = window.getSelection().toString();
            if (selection) {
                navigator.clipboard.writeText(selection);
                showToast('Copied', 'Selection copied to clipboard', 'success');
            }
            document.getElementById('contextMenu').classList.remove('show');
        }

        function selectAllText() {
            const selection = window.getSelection();
            const range = document.createRange();
            const bubble = document.querySelector('.message:hover .message-bubble') || document.querySelector('.message-bubble');
            if (bubble) {
                range.selectNodeContents(bubble);
                selection.removeAllRanges();
                selection.addRange(range);
            }
            document.getElementById('contextMenu').classList.remove('show');
        }

        function searchGoogle() {
            const selection = window.getSelection().toString();
            if (selection) {
                window.open(`https://www.google.com/search?q=${encodeURIComponent(selection)}`, '_blank');
            }
            document.getElementById('contextMenu').classList.remove('show');
        }
    </script>
</body>
</html>
