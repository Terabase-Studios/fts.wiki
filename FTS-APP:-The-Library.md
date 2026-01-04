Absolutely! Based on your style and formatting, here’s a polished, user-friendly **FTS Library documentation** draft for your README or Wiki:

---

## **FTS Library**

FTS includes a **Library system** to organize, share, and download files within your local environment for the FTSA-App. The library allows you to manage your own collection of files and access other users’ libraries on the network.

---

### **Library Folder Structure**

By default, your library is located at:

```
<user>/FTS_tool_library
```

* Each folder inside `FTS_tool_library` acts as a **library category**.
* Files placed in these folders are automatically shared when your library is **enabled**.
* Other users on the local network can browse and download files from your library if visible.
* The ability to change the library directory is currently unimplimented but a priority for the next release

> [!NOTE]
> The library system was revived from version 1.1.0 and fully integrated into FTS 2.3.0!

---

### **Managing Your Library**

**Enable or Disable Your Library:**

* Use the FTS App to toggle your library visibility or modify the FTS-App config file.
* When disabled, other users will **not** see your shared files.

**Adding Files:**

* Simply place files inside any folder in `<user>/FTS_tool_library`.
* You can organize by folder name (e.g., `Projects`, `Documents`, `Tools`) to make browsing easier for others.

**Downloading from Other Libraries:**

* Navigate to the **Library tab** in the FTS App.
* Browse available folders from other users’ libraries.
* Click the file(s) you want to request.
* Accept the transfer in the requests area of the **Main tab**

> [!TIP]
> Make sure your machine has the **FTS App running** for others to access your library.

---

### **Best Practices**

* Keep folder names clear and descriptive to make it easy for others to find files.
* Only share files you have permission to distribute.

---

### **Security Note**

> [!CAUTION]
> Your FTS Library is accessable by **everyone** on your network. Share with caution.  
> You should always ensure you have authorization to share files on the network. 