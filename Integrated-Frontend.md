# INTEGRATED FRONTEND - Complete with Django Backend API Calls

Add this to your HTML `<head>` section:

```html
<!-- API Configuration & Services (Add BEFORE app.js) -->
<script>
// ==================== API CONFIGURATION ====================
const API_CONFIG = {
    BASE_URL: 'http://localhost:8000/api',
    ENDPOINTS: {
        LOGIN: '/token/',
        PROFILES: '/profiles/',
        ATTENDANCE: '/attendance/',
        ATTENDANCE_PERCENTAGE: '/attendance/percentage/',
        GRADES: '/grades/',
        GRADES_CGPA: '/grades/cgpa/',
        ASSIGNMENTS: '/assignments/',
        SUBMISSIONS: '/submissions/',
        MESSAGES: '/messages/',
        MESSAGES_INBOX: '/messages/inbox/',
        MESSAGES_UNREAD: '/messages/unread/',
        NOTIFICATIONS: '/notifications/',
        NOTIFICATIONS_UNREAD: '/notifications/unread/',
        TIMETABLE: '/timeslots/',
        TIMETABLE_SCHEDULE: '/timeslots/weekly_schedule/',
        SUBJECTS: '/subjects/',
        CLASSES: '/classes/'
    }
};

// ==================== BASE API HELPER ====================
const API = {
    getHeaders() {
        const token = localStorage.getItem('authToken');
        return {
            'Content-Type': 'application/json',
            'Authorization': token ? `Bearer ${token}` : ''
        };
    },

    async request(endpoint, method = 'GET', data = null) {
        const url = `${API_CONFIG.BASE_URL}${endpoint}`;
        const options = {
            method,
            headers: this.getHeaders()
        };

        if (data) {
            options.body = JSON.stringify(data);
        }

        try {
            const response = await fetch(url, options);
            
            if (response.status === 401) {
                localStorage.removeItem('authToken');
                window.location.href = '/';
                return;
            }

            if (!response.ok) {
                const error = await response.json();
                throw new Error(error.detail || error.error || 'API Error');
            }

            return await response.json();
        } catch (error) {
            console.error('API Error:', error);
            throw error;
        }
    },

    get(endpoint) {
        return this.request(endpoint, 'GET');
    },

    post(endpoint, data) {
        return this.request(endpoint, 'POST', data);
    },

    put(endpoint, data) {
        return this.request(endpoint, 'PUT', data);
    },

    patch(endpoint, data) {
        return this.request(endpoint, 'PATCH', data);
    },

    delete(endpoint) {
        return this.request(endpoint, 'DELETE');
    }
};

// ==================== API SERVICE LAYER ====================
const APIService = {
    // Authentication
    async login(username, password) {
        try {
            const response = await fetch(`${API_CONFIG.BASE_URL}/token/`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ username, password })
            });

            if (!response.ok) {
                throw new Error('Invalid credentials');
            }

            const data = await response.json();
            localStorage.setItem('authToken', data.access);
            return data;
        } catch (error) {
            console.error('Login error:', error);
            throw error;
        }
    },

    logout() {
        localStorage.removeItem('authToken');
        localStorage.removeItem('currentUser');
    },

    // User Profile
    async getCurrentProfile() {
        try {
            return await API.get('/profiles/me/');
        } catch (error) {
            console.error('Error fetching profile:', error);
            return null;
        }
    },

    async updateProfile(profileData) {
        return await API.patch('/profiles/me/', profileData);
    },

    // Attendance
    async getAttendance() {
        try {
            return await API.get('/attendance/');
        } catch (error) {
            console.warn('Attendance not available:', error);
            return [];
        }
    },

    async getAttendancePercentage() {
        try {
            return await API.get('/attendance/percentage/');
        } catch (error) {
            console.warn('Attendance percentage not available:', error);
            return { percentage: 0, present: 0, total: 0 };
        }
    },

    // Grades
    async getGrades() {
        try {
            return await API.get('/grades/');
        } catch (error) {
            console.warn('Grades not available:', error);
            return [];
        }
    },

    async getCGPA() {
        try {
            return await API.get('/grades/cgpa/');
        } catch (error) {
            console.warn('CGPA not available:', error);
            return { cgpa: 0.0, grade_count: 0 };
        }
    },

    // Assignments
    async getAssignments() {
        try {
            return await API.get('/assignments/');
        } catch (error) {
            console.warn('Assignments not available:', error);
            return [];
        }
    },

    async submitAssignment(assignmentId, submissionText, file = null) {
        const formData = new FormData();
        formData.append('submission_text', submissionText);
        if (file) {
            formData.append('submission_file', file);
        }

        const token = localStorage.getItem('authToken');
        const response = await fetch(
            `${API_CONFIG.BASE_URL}/assignments/${assignmentId}/submit/`,
            {
                method: 'POST',
                headers: {
                    'Authorization': `Bearer ${token}`
                },
                body: formData
            }
        );

        if (!response.ok) throw new Error('Submission failed');
        return await response.json();
    },

    // Messages
    async getMessages() {
        try {
            return await API.get('/messages/');
        } catch (error) {
            console.warn('Messages not available:', error);
            return [];
        }
    },

    async sendMessage(recipientId, subject, content) {
        return await API.post('/messages/', {
            recipient: recipientId,
            subject,
            content
        });
    },

    async markMessageAsRead(messageId) {
        return await API.post(`/messages/${messageId}/mark_as_read/`);
    },

    async getUnreadMessages() {
        try {
            return await API.get('/messages/unread/');
        } catch (error) {
            console.warn('Unread messages count not available:', error);
            return { unread_count: 0 };
        }
    },

    // Notifications
    async getNotifications() {
        try {
            return await API.get('/notifications/');
        } catch (error) {
            console.warn('Notifications not available:', error);
            return [];
        }
    },

    async markNotificationAsRead(notificationId) {
        return await API.post(`/notifications/${notificationId}/mark_as_read/`);
    },

    async getUnreadNotifications() {
        try {
            return await API.get('/notifications/unread/');
        } catch (error) {
            console.warn('Unread notifications count not available:', error);
            return { unread_count: 0 };
        }
    },

    // Timetable
    async getTimetable() {
        try {
            return await API.get('/timeslots/');
        } catch (error) {
            console.warn('Timetable not available:', error);
            return [];
        }
    },

    // Subjects
    async getSubjects() {
        try {
            return await API.get('/subjects/');
        } catch (error) {
            console.warn('Subjects not available:', error);
            return [];
        }
    }
};
</script>
```

---

## REPLACE handleLogin Function in app.js

```javascript
async function handleLogin() {
    const username = document.getElementById('username').value.toLowerCase().trim();
    const password = document.getElementById('password').value;
    const loginError = document.getElementById('loginError');

    try {
        const loginBtn = document.getElementById('loginBtn');
        loginBtn.disabled = true;
        loginBtn.innerHTML = '<i class="bi bi-hourglass-split me-2"></i>Logging in...';

        // Call Django backend
        const authResponse = await APIService.login(username, password);
        
        // Fetch user profile from Django
        const profile = await APIService.getCurrentProfile();
        
        if (!profile) {
            throw new Error('Failed to load profile');
        }

        // Create user object for frontend
        currentUser = {
            id: profile.user.id,
            username: profile.user.username,
            name: profile.user.first_name || profile.user.username,
            email: profile.user.email,
            role: profile.role,
            classId: profile.class_section,
            department: profile.department,
            semester: profile.semester,
            avatar: profile.avatar || `https://i.pravatar.cc/150?u=${profile.user.id}`,
            phone: profile.phone || '',
            rollNumber: profile.roll_number || '',
            employeeId: profile.employee_id || ''
        };

        // Save to localStorage
        localStorage.setItem('currentUser', JSON.stringify(currentUser));
        
        // Close login modal
        loginModal.hide();
        loginError.classList.add('d-none');
        document.getElementById('loginForm').reset();

        // Load real data from backend
        await loadBackendData();
        
        // Update UI
        updateUI();
        
        loginBtn.disabled = false;
        loginBtn.innerHTML = '<i class="bi bi-box-arrow-in-right me-2"></i>Login';

    } catch (error) {
        loginError.textContent = error.message || 'Invalid username or password. Please try again.';
        loginError.classList.remove('d-none');
        console.error('Login error:', error);
        
        const loginBtn = document.getElementById('loginBtn');
        loginBtn.disabled = false;
        loginBtn.innerHTML = '<i class="bi bi-box-arrow-in-right me-2"></i>Login';
    }
}
```

---

## ADD THIS NEW FUNCTION in app.js

```javascript
// Load data from Django backend
async function loadBackendData() {
    try {
        console.log('Loading data from Django backend...');
        
        // Load attendance data
        try {
            dummyData.attendance = await APIService.getAttendance();
            console.log('✓ Attendance loaded:', dummyData.attendance.length, 'records');
        } catch (e) {
            console.warn('✗ Attendance not available:', e);
            dummyData.attendance = [];
        }

        // Load grades data
        try {
            dummyData.grades = await APIService.getGrades();
            console.log('✓ Grades loaded:', dummyData.grades.length, 'records');
        } catch (e) {
            console.warn('✗ Grades not available:', e);
            dummyData.grades = [];
        }

        // Load assignments data
        try {
            dummyData.assignments = await APIService.getAssignments();
            console.log('✓ Assignments loaded:', dummyData.assignments.length, 'records');
        } catch (e) {
            console.warn('✗ Assignments not available:', e);
            dummyData.assignments = [];
        }

        // Load messages data
        try {
            dummyData.messages = await APIService.getMessages();
            console.log('✓ Messages loaded:', dummyData.messages.length, 'records');
        } catch (e) {
            console.warn('✗ Messages not available:', e);
            dummyData.messages = [];
        }

        // Load notifications data
        try {
            dummyData.notifications = await APIService.getNotifications();
            console.log('✓ Notifications loaded:', dummyData.notifications.length, 'records');
        } catch (e) {
            console.warn('✗ Notifications not available:', e);
            dummyData.notifications = [];
        }

        // Load timetable/timeslots data
        try {
            dummyData.timetable = await APIService.getTimetable();
            console.log('✓ Timetable loaded:', dummyData.timetable.length, 'slots');
        } catch (e) {
            console.warn('✗ Timetable not available:', e);
            dummyData.timetable = [];
        }

        // Load subjects data
        try {
            dummyData.subjects = await APIService.getSubjects();
            console.log('✓ Subjects loaded:', dummyData.subjects.length, 'subjects');
        } catch (e) {
            console.warn('✗ Subjects not available:', e);
            dummyData.subjects = [];
        }

        console.log('✓ Backend data loaded successfully!');
        updateNotificationBadges();
        
    } catch (error) {
        console.error('Critical error loading backend data:', error);
    }
}
```

---

## REPLACE handleLogout Function

```javascript
async function handleLogout() {
    if (confirm('Are you sure you want to logout?')) {
        try {
            await APIService.logout();
        } catch (e) {
            console.warn('Logout error:', e);
        }
        
        currentUser = null;
        selectedMessage = null;
        localStorage.clear();
        updateUI();
        showLogin();
    }
}
```

---

## REPLACE calculateAttendancePercentage Function

```javascript
function calculateAttendancePercentage() {
    const userAttendance = dummyData.attendance.filter(a => a.student === currentUser.id);
    if (userAttendance.length === 0) return 0;
    
    const present = userAttendance.filter(a => a.status === 'present').length;
    return Math.round((present / userAttendance.length) * 100);
}
```

---

## REPLACE calculateCGPA Function

```javascript
function calculateCGPA() {
    const gradePoints = { 'A': 10, 'A-': 9, 'B': 8, 'B-': 7, 'C': 6, 'C-': 5, 'D': 4, 'F': 0 };
    const grades = dummyData.grades.filter(g => g.student === currentUser.id);
    
    if (grades.length === 0) return 0.0;
    
    const totalPoints = grades.reduce((sum, g) => sum + (gradePoints[g.grade] || 0), 0);
    return (totalPoints / grades.length).toFixed(1);
}
```

---

## UPDATE calculateSubjectWiseAttendance Function

```javascript
function calculateSubjectWiseAttendance() {
    const result = [];
    
    dummyData.subjects.forEach(subject => {
        const userAttendance = dummyData.attendance.filter(
            a => a.student === currentUser.id && a.subject === subject.id
        );
        
        if (userAttendance.length > 0) {
            const present = userAttendance.filter(a => a.status === 'present').length;
            const percentage = Math.round((present / userAttendance.length) * 100);
            
            result.push({
                subject: subject.name,
                present: present,
                total: userAttendance.length,
                percentage: percentage
            });
        }
    });
    
    return result;
}
```

---

## UPDATE getTimetableCells Function

```javascript
function getTimetableCells(timeSlot) {
    const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday'];
    
    return days.map(day => {
        const matchingSlot = dummyData.timetable.find(slot =>
            slot.day === day &&
            slot.start_time === timeSlot.start &&
            slot.end_time === timeSlot.end &&
            slot.class_section === currentUser.classId
        );

        if (matchingSlot) {
            const subject = dummyData.subjects.find(s => s.id === matchingSlot.subject);
            return `
                <td class="timetable-cell">
                    <div class="timetable-class">
                        <strong>${subject ? subject.name : 'N/A'}</strong><br>
                        <small>${matchingSlot.room}</small>
                    </div>
                </td>
            `;
        } else if (timeSlot.start === '1200') {
            return `<td class="timetable-cell bg-light"><small class="text-muted">Lunch Break</small></td>`;
        } else {
            return `<td class="timetable-cell"></td>`;
        }
    }).join('');
}
```

---

## UPDATE handleAssignmentSubmit Function

```javascript
async function handleAssignmentSubmit() {
    const assignmentId = document.getElementById('assignmentIdToSubmit').value;
    const submissionText = document.getElementById('submissionText').value;
    const fileInput = document.getElementById('submissionFile');
    const file = fileInput ? fileInput.files[0] : null;

    if (!submissionText && !file) {
        alert('Please enter text or select a file to submit');
        return;
    }

    try {
        const submitBtn = event.target.querySelector('button[type="submit"]');
        submitBtn.disabled = true;
        submitBtn.innerHTML = '<i class="bi bi-hourglass-split me-2"></i>Submitting...';

        await APIService.submitAssignment(assignmentId, submissionText, file);

        alert('Assignment submitted successfully!');
        
        // Reload assignments
        dummyData.assignments = await APIService.getAssignments();
        loadPageContent();

        submitBtn.disabled = false;
        submitBtn.innerHTML = '<i class="bi bi-upload me-2"></i>Submit Assignment';

    } catch (error) {
        alert('Error submitting assignment: ' + error.message);
        const submitBtn = event.target.querySelector('button[type="submit"]');
        submitBtn.disabled = false;
        submitBtn.innerHTML = '<i class="bi bi-upload me-2"></i>Submit Assignment';
    }
}
```

---

## UPDATE handleChatMessage Function

```javascript
async function handleChatMessage() {
    const chatInput = document.getElementById('chatInput');
    const message = chatInput.value.trim();

    if (!message) return;

    try {
        const sendBtn = event.target.querySelector('button[type="submit"]');
        sendBtn.disabled = true;

        // Send to backend
        const recipientId = selectedMessage?.id;
        await APIService.sendMessage(recipientId, 'Reply', message);

        // Clear input and reload messages
        chatInput.value = '';
        dummyData.messages = await APIService.getMessages();
        loadPageContent();

        sendBtn.disabled = false;

    } catch (error) {
        alert('Error sending message: ' + error.message);
    }
}
```

---

## UPDATE updateNotificationBadges Function

```javascript
async function updateNotificationBadges() {
    try {
        // Get unread messages
        const messageResponse = await APIService.getUnreadMessages();
        const unreadMessages = messageResponse.unread_count || 0;

        // Get unread notifications
        const notifResponse = await APIService.getUnreadNotifications();
        const unreadNotifications = notifResponse.unread_count || 0;

        // Update badges
        const messageBadge = document.getElementById('messageBadge');
        const notificationBadge = document.getElementById('notificationBadge');

        if (messageBadge) {
            messageBadge.textContent = unreadMessages;
            messageBadge.style.display = unreadMessages > 0 ? 'block' : 'none';
        }

        if (notificationBadge) {
            notificationBadge.textContent = unreadNotifications;
            notificationBadge.style.display = unreadNotifications > 0 ? 'block' : 'none';
        }

        console.log(`Badges updated: ${unreadMessages} messages, ${unreadNotifications} notifications`);
        
    } catch (error) {
        console.warn('Error updating badges:', error);
    }
}
```

---

## UPDATE DOMContentLoaded Event

```javascript
document.addEventListener('DOMContentLoaded', () => {
    const savedUser = localStorage.getItem('currentUser');
    
    if (savedUser) {
        currentUser = JSON.parse(savedUser);
        
        // Verify token is still valid
        APIService.getCurrentProfile()
            .then(profile => {
                if (profile) {
                    updateUI();
                    loadPageContent();
                } else {
                    localStorage.clear();
                    updateUI();
                    showLogin();
                }
            })
            .catch(() => {
                // Token expired
                localStorage.clear();
                updateUI();
                showLogin();
            });
    } else {
        updateUI();
        showLogin();
    }
    
    setupEventListeners();
});
```

---

## HTML Script Tag Order (In the HTML file)

Make sure your HTML has scripts in this order at the end of body:

```html
<!-- Bootstrap JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>

<!-- Chart.js -->
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>

<!-- API Configuration & Services (FROM ABOVE) -->
<script>
    // Paste the API_CONFIG, API, and APIService code here
</script>

<!-- Your existing app.js with updated functions -->
<script src="js/app.js"></script>
```

---

## 🚀 Quick Start Checklist

- [ ] Backend running: `python manage.py runserver`
- [ ] Frontend served: `python -m http.server 8080` (or any local server)
- [ ] Add API configuration code to HTML `<head>`
- [ ] Replace handleLogin, handleLogout, updateNotificationBadges in app.js
- [ ] Add loadBackendData function in app.js
- [ ] Test login with credentials:
  - Username: `student` / Password: `password`
  - Username: `teacher` / Password: `password`

- [ ] Open browser console (F12) and look for success messages
- [ ] Check Network tab to see API calls working
- [ ] Verify data loads from Django backend

---

## 🔍 Debugging

Open browser console (F12) and look for messages like:
```
✓ Attendance loaded: 15 records
✓ Grades loaded: 8 records
✓ Assignments loaded: 5 records
✓ Backend data loaded successfully!
```

If you see errors, check:
1. Is Django running on `http://localhost:8000`?
2. Are credentials correct in Django admin?
3. Is CORS enabled in Django settings?
4. Are all API endpoints working?

Test API endpoints directly in browser:
- `http://localhost:8000/api/token/` - POST with credentials
- `http://localhost:8000/api/profiles/me/` - GET with Authorization header

That's it! Your frontend is now fully integrated with the Django backend! 🎉
