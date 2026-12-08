# Job Portal API

A production-ready REST API for Jobs, Job Sites & Company Reviews.
Built with Django REST Framework with JWT Auth, Pagination, Filtering, Throttling & Tests.

**Live API:** https://job-portal-v563.onrender.com

## 🔗 Live Links (For HR - No Login Needed)

| What | Link |
| --- | --- |
| All Jobs | https://job-portal-v563.onrender.com/jobs/list/ |
| Job Sites | https://job-portal-v563.onrender.com/jobs/sites/ |
| Company Reviews for Site 1 | https://job-portal-v563.onrender.com/jobs/sites/1/review/ |
| My Reviews | https://job-portal-v563.onrender.com/jobs/review/ |
| Admin Panel | https://job-portal-v563.onrender.com/admin/ |
## 🛠️ Tech Stack

- Python, Django, Django REST Framework
- PostgreSQL (Production on Render) | SQLite (Local)
- Simple JWT Authentication
- Django-Filter, Pagination, Throttling
- Deployed on Render

## ✨ Features Implemented

### 1. CRUD Operations
- Full Create, Read, Update, Delete for Jobs, Job Sites, Company Reviews
- ModelSerializer, ViewSets / Generic Views

### 2. Pagination
- PageNumberPagination
- `?page=1&page_size=10` - Client can control page size

### 3. JWT Authentication
- `POST /api/token/` - Get Access + Refresh Token
- `POST /api/token/refresh/` - Refresh Access Token
- Token-based secure login, no session needed

### 4. Filtering, Searching & Ordering
- Filtering: `?company=Google&location=Bangalore`
- Search: `?search=Python`
- Ordering: `?ordering=-salary` / `?ordering=title`

### 5. Permissions
- `IsAuthenticatedOrReadOnly` - Anyone can view, only logged-in can create/edit
- `IsAdminUser` for Admin-only actions

### 6. Custom Permission
- `AdminOrReadOnly` - Only creator/owner can Update/Delete their own Job/Review
- Others can only Read

### 7. Throttling
- 'anon':'1/day',
  'user':'3/day',
  'review-detail':'2/day'

### 8. Testing - APITestCase
- Written tests in `tests.py` using `APITestCase`
- Tested: CRUD, Auth, Permissions, Pagination, Filtering
- Run: `python manage.py test`

## 🔐 API Permissions Summary

| Action | Who Can? |
| --- | --- |
| GET (View) | Anyone - Public |
| POST / PUT / DELETE | Only Authenticated + Owner / Admin |

## 🔑 JWT Auth Example

```bash
# 1. Get Token
POST https://job-portal-v563.onrender.com/api/token/
Body: {"username": "admin", "password": "your_password"}

# 2. Use Token
GET https://job-portal-v563.onrender.com/jobs/
Header: Authorization: Bearer <access_token>
