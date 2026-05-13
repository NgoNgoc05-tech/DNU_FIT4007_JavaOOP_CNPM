# 🚀 ZaloApp - Mạng Xã Hội Đa Tính Năng

## Tính năng
- ✅ **Đăng nhập / Đăng ký** tài khoản
- ✅ **Newsfeed** - Đăng bài, like, bình luận realtime
- ✅ **Nhắn tin realtime** qua Socket.IO với indicator đang gõ
- ✅ **Gọi audio & video** qua WebRTC (P2P)
- ✅ **Danh sách bạn bè** + tìm kiếm & kết bạn
- ✅ **Trạng thái online/offline** realtime
- ✅ **Hồ sơ cá nhân** + đổi avatar
- ✅ **STUN server** (Google) cho WebRTC NAT traversal

## Cài đặt & Chạy

### Bước 1: Cài Backend
```bash
cd backend
npm install
npm run dev
```
Backend chạy tại: http://localhost:5000

### Bước 2: Cài Frontend (terminal mới)
```bash
cd frontend
npm install
npm start
```
Frontend chạy tại: http://localhost:3000

## Tài khoản Demo
| Username | Password |
|----------|----------|
| alice    | 123456   |
| bob      | 123456   |
| carol    | 123456   |
| dave     | 123456   |

## Test Video Call
1. Mở 2 tab trình duyệt (hoặc 2 máy tính khác nhau trong cùng mạng)
2. Đăng nhập bằng 2 tài khoản khác nhau (vd: alice và bob)
3. Vào tab **Tin nhắn** → chọn người dùng → nhấn 📞 hoặc 📹
4. Tab kia sẽ nhận được thông báo cuộc gọi đến

## Kiến trúc
```
Frontend (React)          Backend (Node.js/Express)
├── AuthContext           ├── server.js (main)
├── SocketContext         ├── Socket.IO (realtime)
├── ChatPage              ├── WebRTC signaling
├── VideoCall (WebRTC)    ├── REST API
├── FeedPage              ├── In-memory DB
└── FriendsPage           └── File upload (multer)
```

## Công nghệ sử dụng
- **Frontend**: React 18, Socket.IO Client, WebRTC native API
- **Backend**: Node.js, Express, Socket.IO, JWT, bcrypt
- **Realtime**: Socket.IO WebSocket
- **Video Call**: WebRTC + STUN (stun.l.google.com)
- **Storage**: Local filesystem (multer)
- **Database**: In-memory (dễ upgrade lên PostgreSQL/MongoDB)
