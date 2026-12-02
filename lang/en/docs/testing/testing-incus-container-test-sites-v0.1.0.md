# testing-incus-container-test-sites-v0.1.0.md

## Test browser access now

On your workstation:

```
sudo nano /etc/hosts
```

Ensure the following entry exists:

```hosts
127.0.0.1 first.example.test second.example.test
```

Then open the two websites.

```bash
http://first.example.test:8080/
```

![image-20261201193125181](/home/initial/.config/Typora/typora-user-images/image-20261201193125181.png)

```bash
http://second.example.test:8080/
```

![image-20261201193242358](/home/initial/.config/Typora/typora-user-images/image-20261201193242358.png)

You can also inspect the automatically created proxy:

```
incus config device show caddy-molecule-debian13
```

Output example:

```bash
caddy-browser:
  bind: host
  connect: tcp:127.0.0.1:8080
  listen: tcp:127.0.0.1:8080
  nat: "false"
  type: proxy
```

And confirm that the workstation's listener is restricted to loopback:

Host workstation:

```
ss -ltnp 'sport = :8080'
```

Output:

```bash
State                     Recv-Q                    Send-Q                                       Local Address:Port                                       Peer Address:Port                   Process                    
LISTEN                    0                         4096                                             127.0.0.1:8080                                            0.0.0.0:*                                   
```



## **Final clean lifecycle test**

After visually inspecting both websites, I recommend running:

```
molecule destroy
incus list
molecule test
```

This time, omit `--destroy=never` so that we also validate automatic container and proxy removal.

## **Updated roadmap**

| Version    | Objective                                                    | Status                        |
| ---------- | ------------------------------------------------------------ | ----------------------------- |
| 0.1.0      | Functional service foundation                                | Validated                     |
| 0.1.1      | Repository and release-management updates                    | Existing                      |
| Unreleased | Improved tests, HTML websites, browser access, canonical formatting | Automated verification passed |
| 0.2.0      | Configurable systemd service hardening                       | Next major milestone          |
| 0.2.1      | Incus VM scenario and reboot validation                      | Proposed                      |
| 0.3.0      | Secure baseline and Foomuuri integration                     | Proposed                      |
| 0.4.0      | Additional distribution support                              | Proposed                      |
| 1.0.0      | Production-validated service foundation                      | Future                        |

Once browser access and the clean container lifecycle are confirmed, I would release these changes as **v0.1.2**, preserving your existing v0.1.1 release.

We can then concentrate on systemd service hardening, with a reliable functional regression test suite already in place.
