![Screenshot](images/image1.jpeg)

**Bicol University-Polangui**

**Purok Earth, Centro Occidental, Polangui, Albay**

**BSIT 4-B**

**1st Sem., S.Y. 2026-2027**

---

**LABORATORY REPORT WEEK 3**

***User and Group Management in Linux***

---

**Submitted by:**

**ENRICK GUILLER O. RELOS**

**Submitted to:**

**DR. GUILLERMO V. RED, JR.**

August 2026

---

## INTRODUCTION

Linux user and group management is a fundamental aspect of system administration, allowing administrators to control who can access a system and what resources they are permitted to use. As a core component of Linux-based operating systems, user and group management introduces mechanisms for organizing access at both the individual and collective level. Notable features include the ability to create, modify, and delete user accounts through commands such as adduser and usermod, as well as the grouping of users through groupadd to simplify permission management across multiple accounts. Additionally, Linux offers a permissions system built around ownership and access modes, allowing administrators to define precisely who can read, write, or execute files and directories using tools like chown and chmod. Despite the granularity these tools provide, Linux maintains a consistent and predictable permission model, ensuring that access control remains reliable and auditable across different systems and use cases.

## OBJECTIVES

By the end of this lab, students will be able to create, modify, and delete user accounts on Linux systems, effectively configuring groups and assigning users to them. Students will also apply and test permissions on files and directories, and troubleshoot common user-related issues that may arise during system administration.

These practical exercises aim to provide students with a comprehensive understanding of user and permissions management, preparing them for real-world system administration tasks.

## PROCEDURES

### USER & GROUP MANAGEMENT IN UBUNTU SERVER

### Create a New User

```bash
sudo adduser student2
```

Password: User@123

Fill in details (can press Enter for defaults).

![Screenshot](images/image2.png)

### Modify User

```bash
sudo usermod -c "Test account for Week 3 Lab" student2
```

![Screenshot](images/image3.png)

### Create a Group

```bash
sudo groupadd labusers
```

```bash
sudo usermod -aG labusers student2
```

![Screenshot](images/image3.png)

### Apply Permissions

```bash
sudo mkdir /labdata
```

```bash
sudo chown root:labusers /labdata
```

```bash
sudo chmod 770 /labdata
```

Only root and labusers members can access /labdata.

![Screenshot](images/image3.png)

## VERIFICATION & TROUBLESHOOTING

### Linux

Switch to student2:

```bash
su - student2
```

Access /labdata — should work.

Try creating a file — should be allowed.

![Screenshot](images/image4.png)

Remove write permission (`chmod 750 /labdata`) and test again.

![Screenshot](images/image5.png)

## EXERCISE FOR STUDENTS

On **Ubuntu Server**:

Create **two users**: faculty2, student4

![Screenshot](images/image6.png)

Create **two groups**: facultygrp, studentgrp

![Screenshot](images/image7.png)

Assign each user to their respective group.

![Screenshot](images/image8.png)

Create directories:

/facultydata → Only facultygrp has **read/write** permissions.

![Screenshot](images/image9.png)

/studentdata → Only studentgrp has **read-only** permissions.

![Screenshot](images/image10.png)

**Test** by logging in with each user and recording the results.

### Verification:

![Screenshot](images/image11.png)

### Test faculty2:

![Screenshot](images/image12.png)

![Screenshot](images/image13.png)

Expected: **succeeds** (faculty2 is in facultygrp, which has rwx on /facultydata)

![Screenshot](images/image12.png)

Expected: **fails** — Permission denied (faculty2 is not in studentgrp, and studentdata is 750, so non-owner/non-group gets nothing)

### Test student4

![Screenshot](images/image14.png)

Expected: **fails** — Permission denied (student4 is in studentgrp, but studentgrp only has read+execute, not write — so it can cd in and list, but not create files)

![Screenshot](images/image14.png)

Expected: **succeeds** (read access works)

![Screenshot](images/image14.png)

Expected: **fails** — Permission denied (student4 has no permission on facultydata at all)

## CONCLUSION

This lab activity provided a hands-on experience in managing users, groups, and file permissions on an Ubuntu Server environment. By applying commands such as adduser, usermod, groupadd, chown, and chmod, I have learned to create and organize user accounts effectively, improving both the security and manageability of the system. Setting up shared directories with specific ownership and permission levels, such as /labdata, /facultydata, and /studentdata, helped me understand how Linux enforces access control and how misconfigured permissions can either overexpose or unnecessarily restrict resources.

Through this hands-on experience, I gained valuable insights into how user and group management is used in real-world system administration. The laboratory activity not only reinforced my understanding of Linux permission structures but also gave me a huge insight into troubleshooting access issues by testing accounts under different permission scenarios. These skills will be essential as I continue to manage more complex multi-user systems in the future.

## REFERENCES

Canonical Ltd. (n.d.). Ubuntu Server documentation: Basic administration — Users and groups. Ubuntu Documentation. https://documentation.ubuntu.com/server/

Linux Foundation. (n.d.). Linux system administration: Managing users and groups. Linux.com. https://www.linux.com/

Red Hat, Inc. (n.d.). Managing users and groups. Red Hat Enterprise Linux Documentation. https://access.redhat.com/documentation/
