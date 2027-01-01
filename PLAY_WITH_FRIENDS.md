# Playing with friends

Demarcation is an early test version, and up to four people can play in one world. There is no Steam yet. One player opens their world and sends the others a line, the **invite**.

## Start the game

1. Unpack the whole zip into a normal folder. Do not run it from inside the zip.
2. Open `Demarcation.exe`. `Demarcation.pck` has to stay beside it.
3. Windows will probably say it protected your PC, because we have not paid for a certificate. Choose **More info**, then **Run anyway**. Only do that with a copy that came straight from a friend you trust.

You need Windows 10 or 11 and a graphics card that supports Vulkan. **Everybody needs the same version.** If two differ, the game says who has the older one.

## Get a newer version

Press **Check for updates** in the main menu. If there is one, the game says how big it is. Press again to fetch it, and the game starts again by itself. Your world and your character stay as they are. The game only accepts builds signed by us, and it asks the internet only when you press the button.

The game has to sit in a folder where you may change files, such as your desktop or Documents, not in Program Files.

## Pick how to connect

| Where is your friend? | Use | Effort |
| --- | --- | --- |
| In the same house, on the same network | **A.** Nothing extra | None |
| In another house | **B.** A private network app. The best one to try first | 10 minutes, once |
| In another house, and you want no extra app | **C.** Your router | Easy, if your router and internet provider allow it |

### A. The same house

1. The host chooses **Co-op, Host**, opens the world they want and presses **Open to friends**. Then **Friends with the invite, Open my world**.
2. If Windows asks about the network, allow **private networks**.
3. The host presses Escape, chooses **Invite** and copies the line marked *somebody in the same house*.
4. The friend chooses **Co-op, Join**, pastes it and presses **Join**.

### B. A private network app

It makes PCs in different houses act as if they were in one house. Nobody has to touch a router. We describe [Tailscale](https://tailscale.com). [ZeroTier](https://www.zerotier.com) does the same job.

1. Both of you install Tailscale from its own website and make an account. Its free plan is for personal use and covers up to six people.
2. The host invites the friend to their network, or shares only the one PC with them. Tailscale explains both under [sharing with friends](https://tailscale.com/blog/tailscale-sharing-friends-family). Sharing the one PC gives away less.
3. Both switch Tailscale on.
4. The host opens the world as in A, and copies the invite marked *in the same private network app*. It starts with `100.`
5. The friend pastes it under **Join**.

### C. Your router

1. The host chooses **Co-op, Host**, a world, and **Open to friends**. Then they pick **Friends with the invite** and turn on **Ask my router to let them in**. Then **Open my world**.
2. Wait a few seconds. Press Escape and choose **Invite**. If the router agreed, there is a line marked *over the internet*. Send that one.
3. If it refused, you can open the port by hand. In the router's own settings, forward **UDP port 24680** to this PC, whose address is the *same house* line. Then send your friend your public address with the word at the end, for example `203.0.113.7/PLUM-7K2MX`.
4. If the game says your provider **shares one address** between customers, C cannot work for you. Use B.

The game closes the port again when you leave. If you opened it by hand, close it by hand.

## Good to know

- **The world lives on the host's PC.** When the host leaves, it is saved and closes for everyone. Only the host can save it by hand or go back to an older save, and then it goes back for everybody. The same friends get their own characters back next time.
- **The host needs the better connection,** though not by much: about 15 KB a second for each friend.
- **The menu does not pause a shared world.**
- **Skipping a ride moves the clock for everybody.** If somebody isn't on board they're asked first, and see what time it will be. **O** says it's fine, **K** says not now, and no answer means no.
- **You can pull a friend out of a car.** If they've gone down at the wheel, get them up from the seat beside them, or open the door and drag them out.
- **You can hurt each other.** Careful where you point it.
- **Keep the invite between friends.** The word at the end changes each time the world is opened. What you send is encrypted. The game cannot prove who the host is, so join only an invite that came from a friend.
- **Your saves** are in `%APPDATA%\Godot\app_userdata\SHOOTA`. SHOOTA is the project's inside name. Do not send that folder to anybody, because it also holds the key that says who you are.

## When it does not work

| What you see | Try this |
| --- | --- |
| *Could not reach that world* | Is the world still open? Did you copy the newest invite? On the host's PC, open **Windows Security, Firewall, Allow an app** and tick **Demarcation**. The Windows network should be set to **private**. |
| It still will not connect with B | Is the app switched on at both ends, and does each of you see the other's PC in it? |
| It still will not connect with C | Use B. Many providers and routers block it, and nothing in the game can change that. |
| *The word at the end is not right* | The host has opened the world again since. Ask for the new line. |
| *Newer version* or *older version* | One of you needs **Check for updates**. |
| *Another world is already open* | The game is open twice, or something else uses the port. Close the other window. |
| A black window, or none | Update the graphics driver. |

## Try it alone first

Open the game twice on one PC. In the first, choose **Host**, a world, **Open to friends**, then **This PC only**. In the second, choose **Join** and leave the invite empty.

## What would help us most

How long it took to get in, which way you used, anything that jumped or lagged, and whether shots landed where you aimed. A short video is worth more than a long description.
