# TBFC Breach Investigation Walkthrough

## Objective
Find five clues on the correct devices, add each to the case file, then disconnect the three compromised IoT devices.

**Controls:** WASD or arrows to walk, move the mouse to look, **E** to lock or unlock the mouse, right-click or **P** to focus the phone.

## Tutorial
1. Walk to the hot cocoa station.
2. Click the machine screen and make your hot cocoa.

   ![Tutorial checklist](images/tutorial.png)

3. Take the mug to your table.
4. Free your mouse (**E**).
5. Open your phone (**P** or right-click).

## Task 1: Repair 4K footage (Workstation)
1. On the phone, open the email **Task 1: Repair 4k footage**.

   ![Task 1 email](images/task1-email.png)

2. Click **Send to device** and select **Workstation**.

   ![Sent to Workstation](images/task1-send.png)

3. Go to the Workstation and click **Open** on the **File received** window.

   ![4k_video.avi received](images/task1-received.png)

4. Click **Process** in the Video Processor and leave the default sliders.
5. Wait for **Repair complete**.
6. Read the top-left timestamp in the restored footage.
7. Click **Add to case file**.

**Clue 1:** 2026-12-01 05:43:27

## Task 2: Search the network log (Server)
1. On the phone, open **Task 2: Search the network log** and click **Copy search command**.
2. Walk to the **Server**. The command box holds:

   ```bash
   grep "05:43" /var/log/network.log
   ```

   ![Server terminal](images/task2-server-log.png)

   Do not use the Desktop terminal. It is the wrong machine.

   ![Wrong device: Desktop](images/task2-wrong-device.png)

3. On the Server, click **Paste and Run**.
4. Read the **Hacker IP** line, then click **Add to case file**.

   ![Hacker IP](images/task2-hacker-ip.png)

**Clue 2:** 197.45.82.16

## Task 3: Recover browser profile (Laptop)
1. On the phone, open **Task 3: Recover browser profile**.
2. Go to your desk, click the laptop and choose **Pick up**.

   ![Laptop on the desk](images/task3-desk.png)

3. Walk to the Meeting Room and interact with the damaged computer.
4. On the laptop, open **Recovery / SSD Recovery**.
5. Click **Recover** on the 512 GB SSD.
6. Open `evidence_alias.txt` and click **Add to case file**.

   ![Hacker alias](images/task3-alias.png)

**Clue 3:** GBies

## Task 4: Restore evidence image (Desktop)
1. On the phone, open **Task 4: Restore evidence image**.
2. Click **Send to device** and select **Desktop**.

   ![Task 4 device list](images/task4-email.png)

3. Go to the Desktop and run the **Image Rebuilder**.
4. Wait for **Repair complete**, read the pinned location on the map and click **Add to case file**.

   ![Rebuilt map](images/task4-map.png)

**Clue 4:** Wareville

## Task 5: Scan QR code (Phone camera)
1. On the phone, open **Task 5: Scan QR code**. The sender `d1g1tal.assistant@tbfc.com` is spoofed: it has 1s in place of each letter i.
2. Click **Open camera**.

   ![Task 5 email](images/task5-email.png)

3. With the camera open, go to your desk.

   ![Camera open](images/task5-camera.png)

4. Scan the QR sticker on the case file.
5. Open the stored information, find the hacker's machine serial number and add it to the case file.

**Clue 5:** Serial number: ______

## Containment
The Task 5 email came from the hacker, who can still reach devices on the network.

1. Read the Digital Assistant's warning.

   ![Warning](images/containment-warning.png)

2. Find the three smart devices. The counter starts at **0/3**.

   ![0 of 3 disconnected](images/containment-0of3.png)

3. Click each one to disconnect it:
   - Smart thermostat (wall panel)
   - Snowman smart speaker
   - Network printer
4. Leave the embedded devices alone: hot cocoa machine and wall clock.
5. Confirm the counter shows **3/3**.

   ![3 of 3 disconnected](images/containment-3of3.png)

## Case file summary
| # | Clue | Value |
| --- | --- | --- |
| 1 | Breach timestamp | 2026-12-01 05:43:27 |
| 2 | Hacker IP | 197.45.82.16 |
| 3 | Hacker alias | GBies |
| 4 | Location | Wareville |
| 5 | Hacker machine serial | ______ |

## Completion
1. Click **Case file** and check that it shows 5/5 clues.
2. Click **Exit lab**.
