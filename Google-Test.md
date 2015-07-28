Building Google Test was pretty easy, although installing it was something of a pain.

To install it from my clone, try the following:

```bash
autoreconf -i -f
./configure --prefix=/usr/local
make
```
Now, 'make install' doesn't work. 