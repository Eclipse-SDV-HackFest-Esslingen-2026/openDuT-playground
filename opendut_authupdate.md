# Esslingen Hackfest 2026 – OpenDuT Enhancements

## Overview

During the Esslingen Hackfest 2026, I worked on extending the OpenDuT platform with new ideas focused on improving both **security** and **user experience**. The main goal was to introduce controlled access to devices and enhance the overall usability of the interface.

---

## Idea 1: Device Authentication with PIN

The primary idea was to introduce a **PIN-based authentication system** for device access within OpenDuT.

### Motivation

In the current setup, users can connect to any available device in a cluster without restrictions. This can be problematic in shared environments where multiple users interact with the same infrastructure.

<img width="1400" height="526" alt="image" src="https://github.com/user-attachments/assets/a7496fb3-7c7b-46cf-b850-53ff88fae8e3" />


### Proposed Solution

* Each device is assigned a **PIN during configuration**
* When creating a cluster, users define a PIN for each device
* To connect or select a device, a user must provide the **correct PIN**

### Expected Benefits

* Prevent unauthorized access to devices
* Improve control in multi-user environments
* Add a lightweight security layer without complex setup

---

<img width="1400" height="814" alt="image" src="https://github.com/user-attachments/assets/794447ef-231f-4f0a-8c9c-68e398c1e92d" />

<img width="1400" height="814" alt="image" src="https://github.com/user-attachments/assets/4604583b-73bf-4c99-9dc9-6d3075c9597d" />

The development was not finished within the hackfest but oyu can see that while creating the cluster we could see the PIN which was used while setting it up and we can add an auth layer to check if the pin is correct

## Idea 2: Dark Theme for OpenDuT

In addition to security improvements, we also explored enhancing the UI by introducing a **dark theme**.

### Motivation

* Improve visual comfort during long usage sessions
* Align with modern UI standards
* Provide users with personalization options

### Proposed Solution

* Add a toggle to switch between light and dark mode
* Use theme-based styling (e.g., CSS variables)
* Ensure consistency across all UI components

### Expected Benefits

* Better user experience
* Reduced eye strain
* More modern and customizable interface

---

## Summary

At the Esslingen Hackfest 2026, the focus was on:

* Introducing a **PIN-based authentication concept** for device access
* Enhancing OpenDuT with a **dark mode feature**

These ideas aim to make OpenDuT more **secure, user-friendly, and aligned with modern software expectations**.

---
Contributors - Abhishek Vijay Potekar & Raihan Soniwala
