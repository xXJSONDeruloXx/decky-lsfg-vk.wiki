```sh
~/lsfg %command%
```

If 2X Does not appear to be working in game mode:

```sh
mangohud ~/lsfg %command%
```

Same workaround, but hide the overlay stats:

```sh
MANGOHUD_CONFIG=alpha=0.01,background_alpha=0.01 mangohud ~/lsfg %command%
```

If experiencing a black screen, you can try disabling vkbasalt. Some plugins with overlays can cause conflicts with lsfg-vk layer:

```sh
DISABLE_VKBASALT=1 ~/lsfg %command%
```

