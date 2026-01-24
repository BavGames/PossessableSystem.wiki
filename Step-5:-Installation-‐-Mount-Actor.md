## Installation – Mount Actor

In this section, we fully set up the mount (vehicle/horse/chair, etc.) Blueprint: seats, seat points, enter/exit animations, notify names, the MoveComponentTo flow, and PawnPossess (driver possess) configuration.

---

# 1) Prepare the Mount Blueprint

1. Open your mount Blueprint from the Content Browser
   Examples: `BP_Car`, `BP_Horse`, `BP_Chair`
2. Blueprint type:

   * For things like a **chair / turret**: **Actor** is enough.
   * For drivable mounts like a **vehicle / horse**: **Pawn**, **Character**, or **Wheeled Vehicle Pawn** is recommended (PawnPossess mode).

---

# 2) Add `PossessableComponent`

1. In the **Components** panel → **Add**
2. Search for **Possessable Component**
3. Add it.

<img width="800" height="413" alt="image" src="https://github.com/user-attachments/assets/f2117da4-a06e-43c4-821e-e341f82ac1e5" />

### 2.1) `PossessableComponent` Base Settings (Details)

* **Mode**

  * `Attach Only`
    Only attach/detach (chairs, turrets, static mounts)
  * `Pawn Possess`
    When entering the driver seat, the controller possesses the mount pawn (vehicles, etc.)

* **Auto Pick Seat If None**: ✔ *(recommended)*
  If no SeatId is provided, it picks an available seat automatically.

* **Skip Enter Montage While Moving**: ✔ *(recommended)*

* **Skip Enter Montage Speed**: e.g. `150`

> Note: If the mount is moving fast, enter/exit montages can be skipped.
> In that case, the system uses a “direct attach/exit” behavior.

<img width="800" height="345" alt="image" src="https://github.com/user-attachments/assets/341ac3e6-5dc5-400a-9e67-d3fbbfcf5f26" />

---

# 3) Add Seat Components

Add one **PossessableSeatComponent** per seat.

1. **Components → Add**
2. Search: **PossessableSeatComponent**
3. Example names:

   * `Seat_Driver`
   * `Seat_P1`
   * `Seat_P2`

<img width="800" height="278" alt="image" src="https://github.com/user-attachments/assets/3cf769da-d7a8-4fa0-800c-5512641d28e9" />

---

# 4) Add and Position Seat Points

> **NOTE:** Seat Points are **not mandatory**.
> If you don’t use a Seat Point, the character attaches to the **seat component itself**, using the seat component’s **location + rotation**.
> If the seat component’s rotation does not match your animation (character facing the wrong direction), add a Seat Point to define the desired position/rotation via an arrow.
>
> If you will not use enter/exit animations, **do not use** `PossessablePoint`.
> `PossessablePoint` is designed especially for root-motion based workflows, and it is usually healthier to use it while movement is disabled.

It is recommended to add a **PossessablePoint** under each seat component.

1. Select `Seat_Driver` → **Add** → **PossessablePoint**
2. Move/rotate this arrow:

   * Move it to the exact sitting location
   * Rotate it to the direction you want the character to face (arrow forward)

> Code-side note: At `BeginPlay`, the seat component searches its child components and caches the first `PossessablePoint` as `SeatPoint`.
> If added as a child, it’s detected automatically.

<img width="800" height="328" alt="image" src="https://github.com/user-attachments/assets/0a1e405a-8a92-4f6d-b885-0202a7e403c1" />

---

# 5) Seat Base Settings (Per Seat)

For each `PossessableSeatComponent`, configure these in the Details panel:

### 5.1) `SeatId` (Very Important)

<img width="268" height="27" alt="image" src="https://github.com/user-attachments/assets/0f458cb4-bba9-4ed6-9eb7-7c6e3d0e5fca" />

Assign a `SeatId`:

* Driver: `Driver`
* Passengers: `P1`, `P2`, …

> The system sorts seats deterministically by `SeatId` to avoid index mismatches in networking.

### 5.2) Driver Seat

For the driver seat:

* **bIsDriverSeat**: ✔

<img width="268" height="30" alt="image" src="https://github.com/user-attachments/assets/0013b2b7-6534-438e-b935-61832013b0cf" />

### 5.3) Weapon Permission (Optional)

* **bCanUseWeapons**: ✔ if needed

<img width="268" height="29" alt="image" src="https://github.com/user-attachments/assets/254c669c-e9e3-4e37-8c14-24beb9348f86" />

### 5.4) Character Visibility and Scale (Optional)

* **bHideCharacterOnSeat**: hide the character while seated?

<img width="268" height="57" alt="image" src="https://github.com/user-attachments/assets/70e43f74-e130-442f-9d8d-6700a0a78f27" />

* **bOverrideCharacterScale** + **CharacterScaleOverride**: change scale while seated?

<img width="268" height="54" alt="image" src="https://github.com/user-attachments/assets/d632d421-9ec9-466d-a229-98db175ca071" />

> The system caches the original scale and restores it on exit.

---

# 6) Exit Settings (Full)

Seat Details → **Seat|Exit**:

### 6.1) `ExitDirection`

* **Default (Same Location)**
  Does not teleport the character; leaves them where they are.
* **Right / Left / Front / Back**
  Drops the character using an offset based on the seat direction.
* **Point Component**
  Uses a separate “exit point” component if you have one (via `GetPointComponent` / `ComputeExitLocation`).

<img width="268" height="169" alt="image" src="https://github.com/user-attachments/assets/149aef24-89ad-4fe0-9c29-a3165ed80751" />

### 6.2) `ExitOffsetDistance`

* Distance if Right/Left/Front/Back is selected: e.g. `150`

> Recommendation: For vehicles, `Right` + `150–250` usually works well.
> If you have an exit animation, you can also place a point/offset that matches the animation.

<img width="268" height="84" alt="image" src="https://github.com/user-attachments/assets/123daf14-f5e4-48fe-bb35-2bec2641b211" />

---

# 7) Animation System (Enter/Exit Montage + Notifies)

This part is for **animated** setup.
If you don’t want animations, leave Enter/Exit montages empty and skip this section.

## 7.1) Assign Montages

Seat Details → **Seat|Animation**:

* **EnterMontage**: normal enter montage
* **EnterMontage_Quick**: quick enter (optional)
* **ExitMontage**: normal exit montage
* **ExitMontage_Quick**: quick exit (optional)

<img width="600" height="261" alt="image" src="https://github.com/user-attachments/assets/1c27746a-5657-4136-9d65-a910f9b7c2f0" />

### Quick Rule (Important)

* If quick enter is requested but `EnterMontage_Quick` is **empty** → the system **attaches directly** without playing an animation.
* Same logic applies to exit: if quick montage is empty → direct exit.
* `Skip Entry Extras = True` triggers quick behavior.

<img width="600" height="215" alt="image" src="https://github.com/user-attachments/assets/f96ce3a4-1ccb-41a2-b695-9e8a6fa992e8" />

## 7.2) Control Attach/Detach With Notifies

Seat Details:

* **bUseNotifyForAttach** *(default: true)*
* **bUseNotifyForDetach** *(default: true)*

If enabled, your montages must contain these notifies.

### Notify Names (Must Match Exactly)

These names are set in Seat Details, and you must add notifies with the **same names** inside the montage:

* **AttachNotifyName**: `SeatAttach`
* **DetachNotifyName**: `SeatDetach`
* **EnterLoopNotifyName**: `AnimInstanceLoop`

> Flow (code-side):

* When `SeatAttach` fires: the system finalizes enter + (if PawnPossess) performs driver possess.
* When `SeatDetach` fires: the exit happens.
* When `AnimInstanceLoop` fires: handler sets `bSeatFullyEntered = true` (enter complete flag).
* If you have an enter montage, you can place `AnimInstanceLoop` around the middle of the animation.

<img width="600" height="139" alt="image" src="https://github.com/user-attachments/assets/188e6acb-7237-49d9-950e-08751ddc8cc4" />

---

# 8) MoveComponentTo (Smooth Movement During Enter/Exit) — Full Setup

This feature moves the character capsule smoothly using **MoveComponentTo** during animations instead of snapping instantly to the seat.

> If your animation does not support root motion, you can use this.
> If your animation uses root motion, it’s recommended to disable MoveComponentTo.

<img width="600" height="406" alt="image" src="https://github.com/user-attachments/assets/20e6ad0f-1bb9-4ae0-ba83-1dc1c78c85fa" />

## 8.1) MoveTo on Enter (Attach)

Seat Details → **Seat|MoveTo|Enter**

* **bUseMoveComponentToAttach**: ✔ enable
* **AttachMoveToNotifyName**: `AttachSeatMoveTo` *(default)*
* **AttachMoveOverTime**: e.g. `0.25`
* **bAttachEaseIn / bAttachEaseOut**: usually ✔
* **bAttachForceShortestRotationPath**: usually ✔

### What to Do in the Enter Montage

In the EnterMontage timeline:

1. At the moment the character should start moving toward the seat, add an **AnimNotify**

   * name: `AttachSeatMoveTo`
2. At the exact moment of sitting/attaching, add an **AnimNotify**

   * name: `SeatAttach`
3. When the seated loop starts, add an **AnimNotify**

   * name: `AnimInstanceLoop`

> Enter flow:

* `AttachSeatMoveTo` → capsule moves toward seat origin using MoveComponentTo
* `SeatAttach` → MoveTo stops, character snaps, state becomes locked, driver possess occurs if needed
* `AnimInstanceLoop` → “fully entered” flag is set

<img width="600" height="421" alt="Group 77" src="https://github.com/user-attachments/assets/75bb23a3-bbb9-4956-8712-c079163b1354" />

## 8.2) MoveTo on Exit (Detach)

Seat Details → **Seat|MoveTo|Exit**

* **bUseMoveComponentToDetach**: ✔ enable
* **DetachMoveToNotifyName**: `DetachSeatMoveTo` *(default)*
* **DetachMoveOverTime**: e.g. `0.25`
* **bDetachEaseIn / bDetachEaseOut**: usually ✔
* **bDetachForceShortestRotationPath**: usually ✔

### What to Do in the Exit Montage

In the ExitMontage timeline:

1. When the character should start sliding toward the exit location, add notify

   * name: `DetachSeatMoveTo`
2. At the exact detach moment, add notify

   * name: `SeatDetach`

> Exit flow:

* `DetachSeatMoveTo` → capsule moves to the exit offset location in seat space
* `SeatDetach` → MoveTo stops + `Exit_Server` is executed

<img width="600" height="356" alt="Group 78" src="https://github.com/user-attachments/assets/4085ca80-5b80-4a72-822e-e5d6d3d65123" />

---

# 9) What if Notifies Are Missed? (Fail-safe)

To prevent the system from getting stuck if notifies do not fire, a fallback timer is used:

* If enter montage is playing but `SeatAttach` never fires → after montage duration + small delay, **FinalizeEnter_Fallback** runs.
* If exit montage is playing but `SeatDetach` never fires → at the end of the montage, **Exit_Server** is triggered by timer.

> This may recover in some cases, but for correct behavior you must place the required notifies.

---

# 10) PawnPossess Mode (Driver Seat Driving)

If `PossessableComponent → Mode = PawnPossess`:

* When entering the driver seat:

  * The character’s controller possesses the mount pawn.
  * If you use `APossessableController`, it sets the `CurrentPossessable` reference.

### Requirements

* The mount Blueprint must be a **Pawn** (not Actor).
* The driver seat must have **bIsDriverSeat** enabled.

> Note: If attach is driven by notify, possession happens at the `SeatAttach` moment.
> If there is no animation (direct attach), possession happens immediately.

---

# 11) `OnSeatEvent` (Optional Blueprint Event)

On the `PossessableComponent`:

* You can bind to the **OnSeatEvent** event.

Especially:

* When `SendEnterPressedEvent()` is called, it broadcasts with eventName `"EnterPressed"`.
* `OnSeatEvent` can listen to montage notifies and forward notify names + seat id to Blueprint.

With this system you can:

* Handle input like “E pressed” on the mount side (open UI, etc.)
* Add notifies such as `OpenDoor` / `CloseDoor` to your animations, and trigger door actions synced with enter/exit.
* Since it’s modular, you can implement any custom logic you want.

<img width="600" height="207" alt="image" src="https://github.com/user-attachments/assets/6482945b-7136-4302-a3c3-8418f8f952fe" />

---

# 12) Idle and Blend Spaces

In the animation section, you can add Idle and Blend Spaces ([2D] or [3D]).

* If you don’t want Blend Spaces, **Idle is required**.
* Blend Spaces are optional.

<img width="600" height="120" alt="image" src="https://github.com/user-attachments/assets/2fc95055-e726-4b68-9f4c-596dc3cda598" />

> Note: All of these setups are included in the sample project.
> You can download the sample project to copy the Blueprints, or review it to see how everything is implemented.

---
