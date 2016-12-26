**NOTE: This guide, just like [Telegram notifications][telegram] one, is for advanced users who are comfortable editing Python code (and can tell spaces from tabs apart ;)).**

**NOTE 2: Pushbullet doesn't offer encryption/authentication for messages published to channels, but given the level of sensitivity of this data, hiding it behind a hard to guess `tag` should be sufficient for most cases.**

<img src="http://i.imgur.com/JVULgNm.png" width="500">

## Step_0: Before you start

1. Download and install [Pushbullet][pushbullet],
1. Create account and/or login.

# Step_1: Create channel

1. Being logged-in, navigate [here][pb-channel],
1. Create a **hard to guess and long `tag`**,
1. Optionally, fill-in `name`, `description` and `image`,
1. Press `Create channel`.

> Example `tag` (**don't** use this one):
>
> `joinmarket-J332jEBgAsFUzicLYddP-ZtMz9vxbfiIAqAT0rM27`

# Step_2: Get your access token

1. Being logged in, navigate [here][pb-token],
1. Scroll down and press `Create access token`,
1. Copy the `token`.

# Step_3: Get the helper script

1. Navigate [here][pb-gh],
1. Download that file and save it in `joinmarket` repo root.

```
# tl;dr:
$ cd PATH/TO/JOINMARKET/ && wget https://raw.githubusercontent.com/meeDamian/pushmarket/master/pushbullet.py
```

# Step_4: Integrate

1. Open `./joinmarket/maker.py`
1. Paste the code below to be just below line: `log.info('earned = ' + str(self.real_cjfee - self.txfee))`

```python
        ### PUSHBULLET STUFF
        from pushbullet import notify_pushbullet
        notify_pushbullet(self.real_cjfee, self.txfee)
        ### PUSHBULLET END
```

So it looks something like (mind the indentation!):

![][integrated]

# Step_5: Configure

1. Open `./pushbullet.py`,
1. Set `CHANNEL` to your `tag` from [Step_1](#step_1-create-channel),
1. Set `TOKEN` to your `token` from [Step_2](#step_2-get-your-access-token),
1. Set `CURRENCY` to either `USD`, `EUR` or `GBP`,
1. Change `SATOSHI` to `False` if you prefer getting notifications with BTC as a unit.

# Step_6: Restart

Restart your yield generator script and you should be done.


[telegram]: https://github.com/JoinMarket-Org/joinmarket/wiki/Add-Telegram-Notifications-to-your-Yield-Generator
[pushbullet]: https://www.pushbullet.com/
[pb-channel]: https://www.pushbullet.com/my-channel
[pb-token]: https://www.pushbullet.com/#settings/account
[pb-gh]: https://github.com/meeDamian/pushmarket/blob/master/pushbullet.py
[integrated]: http://i.imgur.com/tEjU2UA.png

