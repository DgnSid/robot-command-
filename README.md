# Robot control panel

A web page to drive a small robot from a browser. Four buttons (forward, back, left, right) send the chosen direction to a local control server with `GET /commande?direction=...`; the server relays it to the robot.

## Structure

```
index.html   control panel and the sendCommand() call
style.css    styles
```

## Run

1. Start the robot's control server on `http://localhost:3000`.
2. Open `index.html` in a browser on the same machine.

## Author

**Sid DEGUENON** — [GitHub](https://github.com/DgnSid) · [LinkedIn](https://linkedin.com/in/sid-deguenon368561313)
