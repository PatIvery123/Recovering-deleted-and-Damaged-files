# 🧠 Data Recovery and File Restoration Lab

## 📘 Introduction

Data loss and corruption are significant issues in today’s digital environment, affecting both individuals and organizations.  
This lab explores several tools and strategies used to address challenges related to restoring deleted and damaged files.  
Through hands-on exercises, we practiced techniques for recovering unintentionally erased files and handling file corruption.  

Gaining real-world experience with recovery software and procedures is essential for developing the ability to successfully restore lost or damaged data.  
This is a critical skill to acquire as a cybersecurity student at **Utica University**.

---

## 🎯 Objective

The objective of this lab is to utilize various software tools to recover deleted or damaged files from different file systems.

- **Part 1:** Recover deleted files from an NTFS drive  
- **Part 2:** Recover deleted files from an Ext4 drive  

By the end of this lab, we gained experience using tools such as **E3**, **Autopsy**, **Disk Digger**, and **PhotoRec** to perform recovery operations across multiple operating systems and file structures.

---

## 🧩 Section 1 – Part 1

In the first part of the lab, I created a new case file using **E3**, a forensic analysis tool we have used in previous labs.  
Using the case content pane, I navigated to the **Recycle Bin** folder, then located the **Locations** folder.  
I extracted its contents into our **Data Recovery** folder for further analysis.  

This simulated the process of recovering files that had been deleted but still existed within the Recycle Bin.

<img width="448" height="289" alt="image" src="https://github.com/user-attachments/assets/58260350-7556-422e-ac2a-734debd4e4ab" />

<img width="975" height="133" alt="image" src="https://github.com/user-attachments/assets/abeee450-286e-4d58-a551-423e40fd08fd" />



## 🧩 Section 1 – Part 2

Next, I used **Autopsy**, an open-source digital forensics platform.  
I created a new case and navigated to the **File Systems** tab, where I located a **damaged patent file**.  
I then extracted the file to our recovery folder and verified that it was viewable.  

This exercise demonstrated how to analyze and recover corrupted data using forensic software.

<img width="975" height="290" alt="image" src="https://github.com/user-attachments/assets/20524f53-443b-411f-94bf-773c7d82540a" />


---

## 💾 Section 2 – Part 1

For this section, I took the **patent file** from the previous exercise and intentionally deleted it by moving it to the **Recycling Bin** and permanently erasing it.  
Using **Disk Digger**, I performed a **Deep Dig** scan to locate and recover the deleted file.  
Once recovered, I saved it to a **Recovery Folder** on the Desktop.  

This process showed how deleted files can often still be reconstructed even after removal from the Recycle Bin.

<img width="453" height="273" alt="image" src="https://github.com/user-attachments/assets/3f659974-0796-4022-8a2e-4da6ecca0ec6" />


## 💻 Section 2 – Part 2

This was the most time-consuming portion of the lab.  
Despite entering commands exactly as listed, steps 30–35 could not be fully completed due to command execution errors.  

In this part, we worked in a **Linux** environment, creating a new directory via the **command prompt**.  
I deliberately corrupted (or “self-sabotaged”) the file and used **PhotoRec** to attempt recovery.  

Although I could see the **Recup folder** listed in the directory, the command provided in the lab would not execute properly.  
Despite the issue, this part helped me understand how **PhotoRec** works and how file recovery functions on Linux systems.

<img width="370" height="280" alt="image" src="https://github.com/user-attachments/assets/b8962e53-ce3b-440c-bb78-4885bc8f275a" />

<img width="975" height="132" alt="image" src="https://github.com/user-attachments/assets/8d7dd435-41ba-45e5-acca-23e4f711c537" />

<img width="975" height="415" alt="image" src="https://github.com/user-attachments/assets/f788bd85-4a45-45ab-afb4-189464fea31e" />

<img width="975" height="317" alt="image" src="https://github.com/user-attachments/assets/6b7508fc-d498-4221-b4eb-5aa9a12c0c90" />





## 💿 Section 3 – Part 1

In this portion, I reopened my existing **E3 case file** and navigated to the folder containing the **FAT32 image drive**.  
I exported this image from **E3** to my Desktop for analysis.  

This reinforced my understanding of **FAT32 file systems** and strengthened my familiarity with **E3’s export and navigation tools**.

<img width="153" height="153" alt="image" src="https://github.com/user-attachments/assets/fa256ab5-193c-4e8b-bc90-6d21d5cb70dc" />


## 💿 Section 3 – Part 2

For the final part of the lab, I used **Autopsy** again to analyze an **APFS image file**.  
I created a new case, imported the image, and navigated to the **Deleted Files** folder.  
From there, I successfully exported the **patent file** directly to my Desktop.  

This concluded the lab by demonstrating recovery from a **macOS (APFS)** file system.

<img width="420" height="177" alt="image" src="https://github.com/user-attachments/assets/5d956796-de04-4fc1-8956-22eed340605f" />

<img width="94" height="170" alt="image" src="https://github.com/user-attachments/assets/f14039cb-0d9c-477f-9027-c34fe9f734ba" />



## 🧾 Conclusion

Although this lab was time-consuming — taking approximately **five hours** to complete — it provided valuable, hands-on experience in **data recovery and digital forensics**.  
I gained familiarity with tools such as **E3**, **Autopsy**, **Disk Digger**, and **PhotoRec**, and developed a deeper understanding of different file systems (**NTFS**, **Ext4**, **FAT32**, and **APFS**).  

Most importantly, I learned how crucial it is to maintain proper **data backups**, as recovery can be complex, tedious, and sometimes unsuccessful.  
This lab enhanced my technical proficiency and reinforced the importance of preparedness in cybersecurity and digital forensics.

---

#
