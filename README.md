# Position Watch

A camera app for your MacBook. It watches someone in bed and alerts you when they move away from a position you saved, for example lying flat on the back after heart surgery. It lights up the screen, plays a soft low chime, and keeps a log of every change with times, durations and a picture, in case you sleep through an alarm.

Everything runs in Google Chrome on your Mac. Nothing is installed, recorded or uploaded, and it works without internet.

## Start (about 2 minutes)

1. Download **`position-watch.html`** to the Mac, for example to the Desktop.
2. Open it in **Google Chrome**: right-click the file → *Open With* → *Google Chrome*.
   Safari blocks the camera for files opened from your Mac, so use Chrome. You can get it at google.com/chrome.
3. Click **Start camera**, then **Allow**.
   If the picture stays black, open System Settings → Privacy & Security → Camera, turn on Google Chrome, then quit and reopen Chrome.
4. **Drag a box** on the picture around his head, shoulders and upper body.
5. When he is lying straight on his back, press **STRAIGHT**. The camera then needs 3 seconds without movement.
6. Press **Test alarm** and set the volume in *Settings*. Check that the Mac isn't muted and that no AirPods or headphones are connected, or the sound will go to them.
7. Press **Start night mode** and go to sleep.

## Keep the Mac awake (important)

- Keep the **charger plugged in** and the **lid open**.
- Keep the Chrome window **in front**. Don't minimise it or switch to another full-screen app.
- Chrome keeps the screen on by itself. The top right should say *"✓ Screen will stay on"*.
- **Backup:** open the *Terminal* app and type the line below, then press Enter. Leave that window open. In the morning, press Ctrl+C to stop it.

  ```
  caffeinate -dims
  ```

## When the alarm goes off

- The screen lights up and a soft, low chime plays every few seconds. If you don't react, it gets louder over about a minute.
- Press **Space** or **"Silence, I'm on it"** to stop the sound. The screen shows how long he has been out of position. It clears by itself once he is back in the saved position.
- If he is **still** not straight 2 minutes after you silenced it, the alarm goes off again.
- **"He's fine like this: save as straight"** is for when he is lying straight but a bit differently, for example after a nurse moved him up the bed.
- When nurses come in, press **Pause 10 min**. If they moved him, press **STRAIGHT** again.

The alarm also goes off if the camera stops, freezes or goes black, or if the window gets hidden. In those cases the app can no longer see him.

## The night log

- Every change is listed with its start time, end time, duration, a picture from when the alarm went off, and whether you silenced it.
- **"not silenced"** means nobody pressed Silence. Either you slept through it, or he went back to straight on his own. The night screen shows how many of these there were.
- **Save as file** downloads the log as a spreadsheet (CSV) that you can show to the nurses.
- The log is kept if you close or reload the page. After a reload, a button lets you reuse the saved straight position, as long as the camera hasn't moved.

## Fine-tuning

Watch the **"Difference from straight"** bar for a minute while he lies normally. It should stay well below the white marker.

- **Too many false alarms** (blanket moves, arm moves): raise *Sensitivity* (for example to 15–20%), set *Alarm after* to 20 seconds, or draw the box tighter around his shoulders and upper body.
- **Worried it might miss something:** lower *Sensitivity*, for example to 6–8%.

## How it works, and its limits

It does not recognise arms or legs. When you press STRAIGHT, it remembers what the box looked like. After that it compares one small picture per second against it and measures how much of the box now looks different. It corrects for the camera's automatic brightness changes, which are ignored. This works in dim light and under a blanket, where body-pose AI usually fails. But:

- **Anything** that changes the picture inside the box for longer than the delay sets it off: a nurse standing in front of him, a blanket being moved, a table pushed into view. False alarms will happen. It is designed to err on the safe side.
- In **total darkness** it can't see. Leave a small light on, like a dim lamp or the bed's night light.
- It is a helper, **not a medical device**. It doesn't replace the nurses or the call button.

## Power use and the MacBook

- It looks at one 320-pixel-wide picture per second. In testing, that used about **0.5% of one processor core**, so the Mac stays cool and quiet. It doesn't record video or use the network.
- Night mode keeps the screen black and gently moves the dim text every minute, so no part of the screen shows the same thing all night. Keep the screen brightness at about half, so the alarm screen is clearly bright when it lights up.
- Leaving it plugged in overnight is fine. macOS manages the battery charging itself.
- Put the Mac on a hard surface (a table or cabinet), not on a blanket, so the air vents stay free.
