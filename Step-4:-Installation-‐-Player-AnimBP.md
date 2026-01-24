## Installation – Player AnimBP (Animation Blueprint Setup)

In this section, we add the **Possessable System** to the player’s **Animation Blueprint**.
We will only prepare the required references and nodes so they can be used inside the AnimBP.

---

## 1) Open the Character Animation Blueprint

1. In the Content Browser, locate the **Player Animation Blueprint** (e.g. `ABP_Manny`).
2. Double-click it to open.

---

## 2) Get the `CharacterSeatHandler` Component on Begin Play and Store It

We will fetch the `CharacterSeatHandler` from the character when the AnimBP starts and store it in a variable.

1. Right-click in the **AnimBP Event Graph** panel.
2. Search for **Blueprint Begin Play** and add the event.
3. Get the character reference and call **Get Seat Link (Message)**.
4. From the **Seat Link** output pin, right-click and select **Promote to Variable**.
5. The setup should look like the image below.

<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/7064b8e0-731e-4c7b-8225-fdc0a98aa95f" />

> The Seat Handler is now accessible inside the Animation Blueprint.

---

## 3) Available Nodes on the Seat Handler Side

You can now use the following nodes inside the AnimBP:

* **Seat Fully Entered**
  Checks whether the character is fully seated on a mount.

* **Current Use Two Hand IK**
  Determines whether the character’s arms should be attached to any part of the mounted actor.

* **Two Hand IK Index**
  The index of the seat used for arm attachment.

---

## 4) Recommended Basic Usage

First, we need to store whether the character is seated inside the AnimBP.

1. In the **Event Blueprint Update Animation** event, call **SeatFullyEntered** from the Seat Handler.
2. Save the result to a boolean variable.

The setup should look like this:

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/196fe2a4-b6d2-466e-916a-13118607ad4e" />

> The Animation Blueprint now knows whether the character is seated on an actor.

---

## 5) AnimBP Bone Settings (Optional)

If the character’s arms will be attached to parts of the mounted actor, we need to define related variables in the AnimBP.

1. Create a function named **BoneSettings**.
2. Inside this function, define and set the variables as shown below.

<img width="800" height="392" alt="image" src="https://github.com/user-attachments/assets/dd17b242-1963-400a-87c9-a41eae656a4c" />

3. Call this function when **SeatFullyEntered** is set, as shown below.

<img width="800" height="237" alt="image" src="https://github.com/user-attachments/assets/3097def3-578f-4206-a844-d08775cad64f" />

---

## 6) Animation Layer

Now, let’s add an **Animation Layer** to control the character’s arms.

1. Create a new Animation Layer (the name is optional, we used `IK_Possesable_Layer`).
2. Open the `IK_Possesable_Layer` function.
3. From the **Details** panel, add a new input.

<img width="800" height="308" alt="image" src="https://github.com/user-attachments/assets/b3b73589-52c3-400d-9652-2faf36c2c2e7" />

4. Cache the input so it can be reused later.

<img width="800" height="294" alt="image" src="https://github.com/user-attachments/assets/381b7637-8802-4087-8b60-6a945b3bbf3f" />

To avoid unnecessary processing, we disable this logic when it’s not needed:

5. Add **Blend Poses by Bool** to the output.
6. Control it using **UseTwoHandIK** from the Seat Handler.

<img width="800" height="817" alt="image" src="https://github.com/user-attachments/assets/dec147ce-9497-44e1-a0de-d7998cc74f05" />

7. Connect the previously added **BoneConnector** node to the **False** input.

<img width="800" height="407" alt="image" src="https://github.com/user-attachments/assets/332d18f7-3315-49fd-b3b4-f51f943ebdd9" />

> The purpose here is to avoid unnecessary calculations when the character is not seated or when the current seat does not use arm attachment.
> Sending an empty pose reduces processing cost.

---

### True Branch Setup

1. Add **Two Bone IK** and **Transform (Modify) Bone** nodes.
2. Connect them to the **True** input of **Blend Poses by Bool**.

<img width="800" height="332" alt="image" src="https://github.com/user-attachments/assets/027565bd-7117-4cd7-adb2-0d5d973f169f" />

3. Configure **Two Bone IK** and **Transform (Modify) Bone** settings from the Details panel as shown below.

<img width="800" height="726" alt="Frame 75" src="https://github.com/user-attachments/assets/1ae682e5-c327-4e63-abde-f9a1524d5090" />

This setup is for the **right hand**.

4. Duplicate the **Two Bone IK** and **Transform (Modify) Bone** nodes and apply the same logic for the **left hand**.

Final result:

<img width="800" height="428" alt="image" src="https://github.com/user-attachments/assets/7334058a-8ca9-4840-a175-181e62b4f656" />

5. Finally, feed the transforms configured in the **BoneSettings** function into these nodes.

<img width="800" height="522" alt="image" src="https://github.com/user-attachments/assets/1fa5ba3e-b6aa-4ade-a6d9-d89bde0f31e7" />

---

## 7) Animation Linking

We’ve reached the final stage of the Animation Blueprint setup.

1. Open the **AnimGraph** panel.
2. Right-click on an empty area and search for `ABP_Anim_Graph_Mount`.
3. Select the `ABP_Anim_Graph_Mount` function.

<img width="800" height="455" alt="image" src="https://github.com/user-attachments/assets/a239d00a-1936-4645-a928-8928304a679b" />

4. Select the added function and, from the Details panel, enable **Expose As Pin** for `SeatLink`.

<img width="800" height="230" alt="image" src="https://github.com/user-attachments/assets/0bdc4016-2fb8-41ad-b934-96c12a8a41b3" />

5. Connect `ABP_Anim_Graph_Mount` and `IK_Possesable_Layer`, then cache the result.

Final layout:

<img width="800" height="171" alt="image" src="https://github.com/user-attachments/assets/e2ca2803-7744-42a6-a584-145b6065590b" />

6. Connect a **Blend Poses by Bool** node to the **Output Pose**.

Since animation montages will be used later, make sure to connect the montage slot (e.g. `DefaultSlot`) **after** the Blend Poses by Bool node.
You can use any slot name that fits your setup.

<img width="800" height="211" alt="image" src="https://github.com/user-attachments/assets/5de75ea3-2c3e-47d8-859e-c9bdb76d5e89" />

---

### Final Result

Below is an example of the final setup with all nodes connected:

<img width="800" height="260" alt="image" src="https://github.com/user-attachments/assets/01055072-3143-44a6-97bb-c6a6ab313ee5" />

> **Note:**
> All of these setups are included in the sample project.
> You can either copy the code directly or review the project to understand how everything is implemented.

---