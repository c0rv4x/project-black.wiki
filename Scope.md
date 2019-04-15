# Add scope

You can add scope manually, collect it using amass or resolve hosts to get their ip addresses.

## Manual scope add

Let's say we are assessing hackerone.com and all it's subdomains. Write `hackerone.com` into the `add scope` field and press `Add to scope`

![Scope add](https://i.imgur.com/uZrsBi2.png)

Entrypoint has been added.

You can also add multiple hosts, ips and even network, using newline delimiter

![Multiple targets added](https://i.imgur.com/VaTQaDY.png)

## Amass adding scope

Amass can add scope for you, after the task finished successfully. If you specify `-ip` flag, it will also collect ip addresses.

## Resolve

When hosts have been added, you can try resolve them. Click the button on the `Overview` tab to perform this action. 

![Resolve button](https://i.imgur.com/YGKwb0R.png)

# Lock scope

The program allows you to lock scope. If you want no longer be able to add ips or hosts (for example, when targets are fixed, but you still want to run resolve), you can press the lock buttons on the `Overview` tab.

![Lock buttons](https://i.imgur.com/TvYv6Rj.png)

![Scopes locked](https://i.imgur.com/3pP5BHb.png)