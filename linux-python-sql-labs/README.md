# 💻 Linux Hardening, Python & SQL Security Labs

## 1. 🐧 Linux File Permissions & Integrity Verification
* **Objective:** Enforce the **Principle of Least Privilege** on sensitive research directories and verify file integrity against unauthorized tampering.
* **Key Actions:**
  * Audited existing directory and file permissions using `ls -la`.
  * Removed overly permissive write/execute access for unauthorized users and groups (`chmod o-rwx`, `chmod g-w`) and assigned proper ownership (`chown`).
  * Verified file integrity before and after changes by generating and comparing cryptographic hashes with `sha256sum`.

---

## 2. 🐍 Python Security Automation — IP Allowlist Updater
* **Objective:** Automate the removal of revoked IP addresses from an access control allowlist (`allow_list.txt`) based on a dynamically updated block/remove list.
* **Algorithm & Implementation:**
```python
def update_file(import_file, remove_list):
    with open(import_file, "r") as file:
        ip_addresses = file.read()

    ip_addresses = ip_addresses.split()

    for element in remove_list:
        if element in ip_addresses:
            ip_addresses.remove(element)

    ip_addresses = "\n".join(ip_addresses)

    with open(import_file, "w") as file:
        file.write(ip_addresses)



```

* **Security Impact:** Eliminates manual editing errors and ensures unauthorized hosts lose network access immediately when decommissioned.

---

## 3. 🗄️ SQL Security Log Hunting & Access Control Auditing
* **Objective:** Query authentication and employee workstation records to investigate suspicious after-hours login attempts and enforce access control reviews.
* **Sample Investigation Queries:**

```sql
-- Identify failed login attempts outside standard business hours
SELECT event_id, username, device_id, login_time, login_date
FROM log_in_attempts
WHERE success = FALSE
  AND login_time > '18:00:00';

-- Audit active user accounts with access to sensitive departmental machines
SELECT employee_id, username, department, device_id
FROM employees
INNER JOIN machines ON employees.device_id = machines.device_id
WHERE department IN ('Finance', 'IT');
```
