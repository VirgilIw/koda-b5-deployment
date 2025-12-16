# Minitask-7

```bash
- create user:
  sudo adduser koda
  sudo adduser dako

- sudo groupadd devTeam
- sudo usermod -aG devTeam dako
- sudo usermod -aG devTeam koda

- sudo mkdir -p /srv/projectX
- sudo chown koda:devTeam /srv/projectX
- sudo chmod 750 /srv/projectX

4. su - koda
   cd /srv/projectX
   mkdir src data
   touch src/app.sh data/input.txt

5. chmod ug+x app.sh

6. su dako
   dako@tufA15:/srv/projectX/data$ cat input.txt
   cat: input.txt: Permission denied

7. su virgil-i-amb
   sudo chmod -R g+rwX /srv/projectX/src

8. sudo chown -R koda:devTeam /srv/projectX

9. sudo chmod +t /srv/projectX

10. chmod 644 README.md
    - sudah readable
    - sudah ga executable oleh siapapun

11. su virgil-i-amb
    sudo chown -R dako:devTeam /srv/projectX
```