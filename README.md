# Customizable Elytra (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Customizable Elytra in the game](./docs/cover.webp)

![combine](./docs/combine.webp)

![dyeing](./docs/dyeing.webp)
<!-- /pictures -->

Dye, pattern and trim each elytra wing on its own. For Minecraft `26.4.1` with
[Marrow](https://marrowmc.com), written in Blood.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [Hidoni/CustomizableElytra](https://github.com/Hidoni/CustomizableElytra) by Hidoni (MIT, commit
> `02e5114e673ba86a881c1059d955011cde411533`). It is not made by, endorsed by, or affiliated with
> the upstream author or Mojang Studios. It was written new in Blood after the behaviour of the
> upstream mod.

## Use

- An elytra alone in the crafting grid splits into two wings. Two wings make an elytra again.
- Craft an elytra or a wing with dyes, a banner, a glow ink sac (the wing glows) or paper (your
  cape no longer shows on it).
- Trim an elytra or a wing at the smithing table.
- Use it on a water cauldron to wash it.

[`PARITY.md`](./PARITY.md) lists the features and the differences.

## Install

In the Marrow launcher, or `marrow add customizableelytra`.

## Status

Tested with the Marrow test host and a short fuzz run. Its in-game test, [`tests/e2e/customizableelytra.json`](./tests/e2e/customizableelytra.json), passes in the real Minecraft 26.4.1.

```
marrow test .
```

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream language files and images: MIT ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM),
  [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
