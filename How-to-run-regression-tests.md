# Encode and decode AVIF images

Please encode AVIF images using `cavif` and decode them again using `davif`.

See [How to encode and decode avif images using cavif](How-to-encode-and-decode-AVIF-images).

# Install imagemagick v7 or later

See [ImageMagick – Download](https://imagemagick.org/script/download.php). They provide a portable executable file. Just run `chmod a+x magick` and copy to any directory in `${PATH}` to execute.

## Linuxbrew or Homebrew

You can also use [brew](https://brew.sh/) to install imagemagick:

```bash
brew install imagemagick
```

# Run regression tests

```bash
make compare -j
```

If it success, it's okay. If not, there are some regression. Please fix it.
