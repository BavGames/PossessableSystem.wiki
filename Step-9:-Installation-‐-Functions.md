# Installation – Functions

This project does **not** include a built-in interaction system.
For that reason, the purpose of each function is explained below.

The sample project includes a **basic interaction system**, but if your own project already has one, it is recommended to use **your existing interaction system** instead.

This section explains the functions that can be called from **Blueprint** within the **Possessable System**.

---

## PossessableComponent

### **Enter**

Starts seating / mounting the selected character (`PlayerCharacter`) into the specified seat.

* If `SeatId` is provided, the system attempts to enter that seat.
* If `SeatId = None` and **Auto Pick Seat If None** is enabled, the system places the character in the first available seat.
* If `bSkipEntryExtras = true`, the system uses **quick enter** logic
  (plays the Quick montage if available, otherwise attaches instantly).

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/02baa72a-7d64-4c85-9a62-8ee8cb8bfa10" />

---

### **Exit Occupant**

Forces the specified character to exit the seat they are currently occupying.

* If `bSkipExitExtras = true`, **quick exit** logic is applied
  (plays the Quick Exit montage if available, otherwise exits instantly).

<img width="500" height="189" alt="image" src="https://github.com/user-attachments/assets/214c8669-b5ba-4d95-8bfd-150da73a15ff" />

---

### **Exit Driver**

Exits **only the driver** from the mount.

* Usually called from **driver input** (e.g. pressing `E`).
* In **Pawn Possess** mode, this is the most practical node for exiting the vehicle.

<img width="500" height="179" alt="image" src="https://github.com/user-attachments/assets/64e3dc84-f18b-4078-9e42-9fb294661eff" />

---

### **Change Seat For Self**

Attempts to change seats using the pawn currently in the **driver seat**.

* Typically used for in-vehicle seat switching scenarios.

<img width="500" height="157" alt="image" src="https://github.com/user-attachments/assets/935e71c8-a0af-4e05-97f8-e67b46842232" />

---

### **Change Seat For Pawn**

Moves the specified pawn to another seat.

* If `TargetSeatId` is provided, the pawn switches to that seat (if available).
* If `TargetSeatId = None`, the system may select a random empty seat (based on rules).

<img width="500" height="176" alt="image" src="https://github.com/user-attachments/assets/c7ab341e-9848-4830-805d-1e1e19cdf5a6" />

---

### **Is Seat Occupied**

Checks whether the given `PossessableSeatComponent` is occupied.

* Commonly used for UI logic or “seat is occupied” warnings.

<img width="500" height="148" alt="image" src="https://github.com/user-attachments/assets/f9935afc-06bc-4a7e-a192-97a332594b6a" />

---

### **Can Exit Now**

Checks whether the character is currently allowed to exit.

* Used to block exits while the character is in **enter animation** or **pending enter** state.

<img width="500" height="119" alt="image" src="https://github.com/user-attachments/assets/5c2d79f1-b49b-4e85-883b-d8649e0fa0a3" />

---

### **Force Detach All Occupants**

Forcibly detaches **all occupants** (driver + passengers).

* Intended for scenarios like mount destruction, death, or explosion.
* Example: vehicle explodes → everyone is thrown out.

<img width="500" height="145" alt="image" src="https://github.com/user-attachments/assets/6a868379-b410-4d95-9a86-61576ab62edd" />

---

### **Send Enter Pressed Event**

Broadcasts an `"EnterPressed"` event on the mount.

* Multicasts from the server in multiplayer.
* Blueprints listening to **OnSeatEvent** can capture this.
* Useful for forwarding interaction input (e.g. “E pressed”) to the mount.

<img width="500" height="167" alt="image" src="https://github.com/user-attachments/assets/8119b9d1-f111-45f5-85d9-cdf775e7a9db" />

---

### **Get Driver Character**

Only meaningful in **Pawn Possess** mode.
Returns the character that is **actually driving** the mount (after possession).

<img width="500" height="92" alt="image" src="https://github.com/user-attachments/assets/4fa5c292-3409-43db-ab55-49a3677e4d5d" />

---

## CharacterSeatHandler (Character Component)

### **Is Seated**

Checks whether the character is currently seated on a mount.

* `true` means the character occupies a seat.

<img width="500" height="113" alt="image" src="https://github.com/user-attachments/assets/a0cca864-7bf2-440b-be58-050897476a4a" />

---

### **Request Exit**

Requests an exit from the character side.

* If the character is seated, it sends an exit request to the mount’s `PossessableComponent`.
* If `bSkipExitExtras = true`, quick exit behavior is applied.

<img width="500" height="168" alt="image" src="https://github.com/user-attachments/assets/ec92cff8-95e4-4108-bbb4-50c6e46e8ae5" />

---

### **Change Seat**

Requests a seat change within the current mount.

* `TargetSeatId` selects the destination seat.
* If `None`, the system moves the character to a random available seat.

<img width="500" height="153" alt="image" src="https://github.com/user-attachments/assets/3a2f9c67-b219-4eaf-a24e-077110c8109e" />

---

## CharacterSeatHandler – Read-Only States (Not Functions)

These are **not functions**, but **read-only variables** exposed to Blueprint.

### **bCanUseWeapons**

Indicates whether the character can use weapons in the current seat.

* The value comes from the `bCanUseWeapons` setting on the active `PossessableSeatComponent`.

<img width="500" height="99" alt="image" src="https://github.com/user-attachments/assets/68e478cd-6604-49df-b464-47b65ad8f460" />

---

### **Clear Seat Anim Data**

Resets seat-related animation data stored on the character.

* Usually cleared automatically during exit.
* Can be used manually if a forced reset is needed.

<img width="500" height="135" alt="image" src="https://github.com/user-attachments/assets/f47a4aa6-31b2-4ac3-b306-7d9837f5eaf6" />

---

## PossessableSeatComponent (Seat)

> **Note:**
> `PossessableSeatComponent` is usually **not something you call functions on**.
> It is primarily a **configuration component**.
>
> In Blueprint, it is mostly passed as a reference to functions such as **Is Seat Occupied**.

---

> **Note:**
> All of these features are included in the sample project.
> You can download the sample project to copy the Blueprints or inspect them directly.

> The project contains more functionality than what is described in this document.
> Everything is not documented in full detail to avoid unnecessary complexity.
> You can explore the sample project further, or reach out via our Discord server to discuss advanced use cases.

---