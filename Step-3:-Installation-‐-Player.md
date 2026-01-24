## Installation – Player (Character Setup)

In this section, we add the **Possessable System** to the player character.
We will only add the required components and prepare the nodes that can be called from the Blueprint side.

---

## 1) Open the Character Blueprint

1. In the Content Browser, locate your **Player Character Blueprint** (e.g. `BP_PlayerCharacter`).
2. Double-click it to open.

---

## 2) Add the `CharacterSeatHandler` Component

1. Go to the **Components** panel on the left.
2. Click **Add**.
3. Search for **CharacterSeatHandler**.
4. Select the component and add it to the character.

<img width="800" height="274" alt="image" src="https://github.com/user-attachments/assets/58e36a69-4430-42e2-94f4-19f14d53f996" />

> This component stores information such as whether the character is seated, which mount they are on, and which seat they occupy.
> It also helps manage exit and seat change operations.

---

## 3) Add the `BPI_SeatLink` Interface to the Character

1. Open the **Class Settings** of the character.
2. In the **Implemented Interfaces** section, click **Add**.
3. Search for **BPI_SeatLink**.
4. Select and add the interface to the character.

<img width="800" height="277" alt="image" src="https://github.com/user-attachments/assets/6ed72131-d6d0-4733-ac5e-673056edb369" />

> This interface helps access and call the `CharacterSeatHandler` component inside the character.

---

## 4) Configure the Added Interface

After adding the `BPI_SeatLink` interface, a new function will appear under the **Interfaces** category in the character’s Functions panel: **Get Seat Link**.

1. Open the **Get Seat Link** function.
2. Connect and return the `CharacterSeatHandler` component reference.

<img width="800" height="268" alt="image" src="https://github.com/user-attachments/assets/9ac0252a-259a-498d-8325-7466c03256fc" />

---

## 5) Configure Incoming Damage

If your character should receive damage while mounted on an actor, you can configure this from the **Details** panel of the `CharacterSeatHandler` component.

Set **BulletCollision** to the collision channel used by your projectile.

<img width="800" height="388" alt="image" src="https://github.com/user-attachments/assets/2927acf2-1fee-4844-abe2-d0519c82c37a" />

---

## 6) Available Nodes on the Character Side

You can now use the following nodes in the character Blueprint:

* **Is Seated**
  Checks whether the character is currently seated on a mount.

* **Request Exit**
  Requests an exit if the character is seated.

  * If `bSkipExitExtras` is set to `true`, the system performs a “quick exit”.

* **Change Seat**
  Used to switch to another seat on the same mount.

  * Input: `TargetSeatId` (e.g. `Driver`, `P1`, `P2`)

---

## 7) Recommended Simple Usage (With Input)

In the character Blueprint (Event Graph):

### “E” Key = Exit

1. Add an input event such as `InputAction Interact (E)`.
2. Call **Is Seated** from the `CharacterSeatHandler` reference.
3. If `true` → call **Request Exit**.

### “1 / 2” Keys = Change Seat

1. Example: Press `1` → **Change Seat** (`TargetSeatId`: `"Driver"`)
2. Example: Press `2` → **Change Seat** (`TargetSeatId`: `"P1"`)

> **Note:**
> `TargetSeatId` values must match the `SeatId` field of the seat components on the mount.

---