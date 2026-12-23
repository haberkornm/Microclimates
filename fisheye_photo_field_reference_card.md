# 180° Fisheye Photo Field Reference Card

**Study:** Microclimate Exposure | **Lens:** `0.6x` Ultrawide | **Orientation:** Landscape

---

## 1. Pre-Shot Checklist (At Each Plot)

* **Compass Mode:** Set to **True North** (~`+9.5°` to `+10°` E declination in central AZ).
* **Camera Settings:** Select **`0.6x` ultrawide** and hold phone in **Landscape** (horizontal).
* **Exposure Lock (AE/AF Lock):** Point at a mid-tone patch of blue sky (away from the sun), tap and hold until **AE/AF Lock** engages, and slide brightness down **`-0.5` to `-1.0 EV`**.
* **Camera Position:** Hold lens at **bryophyte cushion height**. Pivot the phone **around the camera lens** (do not swing it in a wide arc around your body).

---

## 2. The 5-Shot Capture Sequence

| Shot | AppSheet Column | True North Aim (Yaw) | Upward Tilt (Pitch) | Framing & Phone Edge Alignment |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **`N_photo`** | **0° (North)** | **~28° up** | **Landscape** — horizon level across lower quarter; `0°` side roll. |
| **2** | **`E_photo`** | **90° (East)** | **~28° up** | **Landscape** — horizon level across lower quarter; `0°` side roll. |
| **3** | **`S_photo`** | **180° (South)** | **~28° up** | **Landscape** — horizon level across lower quarter; `0°` side roll. |
| **4** | **`W_photo`** | **270° (West)** | **~28° up** | **Landscape** — horizon level across lower quarter; `0°` side roll. |
| **5** | **`Sky_photo`** | **Zenith (Up)** | **90° (Flat)** | **Landscape** — hold flat above plot; **TOP LONG EDGE = TRUE NORTH (`0°`)**. |

---

## 3. Critical Quality Rules

* **Top Edge = North on `Sky_photo`:** Before pressing the shutter on Shot 5, verify that the **top long edge** of the landscape phone points toward **True North** (the same direction you faced for `N_photo`).
* **Collect Only at Full Leaf-Out:** Visit after rain, when vegetation is fully leafed out.
* **Sun in View, If the Site Allows:** A visible sun is used to check compass direction and tilt. If glare washes out a rock, roof or branch edge, take the shot as is, and outline the object in `blocked_areas` later.
* **Sun Hidden by Terrain (e.g. High Ground to the South):** This is expected at shaded sites, so do not wait for the sun. Take extra care with True North and a level phone, because the sun cannot correct them.
* **Turn Exactly 90° Between Shots:** Neighboring photos overlap by only about 10°, so turning further leaves a gap.
* **Keep Horizon Level (`0°` Roll):** Use your camera's built-in level line on Shots 1–4 so adjacent quadrants meet without diagonal sawtooth seams.
* **Best Lighting Window:** Clear blue sky with AE/AF Lock. Avoid overcast, partly cloudy, pre-dawn and post-sunset skies for now: sky detection has only been tested on real photos with clear blue sky.
