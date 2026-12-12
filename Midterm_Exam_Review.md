# Android Development - Midterm Exam Questions & Solutions

**Course:** Mobile App Development 1 (ITNM3315)  
**Instructor:** Eng. Ibrahim O. I. Kaware  
**Institution:** Al-Aqsa University  
**Student Name:** Deema Al-Maqadma  
**Topic:** Midterm Exam Solved Bank (Modules 1.0 to 3.1)

---

## 📝 Exam Questions and Model Answers

### Question 1
**Statement:** It is best practice to hardcode text strings directly in the XML layout file.  
- [ ] True (صح)  
- [x] **False (خطأ)**  
> *Reason:* Strings should always be extracted to `res/values/strings.xml` for maintainability and localization.

---

### Question 2
**Statement:** System Apps and User Apps are at the top of the Android stack.  
- [x] **True (صح)**  
- [ ] False (خطأ)  
> *Reason:* The top layer (Layer 1) consists of both System and User applications.

---

### Question 3
**Question:** Which Java class is used to send messages to the Logcat?  
- [ ] a. Console  
- [ ] b. System.out  
- [x] **c. Log**  
- [ ] d. Logger  
> *Reason:* Android provides the `android.util.Log` class (`Log.d`, `Log.e`, etc.).

---

### Question 4
**Statement:** Android supports touch gestures such as swiping, tapping, and pinching.  
- [x] **True (صح)**  
- [ ] False (خطأ)  

---

### Question 5
**Statement:** The Android user interface is designed for touch screens.  
- [x] **True (صح)**  
- [ ] False (خطأ)  

---

### Question 6
**Statement:** System apps have no special status compared to user apps.  
- [x] **True (صح)**  
- [ ] False (خطأ)  
> *Reason:* Both system apps and third-party apps run with equal privileges on the application layer.

---

### Question 7
**Statement:** The Android SDK includes development tools such as debuggers, monitors, and editors.  
- [x] **True (صح)**  
- [ ] False (خطأ)  

---

### Question 8
**Statement:** The `intent.setType()` method is used to set the MIME type of the data.  
- [x] **True (صح)**  
- [ ] False (خطأ)  

---

### Question 9
**Question:** Which of the following is an example of an Android app mentioned in the slides?  
- [ ] a. Angry Birds  
- [x] **b. Pokemon GO**  
- [ ] c. Fortnite  
- [ ] d. Minecraft  
> *Reason:* Module 1.0 (Slide 9) displays Pandora, Pokemon GO, and Facebook Messenger.

---

### Question 10
**Statement:** Android Studio has monitors and performance tools.  
- [x] **True (صح)**  
- [ ] False (خطأ)  

---

### Question 11
**Statement:** For consistent UI appearance across different screen densities, `px` (actual pixels) are the recommended unit for specifying View dimensions.  
- [ ] True (صح)  
- [x] **False (خطأ)**  
> *Reason:* `dp` (density-independent pixels) is recommended for view dimensions, while `sp` is used for text. `px` is strictly discouraged.

---

### Question 12
**Statement:** Colors are typically defined using Hexadecimal codes.  
- [x] **True (صح)**  
- [ ] False (خطأ)  

---

### Question 13
**Statement:** You define the parent activity in the `AndroidManifest.xml` using `android:parentActivityName`.  
- [x] **True (صح)**  
- [ ] False (خطأ)  

---

### Question 14
**Statement:** In XML, attributes are used to define the properties of a View.  
- [x] **True (صح)**  
- [ ] False (خطأ)  

---

### Question 15
**Question:** Which of the following is a common Intent Action?  
- [ ] a. ACTION_RUN_APP  
- [ ] b. ACTION_DELETE_SYSTEM  
- [ ] c. ACTION_SLEEP  
- [x] **d. ACTION_VIEW**  

---

### Question 16
**Statement:** `onStop()` is called when the activity is no longer visible to the user.  
- [x] **True (صح)**  
- [ ] False (خطأ)  

---

### Question 17
**Question:** What is the correct way to reference a string resource named 'welcome_msg' in Java code?  
- [ ] a. @string/welcome_msg  
- [ ] b. Resources.welcome_msg  
- [ ] c. R.id.welcome_msg  
- [x] **d. R.string.welcome_msg**  

---

### Question 18
**Statement:** An AVD (Android Virtual Device) is a configuration that defines the characteristics of an Android phone or tablet to be simulated in the Emulator.  
- [x] **True (صح)**  
- [ ] False (خطأ)  

---

### Question 19
**Question:** Which layer of the Android stack gives access to core native Android system components and services?  
- [ ] a. Java API Framework  
- [x] **b. Native C/C++ Libraries**  
- [ ] c. Android Runtime  
- [ ] d. Linux Kernel  

---

### Question 20
**Question:** What does the 'TAG' typically represent in a logging statement?  
- [x] **a. The name of the class where the log originates**  
- [ ] b. The current time  
- [ ] c. The error code  
- [ ] d. The user's name  

---

### Question 21
**Question:** Which of the following is a touch gesture supported by Android?  
- [ ] a. Right-clicking  
- [ ] b. Hovering  
- [x] **c. Pinching**  
- [ ] d. Scroll-wheeling  

---

### Question 22
**Question:** Which layer of the Android platform architecture is responsible for threading and low-level memory management?  
- [ ] a. Java API Framework  
- [x] **b. Linux Kernel**  
- [ ] c. Hardware Abstraction Layer (HAL)  
- [ ] d. C/C++ Libraries  

---

### Question 23
**Question:** Which of the following is a library included in the Android SDK?  
- [ ] a. Photoshop  
- [x] **b. Maps**  
- [ ] c. Office Suite  
- [ ] d. Antivirus  

---

### Question 24
**Statement:** An Activity represents a single screen with a user interface.  
- [x] **True (صح)**  
- [ ] False (خطأ)  

---

### Question 25
**Question:** Which file must contain a declaration for every Activity in your app?  
- [ ] a. build.gradle  
- [ ] b. activity_main.xml  
- [x] **c. AndroidManifest.xml**  
- [ ] d. R.java  

---

### Question 26
**Statement:** Sensors in Android devices can discover user actions and respond to them.  
- [x] **True (صح)**  
- [ ] False (خطأ)  

---

### Question 27
**Statement:** The 'Back Stack' operates on a 'First-In-Last-Out' (FILO) basis.  
- [x] **True (صح)**  
- [ ] False (خطأ)  
> *Reason:* A Stack is intrinsically a LIFO / FILO data structure.

---

### Question 28
**Question:** Which voice command is mentioned as a feature of the Android home screen?  
- [ ] a. "Hey Siri"  
- [ ] b. "Cortana"  
- [ ] c. "Alexa"  
- [x] **d. "OK Google"**  

---

### Question 29
**Statement:** An app can use a system app to deliver an SMS message.  
- [x] **True (صح)**  
- [ ] False (خطأ)  

---

### Question 30
**Statement:** The Linux Kernel handles low-level memory management and threading.  
- [x] **True (صح)**  
- [ ] False (خطأ)