
# ✅ Mac Disaster Recovery Checklist (CCC Bootable Clone + Alternatives)

> **Keep this file in your NAS “Disaster Recovery” folder.**  
> Print a copy and store it with your external NVMe clone.

---

## 🧾 Metadata
- **Generated At:** __NOW_TS__
- **Computer Name:** __COMPUTER_NAME__
- **Host Name:** __HOST_NAME__
- **Model Identifier:** __MODEL_ID__
- **Serial Number:** __SERIAL__
- **macOS Version (at generation):** __OS_VER__

---

## 🧭 Decision Tree (TL;DR)

1. **Mac won’t boot / macOS corrupt?**
   - ☐ Try **Option 1**: **Boot directly from the CCC clone** (fastest path to get back to work).
   - ☐ Then decide whether to continue from clone temporarily or perform **Option 2** to restore internal SSD.

2. **Clone is old / partially damaged?**
   - ☐ Use **Option 3**: **Reinstall macOS** on internal, then **Migration Assistant** from the clone (cleaner, slower).

---

## Option 1 — Boot and Work Directly From the Clone (Fastest)

**Goal:** Get back to a working desktop in minutes by booting from the external NVMe clone.

### Steps
- ☐ Connect the **Thunderbolt NVMe** (your CCC clone).
- ☐ **Shut down** the Mac completely.
- ☐ **Press and hold** the Power button until **Startup Options** appears.
- ☐ Click the external drive (may appear as **“EFI Boot”** or your clone’s name) → **Continue**.
- ☐ Log in and verify your desktop/apps.

### After You’re In
- ☐ Confirm critical apps (Xcode, IDEs, comms) open.
- ☐ Decide:
  - ☐ Keep working off the clone for now, **or**
  - ☐ Proceed to **Option 2** to restore the internal SSD.

---

## Option 2 — Full Restore of Internal SSD Using CCC (Recommended)

**Goal:** Put your internal SSD back exactly as it was when last cloned.

### Prep
- ☐ Ensure the **clone boots** (Option 1). You’ll run CCC **from the clone**.
- ☐ Confirm the external clone has sufficient/healthy data (latest successful task).

### Steps
1) **Erase & Prepare Internal Disk**
- ☐ Reboot to **macOS Recovery** (hold Power → **Options** → Continue).
- ☐ Open **Disk Utility** → **View: Show All Devices**.
- ☐ Select the **internal physical disk** (topmost for your internal SSD).
- ☐ **Erase** → Format: **APFS**, Name: *Macintosh HD* (or preferred), Scheme: **GUID**.
- ☐ Quit Disk Utility.

2) **Startup Security (Apple Silicon)**
- ☐ In menu bar: **Utilities ▸ Startup Security Utility**.
- ☐ Verify **“Allow booting from external or removable media”** is enabled (usually already OK).

3) **Boot Back Into the Clone**
- ☐ From Startup Options, select the external clone again and boot.

4) **Clone Back to Internal with CCC**
- ☐ Launch **Carbon Copy Cloner**.
- ☐ **Source:** External clone (the current boot volume).
- ☐ **Destination:** Internal *Macintosh HD* (erased earlier).
- ☐ **Task Type:** Smart Update (copies differences, includes boot support).
- ☐ **Snapshot policy:** Keep 1–3 snapshots (optional).  
- ☐ Run the task and **wait until CCC reports success**.

5) **Switch Default Boot Back to Internal**
- ☐ **Restart** the Mac → hold Power → **Startup Options** → choose **Macintosh HD** → Continue.
- ☐ Once in, set **System Settings ▸ General ▸ Startup Disk** → select **Macintosh HD** → **Restart**.

### Post-Restore Sanity Checks
- ☐ Sign into **iCloud**, **App Store** if prompted.
- ☐ Verify critical apps (IDE, browsers, password manager).
- ☐ Confirm key folders and recent files exist.
- ☐ Run software update: **System Settings ▸ General ▸ Software Update**.
- ☐ Run a **Time Machine** backup immediately.

---

## Option 3 — Reinstall macOS + Migrate From Clone (Clean Restore)

**Use if** your clone is too old/corrupted or you prefer a clean OS layer.

### Steps
- ☐ Boot to **Recovery** → **Reinstall macOS** onto the internal SSD.
- ☐ After first boot, run **Migration Assistant**:
  - Source = **From a Mac, Time Machine, or disk** → choose your **CCC clone**.
  - Migrate **Users + Applications + Other files** as desired.
- ☐ Reinstall any apps that don’t migrate cleanly.
- ☐ Update macOS/apps, verify environment.

---

## 🧪 Quarterly Test (Highly Recommended)
- ☐ **Once a quarter**, boot from the clone (Option 1) to confirm it still works.
- ☐ Open CCC and confirm the **last task ran successfully**.
- ☐ Update this checklist if your process changes.

---

## ☂️ Complementary Protections

- **Time Machine** (versioned history):
  - ☐ NAS share with quota and dedicated Time Machine user.
  - ☐ Restore individual files/older versions as needed post-recovery.

- **Cold/Offsite Backup** (20TB external HDD):
  - ☐ Monthly plug-in → run CCC job (Documents, Photos, Repos, DB dumps).
  - ☐ Eject/unmount after completion.

- **Cloud/Sync (Optional)**:
  - ☐ iCloud Drive / Dropbox for critical docs.
  - ☐ GitHub for repos (watch for uncommitted changes).

---

## 🔧 Handy Commands & References (Use When Needed)

- **List disks/volumes:**
  ```bash
  diskutil list

### What you get

Running the script creates a file like:

It includes:
- A **decision tree** for which recovery path to use.
- **Step-by-step** instructions for:
  - Booting & working from the clone.
  - Full CCC restore back to internal.
  - Clean macOS reinstall + Migration Assistant.
- **Post-restore checks**, quarterly test plan, and handy terminal commands.

Want me to add a **CCC preconfigured task plan** (names, schedule, and mount/eject automation) right into the checklist as an appendix?