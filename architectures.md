# Developing architecture files guidelines

- do not use `<iostream>` header in architectures uses in embedded device, since is makes the produced binary much larger and may cause the resulting program to not run on the device.