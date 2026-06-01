# automation-allow-list-updater
Python Automation Script: Access Control List (ACL) Updater
# Algorithm for File Updates in Python

## 📌 Project Description
As a cybersecurity analyst, maintaining an accurate network allow-list is critical to enforcing the **Principle of Least Privilege**. This project involved developing a Python-based algorithm to automate the process of updating an access control list (ACL). By programmatically removing deactivated or restricted IP addresses from the `allow_list.txt` file, I reduced the risk of manual data entry errors and improved the organization’s overall security posture.

## 🛠️ Technical Toolkit
* **Language:** Python 3
* **Libraries:** Built-in File I/O
* **Security Concepts:** Identity and Access Management (IAM), Principle of Least Privilege, Access Control Lists (ACL)

---

## 🚶‍♂️ Algorithm Walkthrough

### 1. Open the file that contains the allow list
The script begins by assigning the name of the target file to the variable `import_file`. I then used a `with` statement and the `open()` function with the `"r"` parameter to open the file in read-only mode.
```python
import_file = "allow_list.txt"
with open(import_file, "r") as file:
```

### 2. Reading File Contents
Next, I utilized the .read() method to convert the contents of the allow_list.txt file into a single string object.
```python
allowed_ips = file.read()
```

### 3. Convert the string into a list
To remove individual IP addresses, the data needed to be in an iterable format. I used the .split() method to convert the ip_addresses string into a list.
```python
allowed_ips = allowed_ips.split()
```

### 4. Iterate through the allowed_ips list
To iterate through every ip in the allowed_ips list, I established a for loop. Every ip in this list needs to be checked with the ips listed in the remove_list.
```python
for ip in allowed_ips:
  # Code continues...
```

### 5. Remove IP addresses that are on the remove list
Within the loop, I used a conditional if statement to check if the loop variable element existed in the remove_list list. If a match was found, the .remove() method was applied.
```python
if ip in remove_list:
  allowed_ips.remove(ip)
```
_Applying the .remove() method is possible here because the original allowed_ips list contains no duplicate entries._


### 6. Create an updated file with the revised list
To finalize the update, I converted the list back into a string using the "\n".join() method, ensuring each IP address appears on a new line. I then used another with statement and the .write() method to write to a new file.
```python
allowed_ips = " \n".join(allowed_ips)

with open("updated_allow_list.txt", "w") as w_file:
  w_file.write(allowed_ips)
```
_This is to prevent the modification of the actual ip list._

### 🎯 Summary
This Python algorithm provides a robust, automated solution for Identity and Access Management. By leveraging core Python functions like file handling, string-to-list parsing, and iterative logic, the script accurately synchronizes internal security files with updated access requirements. This project demonstrates how automation can enhance operational efficiency and enforce stricter security controls in a modern Security Operations Center (SOC).
