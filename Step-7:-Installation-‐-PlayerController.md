## PlayerController (PossessableController) – What It Does and Why It Exists

This section explains **what `APossessableController` is**, **when it is needed**, and **why it was added to the project**.

---

## General Purpose

**PossessableController** is a **helper PlayerController** designed mainly for mounts (vehicles, horses, etc.) that operate in **PawnPossess** mode.

Its main goals are:

* Safely tracking the **possession** process when entering the driver seat
* Handling edge cases when a player leaves the game or their pawn is destroyed:

  * Preventing the **driver seat from remaining occupied**
  * Ensuring seat state is **properly cleaned up**
  * Managing the Controller–Mount relationship in a controlled way

In short:
👉 *It exists to prevent the system from breaking if a driver leaves the game.*

### What happens if you don’t use it?

Using `PossessableController` is **optional**, not mandatory.
However, if you don’t use it—especially in **multiplayer**:

* If you are driving a vehicle and disconnect:

  * The **vehicle may be destroyed**
  * Your **character may remain in the world**
* When using `PossessableController`:

  * You are automatically ejected from the vehicle
  * Your character is cleaned up correctly on disconnect

---

## When Is It Required?

### ✔ REQUIRED / STRONGLY RECOMMENDED

If:

* `PossessableComponent → Mode = PawnPossess`
* The player **actually drives** a mount (vehicle, horse, etc.)
* Your project includes **multiplayer disconnect / leave game** scenarios

👉 **Using `PossessableController` is highly recommended.**

---

### ❌ NOT NECESSARY

If:

* You only use chairs, turrets, or static mounts
* `Mode = AttachOnly`
* Possession never changes

👉 A normal `PlayerController` is sufficient.

---

## How the System Works

### 1) When Entering the Driver Seat

* `PossessableComponent` detects that the driver seat is entered.
* If `Mode = PawnPossess`:

  * The `PlayerController` **possesses** the mount pawn.
  * If the controller type is **`APossessableController`**:

    * `SetCurrentPossessable()` is called
    * The controller now **knows which mount it is driving**

---

### 2) When the Player Leaves the Game (`PawnLeavingGame`)

`APossessableController::PawnLeavingGame()` is overridden.

This function does the following:

1. If the controller currently possesses a pawn
2. And it is still linked to a mount (`CurrentPossessable` is valid):

   * The **driver seat is automatically exited**
   * Meaning:

     * The occupants array is cleaned
     * The driver seat is freed
     * Other clients see the correct state

This prevents the classic bug:

> “The player disconnected, but the vehicle still looks like it’s being driven.”

---

### 3) Should the Pawn Be Destroyed? (`bDestroyPawnOnLeave`)

`PossessableController` exposes the following setting:

```cpp
bDestroyPawnOnLeave
```

#### `true` (default)

* Unreal Engine’s default behavior
* Pawn is cleaned up and destroyed

#### `false`

* Pawn is **not destroyed**
* Controller **unpossesses** the pawn
* Pawn remains in the world

This is useful for scenarios like:

* Character freezing in place after disconnect
* AI taking over the pawn
* Spectator systems

---

## Blueprint Setup

### 1) Change the PlayerController

From **Project Settings → Maps & Modes**:

* Set **Player Controller Class** to:

  * `BP_PossessableController` (derived from `APossessableController`)

Or inside your **GameMode**:

* Set `PlayerControllerClass` accordingly
* If you already have a custom PlayerController, you can simply change its parent class to `PossessableController`

---

### 2) Is Any Extra Blueprint Work Required?

No.
This controller works **fully automatically**.

* No manual node calls required
* Does not interfere directly with Enter / Exit logic
* Exists purely for **edge-case cleanup and safety**

---

## Summary (TL;DR)

* **`APossessableController`** is the safety belt of **PawnPossess** mode
* If a player disconnects while driving a mount:

  * The driver seat is automatically released
  * Seat state remains consistent
* Not required for AttachOnly mode
* **Strongly recommended for multiplayer projects**
