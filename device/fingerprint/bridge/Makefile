# SPDX-License-Identifier: MIT
# The runtime libraries come from a separately provisioned komodo HAL environment.
API ?= 35
CC_ANDROID = $(NDK)/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android$(API)-clang
LIBC = $(CHROOT)/apex/com.android.runtime/lib64/bionic/libc.so
BINDER = $(CHROOT)/system/lib64/libbinder_ndk.so

komodo-fp-bridge: komodo-fp-bridge.c
	$(CC_ANDROID) -O2 -Wall -Wextra -Werror -fPIE -pie -nostdlib -fno-stack-protector \
	  -Wl,--dynamic-linker=/system/bin/linker64 -Wl,-z,now -Wl,-z,relro \
	  -Wl,--hash-style=gnu -Wl,--no-undefined -Wl,--allow-shlib-undefined \
	  -o $@ $< $(BINDER) $(LIBC)
