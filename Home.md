Welcome to the gtkplatform wiki!

Here's some notes on applications, and some screenshots. In many cases, there are comparison shots with other platform plugins, to demonstrate differences. Unless noted otherwise, these screenshots were taken on stock Fedora 26 on a 4k screen.

# ricochet

## Noted issues


* Warning dialog about opening links is strangely sized (see [the upstream bug](https://github.com/ricochet-im/ricochet/issues/559))

## gtkplatform

![gtkplatform ricochet](https://qtl.me/0EF9FCC1558AD828490C6B943936F7F6.png)

## xcb

![xcb ricochet](https://qtl.me/3BC1969DAA35D552E45E97E5F6111B1F.png)

## wayland

![wayland ricochet](https://qtl.me/87276DF720E4F95AAFABEC002CA834C5.png)

***

# Qt Creator

## Noted issues

* Some popups are positioned incorrectly and appear in the top left, due to not being parented properly.

## gtkplatform

![gtkplatform Qt Creator](https://camo.githubusercontent.com/142e0b6d4e59a5f695fec8bebf47408e28b06c73/68747470733a2f2f71746c2e6d652f45334430324242383744443133433430433244454630384532343430423733352e706e67)

## xcb

![xcb Qt Creator](https://camo.githubusercontent.com/e8b998860d4e410ea0285f5fa520cb0873ec19a9/68747470733a2f2f71746c2e6d652f32363833303730444342414636304646414443353130413641333232433746432e706e67)

## wayland

![wayland Qt Creator](https://camo.githubusercontent.com/60d5fa92c11c507dbc5d37b3fb33d5b43dcfced0/68747470733a2f2f71746c2e6d652f39463839463641313943363030413139444245383232413038373730423839452e706e67)

***

# quicknanobrowser

## Noted issues

* Requires patching of QtWebEngine
* Resizing flickers inside the window; I assume that there's some kind of threading going on inside Chromium.

## gtkplatform

![gtkplatform quicknanobrowser](https://camo.githubusercontent.com/97e1a49884e81199f100b0dbe062ee57552481ff/68747470733a2f2f71746c2e6d652f31363842463139314341444141383831374536314536373536334633383839432e706e67)

***
