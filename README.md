# TBFC Breach Investigation Walkthrough

## Objective
Process five pieces of digital evidence on the correct devices, record every clue in the case file, and contain the breach by disconnecting the compromised IoT devices.

## Tutorial
1. Walk to the hot cocoa machine on the left counter.
2. Click the machine screen and make hot cocoa.
3. Take the mug back to your desk.
4. Free the mouse cursor (**Esc** or **E**).
5. Open your phone (**P** or right-click).

![Tutorial](images/tutorial.png)

## Task 1: Repair 4K footage
**Device: Workstation.** Large 4K video needs the most CPU and GPU power.

1. Open phone → Inbox → **Task 1: Repair 4k footage**.
2. Click **Send to device** and select **Workstation**.
3. Exit the phone, walk to the Workstation and open `4k_video.avi`.
4. Click **Process** in the Video Processor and leave the default sliders.
5. Wait for **Repair complete**.
6. Read the top-left timestamp in the restored CCTV footage.
7. Click **Add to case file**.

![Task 1 email](images/task1-email.png)
![Send to Workstation](images/task1-send.png)
![File received](images/task1-received.png)

**Clue 1:** 2026-12-01 05:43:27

## Task 2: Search the network log
**Device: Server.** It manages the office network and stays online 24/7.

1. Open phone → Inbox → **Task 2: Search the network log**.
2. Click **Copy search command**.
3. Walk to the Server and run the command:

```bash
grep "05:43" /var/log/network.log
```

Run it on the Server, not the Desktop. A Desktop terminal is not the machine that keeps this log.

![Wrong device: Desktop terminal](images/task2-wrong-device.png)
![Server log status](images/task2-server-log.png)

4. Find the external IP among the internal 192.168.x.x and 10.x.x.x addresses.
5. Click **Add to case file**.

![Hacker IP](images/task2-hacker-ip.png)

**Clue 2:** 197.45.82.16

## Task 3: Recover browser profile
**Device: Laptop.** It is portable and runs on battery, and the damaged computer cannot be moved.

1. Open phone → Inbox → **Task 3: Recover browser profile**.
2. Go to your desk, click the laptop and choose **Pick up**.
3. Walk to the Meeting Room and interact with the damaged computer.
4. On the laptop, open **Recovery / SSD Recovery**.
5. Click **Recover** on the detected 512 GB SSD.
6. Open the recovered file `evidence_alias.txt`.
7. Click **Add to case file**.

![Desk with laptop](images/task3-desk.png)
![Hacker alias](images/task3-alias.png)

**Clue 3:** GBies

## Task 4: Restore evidence image
**Device: Desktop.** It handles heavy image processing without overheating.

1. Open phone → Inbox → **Task 4: Restore evidence image**.
2. Click **Send to device** and select **Desktop**.
3. Go to the Desktop and run the image restore tool.
4. Find the location in the rebuilt image.
5. Click **Add to case file**.

![Task 4 email](images/task4-email.png)
![Rebuilt map](images/task4-map.png)

**Clue 4:** Wareville

## Task 5: Scan QR code (phishing trap)
**Device: Phone camera.** A QR code needs a camera.

1. Open phone → Inbox → **Task 5: Scan QR code**.
2. Note the spoofed sender: `d1g1tal.assistant@tbfc.com` uses the digit 1 in place of each letter i.
3. Click **Open camera**.
4. Go to your desk and scan the QR sticker on the case file.
5. Record the hacker's machine serial number shown.
6. Click **Add to case file**.

![Task 5 email](images/task5-email.png)
![Phone camera](images/task5-camera.png)

**Clue 5:** Serial number: ______ (fill in after your scan)

## Containment
The QR code was a quishing (QR phishing) attack that gave the hacker network access. Click each of these three devices to disconnect it:

![Warning call](images/containment-warning.png)

- Smart thermostat (wall-mounted climate panel)
- Snowman smart speaker (on the desk)
- Network printer (large white printer)

![0/3 disconnected](images/containment-0of3.png)

Do **not** disconnect the embedded devices: the hot cocoa machine and the digital wall clock. The top counter should show **3/3 devices disconnected**.

![3/3 disconnected](images/containment-3of3.png)

## Case file summary
| # | Clue | Value |
| --- | --- | --- |
| 1 | Breach timestamp | 2026-12-01 05:43:27 |
| 2 | Hacker IP | 197.45.82.16 |
| 3 | Hacker alias | GBies |
| 4 | Location | Wareville |
| 5 | Hacker machine serial | From your QR scan |

## Completion
1. Click **Case file** (top-left) and check that it shows 5/5 clues.
2. Click **Exit lab** (top-right) to finish.
#author :**Dawit Nigus**
