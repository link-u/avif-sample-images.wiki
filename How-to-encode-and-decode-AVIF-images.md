# Bulding dependencies

## Build `cavif`

You need to build [cavif](https://github.com/link-u/cavif). See the build instruction in README.md.

In this document, it is assumed that cavif binary was built to `../cavif/build/cavif`.

## Build `davif`

You need to build [davif](https://github.com/link-u/davif). See the build instruction in README.md.

In this document, it is assumed that cavif binary was built to `../davif/build/davif`.

## Build `libavif`'s `avifdec`

It is also recommended to build [libavif](https://github.com/AOMediaCodec/libavif)'s avifdec.

```bash
git clone git@github.com:AOMediaCodec/libavif.git
cd libavif

echo 'create build dir'
mkdir build

echo 'build zlib and libpng'
(cd ext && ./dav1d.cmd)

echo 'build dav1d'
(cd ext && ./zlibpng.cmd)

echo 'build avifdec'
cd build
cmake .. -G 'Ninja' \
  -DAVIF_CODEC_DAV1D=ON \
  -DAVIF_LOCAL_DAV1D=ON \
  -DAVIF_LOCAL_ZLIBPNG=ON \
  -DAVIF_BUILD_APPS=ON
ninja
```

In this document, it is assumed that cavif binary was built to `../libavif/build/avifdec`.

# Encoding &amp; Decoding

## Encode all images

```bash
$ make all \
  'CAVIF=../cavif/build/cavif'
```

## Decode all images by `davif`

```bash
$ make decode \
  'DAVIF=../davif/build/davif'
```

This images are used to regression tests.

## Decode all images by `avifdec`

It is also recommended to decode created AVIF images using `avifdec` from [libavif](https://github.com/AOMediaCodec/libavif/). It also checks about compatibility to standards, thus it is very useful, but remind that avifdec does not crop/mirror/rotate images, so it can't be used to run regression tests.

```bash
$ make make decode-images-avifdec \
  'AVIFDEC=../libavif/build/avifdec'
```
