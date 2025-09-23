# Specifications

- distribution built around musl libc (not glibc) and BusyBox
- 5MB in size
- has a package repository
- latest stable 3.17 as of Sep 2025

# Good practices for building images on top of Alpine
- Utilities such as Vim and Sudo can be installed for debugging purposes
- `apk add --no-cache` avoids running `apk update` and remove `/var/cache/apk/*` : helps keeping containers small
- As each instruction adds a layer, adds instruction susceptible to change closer to the end

# Sources
https://stackoverflow.com/questions/49118579/alpine-dockerfile-advantages-of-no-cache-vs-rm-var-cache-apk