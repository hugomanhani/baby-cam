# Baby Cam

Use one phone as a baby cam and watch from another. The whole app is `index.html`.

1. Open the page on the phone near the baby and tap **Use this phone as the camera**.
2. On another phone, open the same page and enter the passcode, or open the shared link.

Keep the page open on both phones, and keep them plugged in if you can.

In a dark room, stand the camera phone with its screen facing the baby and tap **Night light**. The
screen glows red, and you can switch it from the watching phone. Phone cameras can't see in total
darkness.

**White noise** plays on the camera phone, with a volume and timer, and can be switched on and off from
the watching phone. Keep it quiet and the phone well away from the baby.

Video and audio are encrypted and go directly between the phones where possible, or through a
relay that can't view them. The phones find each other through the public PeerJS server, which
sees their network addresses but not the passcode, video or audio. Change `RELAY` in `index.html`
to use your own. The page must be served over `https://`.

This is not a safety device. Don't use it as your only way of checking on a baby.
