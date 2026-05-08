Perfect. LAN testing is exactly the correct move right now.

So your students/faculty on same WiFi/network will access Moodle like this:

```plaintext id="8k1twd"
http://YOUR_LOCAL_IP:8080
```

Example:

```plaintext id="2l7srm"
http://192.168.1.5:8080
```

---

# STEP 1

Find Your Local IP

On your Linux machine run:

```bash id="e4w2jq"
ip a
```

Look for something like:

```plaintext id="u3k8vp"
inet 192.168.1.5/24
```

OR

```plaintext id="5n0cyr"
inet 192.168.0.105/24
```

That is your LAN IP.

---

# STEP 2

Open Moodle From Another Device

On:

* mobile
* laptop
* tablet

connected to SAME WiFi:

Open browser:

```plaintext id="d9r1lf"
http://192.168.1.5:8080
```

(replace with your actual IP)

---

# STEP 3

Allow Firewall (If Needed)

If it doesn’t open:

Check Ubuntu firewall:

```bash id="5j7f3n"
sudo ufw status
```

If active:

```bash id="n6k1zx"
sudo ufw allow 8080
```

---

# STEP 4

Verify Docker Port

Run:

```bash id="9m0x3q"
docker ps
```

You should see:

```plaintext id="v2f6wy"
0.0.0.0:8080->80/tcp
```

That means LAN access is enabled.

---

# Typical LAN Setup

```text id="s7u4jr"
Your Linux PC
(Moodle Server)
192.168.1.5
      ↓
WiFi Router
      ↓
Students & Faculty
```

---

# What Students Will See

They open browser and get:

* Moodle login page
* courses
* quizzes
* assignments

exactly like internet-hosted Moodle.

---

# IMPORTANT FOR LAN TESTING

Your server PC must:

* remain ON
* remain connected to WiFi/LAN
* not sleep/suspend

Disable sleep temporarily:

```bash id="3h0d6y"
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Otherwise Linux decides:

> “time for nap”

and your LMS disappears mid-quiz. Peak desktop operating system behavior.

---

# Recommended LAN Testing

Test:

* 5-10 simultaneous users
* quiz submission
* mobile compatibility
* faculty uploads
* PDFs
* assignment submissions

before VPS deployment.

This is actually how many real production systems begin:
first one machine on LAN,
then suddenly:

> “why are 300 people depending on this?”
