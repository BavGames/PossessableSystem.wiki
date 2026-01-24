## Installation – Hand

### What Is Hand Setup in This System?

Hand setup allows the character’s hands to attach to specific locations on the mounted actor.
In **Step 4: Installation – Player AnimBP**, we already configured the animation-side setup.
Now, we will configure the mounted actor side.

<img width="800" height="292" alt="image" src="https://github.com/user-attachments/assets/8d467ba9-fdbe-4978-a263-8148c8858b62" />

---

## Installation

1. Open the Blueprint class of the actor you want to configure.
2. From the top menu, click **Class Settings**.
3. In the **Interfaces** section, click **Add**.
4. Search for **BPI_AnimBoneSettings** and select the interface.

<img width="800" height="198" alt="image" src="https://github.com/user-attachments/assets/fc1a33f6-401c-4e5f-8865-de16452980f4" />

---

After adding **BPI_AnimBoneSettings**, a new function named **Get Bone Settings** will appear under the **Interfaces** section.
Open this function.

<img width="800" height="222" alt="image" src="https://github.com/user-attachments/assets/bcdd24ee-4851-4c93-949d-dfa34ea2e715" />

---

The **Get Bone Settings** function has an **array output**.
Connect a **Make Array** node to this output.

<img width="800" height="383" alt="image" src="https://github.com/user-attachments/assets/8e256507-c6b1-495e-8dc9-b873e54900f3" />

---

In the **Make Array** node, add as many elements as the number of seats that will use hand IK.

In this example, the vehicle has **2 seats**, so **2 elements** are added.

<img width="800" height="212" alt="image" src="https://github.com/user-attachments/assets/1b4e619e-296d-48bc-a3c0-a685ba792735" />

---

The indices shown above (`[0]`, `[1]`) will be assigned to seats.

1. Select the previously added **PossessableSeatComponent**.
2. Open the **IK Settings** section.
3. Set the index that corresponds to this seat.

* `-1` means disabled.
* In this example, **Make Array [0]** is used for this seat.

<img width="800" height="190" alt="image" src="https://github.com/user-attachments/assets/b8d85a5f-e83d-4105-8af9-dc0e2de7e1c7" />

---

Now, expand the array element using **Split Struct Pin**.

Set the hands you want to attach to **true**.

* You can enable only one hand
* Or enable both hands if needed

<img width="800" height="320" alt="image" src="https://github.com/user-attachments/assets/30b6b061-1a14-4d9f-98e9-e75d89578c3a" />

---

### Example Setup

Below is an example setup used for a vehicle.

In this setup, additional boolean values are used for modular behaviors such as:

* Pressing the horn while inside the vehicle
* Holding different parts of the vehicle
* Custom seat-based interactions

You can extend or modify this logic freely based on your project needs.

<img width="800" height="577" alt="image" src="https://github.com/user-attachments/assets/45ef84ff-d6d9-4ffc-bb6d-4893c135aa8b" />

---

> **Note:**
> All of these setups are included in the sample project.
> You can download the sample project to copy the Blueprints directly, or review it to understand how everything works.

---