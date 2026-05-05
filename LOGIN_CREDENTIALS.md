# EcoWaste Manager - Login Credentials

## Quick Reference for Testing

### 🔐 Admin/Manager Portal
```
Username: manager
Password: admin
```
**Access:** Full system control, route planning, employee management

---

### 🚛 Employee Portal (Driver Interface)
**For any employee to access the Driver Portal:**
```
Username: [Employee Full Name]
Password: driver
```

**How to find employee names:**
1. Log in as Manager (manager/admin)
2. Go to **Employees** page
3. Copy the full name of any employee
4. Use that name as username with password "driver"

**Example:**
```
Username: Ahmed Ben Ali
Password: driver
```

*✅ Works with ALL employees in your system (not just the 5 examples above)*
*🔍 Each employee sees only their personally assigned routes*

---

### 🏙️ Citizen Portal
```
Username: citizen
Password: citizen
```
**Access:** Public map view and bin overflow reporting

---

## 🔄 How Authentication Works

1. **Manager/Citizen:** Hardcoded demo credentials
2. **Driver (Generic):** Fetches first `DRIVER` or `COLLECTOR` from employees
3. **Driver (Specific):** Matches employee name/ID from database and creates personalized session

## 📊 What Each Role Sees

| Role | Dashboard | Routes | Analytics | Simulator |
|------|-----------|--------|-----------|-----------|
| Manager | ✅ Full System | ✅ All Routes | ✅ Full Stats | ✅ Control Panel |
| Driver | ✅ Personal | ✅ Assigned Only | ✅ Personal Performance | ✅ View Only |
| Citizen | ✅ City Map | ❌ None | ❌ None | ✅ View Only |

---

**Quick Copy-Paste:**
```
manager / admin
citizen / citizen
[Employee Name] / driver
```
