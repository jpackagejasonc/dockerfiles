# ooold

I think I had an idea when I started this but I have long since forgotten what that was. what I see before me now is [chimera linux](https://chimera-linux.org) as a build base for creating a `scratch` container with only [dash](http://gondor.apana.org.au/~herbert/dash), the one true [awk](https://github.com/onetrueawk/awk), and the [heirloom-ng](https://heirloom-ng.pindorama.net.br) toolchest binaries in the final layer. no doubt this will be tremendously useful to a great many people, myself included.

## Build

to build this container:

```
# docker buildx build --progress=plain -t ooold .
```

## Usage

to run this container:

```
# docker run -it ooold:latest
```

## Notes

there is no `bash` in the final layer so `apropos`, `catman`, `man`, etc. do not work. if needed use `deroff` as a poor imitation:

```
% deroff /usr/share/man/5man/man1/man.1
```
