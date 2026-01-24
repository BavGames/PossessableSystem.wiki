## Installation – Blend Spaces

> If you plan to use **only an Idle animation**, you can leave the Blend Spaces section empty.

Seats support **Blend Spaces**, but using them is **optional**.
You can rely solely on an Idle animation if that fits your use case.

For certain rideable actors (e.g. **horses, motorcycles**), Blend Spaces can significantly improve realism—especially for:

* Turning left / right
* Acceleration and deceleration
* Adjusting the character’s pose relative to the mounted actor’s movement

You can use either **Blend Space 1D** or **Blend Space 3D**.
The seat system supports **both**.

If you use **Blend Space 3D**, you must send rotation data from the mounted actor.
Below is an example of how to send rotation values—you can adapt this logic based on your own actor.

<img width="800" height="120" alt="image" src="https://github.com/user-attachments/assets/d204c723-7726-4e48-bc76-ff35041a9ce2" />

---

## Installation

1. Open the Blueprint class of the actor you want to configure.
2. From the top menu, click **Class Settings**.
3. In the **Interfaces** section, click **Add**.
4. Search for **BPI_AnimBoneSettings** and select the interface.

<img width="800" height="198" alt="image" src="https://github.com/user-attachments/assets/fc1a33f6-401c-4e5f-8865-de16452980f4" />

---

After adding **BPI_AnimBoneSettings**, a new function named **Get Mounted Rotate** will appear under the **Interfaces** section.
Open this function.

<img width="800" height="149" alt="image" src="https://github.com/user-attachments/assets/b5201ab4-ec36-4908-858d-4219166c4838" />

---

The rotation you return from this function is automatically processed by the Blend Space.

In this example, rotation values are calculated based on the actor’s speed, but you can generate and send any rotation logic that fits your actor.

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/bb4c0118-4712-4c68-89a5-11d8386add41" />

---

### Example Blend Space 3D Settings

Based on the rotation values sent above, an example **Blend Space 3D** configuration looks like this:

<img width="800" height="626" alt="image" src="https://github.com/user-attachments/assets/773348d6-0959-4a45-9715-1837d91cbb82" />

---

### Animation Graph Setup

Below is an example of how the animations are arranged inside the Animation Blueprint:

<img width="800" height="441" alt="image" src="https://github.com/user-attachments/assets/712e27d3-a4e0-4eff-b5e6-92e9969f33ce" />

---