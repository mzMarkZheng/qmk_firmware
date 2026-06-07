# 53 Sofle

Personal 5x3 Sofle keymap with three primary thumb actions per side.

Target keyboard:

```sh
sofle/rev1
```

Compile:

```sh
qmk compile -kb sofle/rev1 -km 53_sofle
```

Flash:

```sh
qmk flash -kb sofle/rev1 -km 53_sofle -bl dfu
```

The Sofle reset is detected reliably with the explicit `-bl dfu` bootloader flag.

http://www.keyboard-layout-editor.com/#/gists/7628e4ff002dd8b938a3c1fc7d5c1357

TODO:

- add some common navigation macros (i.e alt tab or windows move or tab controls)
- update the comments diagrams when closer to confirmation
