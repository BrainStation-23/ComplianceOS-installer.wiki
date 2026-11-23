# For Sentinel Ops administrators

You run Sentinel Ops day to day in its web console. The deployer has installed it;
this page is what you need from them, and the parts of the setup that happen in
the console.

## What the deployer hands over

- [ ] The address: `https://app.example.com`
- [ ] Your first administrator account
- [ ] Which sign-in features are on: Microsoft sign-in, CAPTCHA, admin-created
      accounts only, password rules
- [ ] Whether updates are automatic, and when the maintenance window is
- [ ] Who to contact for what: the deployer for the server, and the
      [other roles](Roles) for DNS, Cloudflare, Microsoft sign-in

You don't need server access.

## Windows MDM

Windows device management needs work from four roles; your part is in the
console. Do it **after** the deployer says the MDM proxy is green, and **before**
any PC enrolls.

1. **Settings → MDM.**
   - Create the **Windows device CA**.
   - **MDM hostname:** the one agreed, e.g. `mdm.example.com`.
   - **MDM port:** the one the deployer gives you, normally `9443`.
   - **Save.** The card shows the two addresses PCs will use.

   If the MDM port field is missing, ask the deployer to update the application.
2. **Enroll one test PC** (Windows Pro, Enterprise or Education; Home can't
   enroll): on its device page, **Windows MDM → Enroll in MDM**.
3. Within a few minutes its card should show a **last check-in**. Only then roll
   out to more PCs.

| If | Then |
|---|---|
| Windows says "Website certificate problem" | The proxy has no rule or certificate for the MDM hostname: the [reverse proxy admin](For-Reverse-Proxy-Admins#the-mdm-hostname) |
| The PC enrolls but never checks in | The MDM port in the console doesn't match the deployer's, or port 9443 isn't reachable: the deployer |
| You need to change the hostname or port | PCs enrolled before the change must enroll again |

More in [Windows MDM: when something is wrong](Windows-MDM#when-something-is-wrong).

## When to call the deployer

- The site is down or slow, or uploads fail
- You need data restored (say from when, and what)
- A release broke something (they can [roll back](Roll-Back))
- Sign-in is refused for everyone
