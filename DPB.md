dpb is used for bulk builds of ports.

To prepare to use dpb:

```shell
sudo pkg_delete -I -X bitrig-syscomp
cd /usr/ports
rm -rf packages/amd64/ logs/amd64/ pobj/*
make clean
```

If you are low on space you can clean up old distfiles with:
```shell
rm -rf /usr/ports/distfiles/*
```
