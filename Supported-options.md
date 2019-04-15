As noted on the README page, due to the difficulty to parse all possible outputs, i have limited the program to work with simplest, most common and the most useful options. Here is a list of working options per each worker.

## Amass

Amass **does not** support `-d` options. Please don't use it. To specify target for amass, use either `Hosts` field or checkbox `All_top_level_domains`. 

#### Hosts box

Divide with commas all the hosts you want to scan. For example

```
ya.ru,hackerone.com,mail.ru
```

#### All_top_level_domains checkbox

Putting a tick, means that program will go to the database, find all hosts, take top level hosts from them and scan those.

For example, if database has `hackerone.com`, `ya.ru` and `dev.ya.ru`, amass will be launched against `ya.ru` and `hackerone.com`.

Note that in case of `yahoo.co.uk` amass will start working against `co.uk`. This is a known bug, i will address it further on.