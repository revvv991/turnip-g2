# Third-party notices

The driver in each package of this repository's releases (`libvulkan_freedreno.so`) is built from
[Mesa](https://gitlab.freedesktop.org/mesa/mesa) with this project's patches. This file lists the
licenses of the code the drivers are built from. Unless a section says otherwise, it applies to all
three packages:

- **26.2:** `turnip-a735-26.2-v<N>.zip`
- **27:** `turnip-a735-27-v<N>.zip`
- **DroidDeck bundle:** `turnip-a735-27-v<N>-droiddeck.zip`, whose `android/` driver is the 27
  driver and whose `linux/` driver is the same Mesa built for Linux

The patches are under the MIT license, Copyright (c) 2026 revvv991 (see [LICENSE](LICENSE)),
except the rpg2-turnip patches below.

## rpg2-turnip patches: MIT (27 and the DroidDeck bundle, from v7)

Five patches of [rpg2-turnip](https://github.com/Drakfix/rpg2-turnip) (commit `e12cc799e87e`)
are applied unchanged to the 27 series:

```
MIT License

Copyright (c) 2026 Drakfix

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Mesa: MIT

Nearly all of the drivers' code is Mesa's and comes under the MIT license. That covers Turnip,
freedreno's common code and register descriptions, the ir3 compiler, NIR, SPIR-V to NIR, the Vulkan
runtime and window system code, and Mesa's utility code. The copyright holders include Intel
Corporation, Valve Corporation, Google, VMware, Red Hat, Collabora, Bas Nieuwenhuizen, Igalia,
Advanced Micro Devices, Rob Clark, Connor Abbott, Broadcom and many other Mesa contributors. Each
source file names its own.

The MIT license as it applies to each of these files, with that file's copyright line:

```
Permission is hereby granted, free of charge, to any person obtaining a
copy of this software and associated documentation files (the "Software"),
to deal in the Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice (including the next
paragraph) shall be included in all copies or substantial portions of the
Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.
```

## Khronos Group: Vulkan and SPIR-V headers

The Vulkan headers and registry (`include/vulkan`, `include/vk_video`, `vk.xml`), Copyright The
Khronos Group Inc., are under Apache-2.0 OR MIT and are used here under the MIT license above. The
SPIR-V headers and grammar, Copyright 2014-2024 The Khronos Group Inc., are under the MIT license.
The OpenGL ES platform headers that some shared code includes (macros only) are under Apache-2.0.

## xxHash: BSD-2-Clause

`src/util/xxhash.h`

```
xxHash - Extremely Fast Hash algorithm
Copyright (C) 2012-2023 Yann Collet

BSD 2-Clause License (https://www.opensource.org/licenses/bsd-license.php)

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
     notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
     copyright notice, this list of conditions and the following disclaimer
     in the documentation and/or other materials provided with the
     distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## Berkeley SoftFloat 3e: BSD-3-Clause

`src/util/softfloat.c` and the float emulation shaders built from `src/compiler/glsl/float32.glsl`
and `float64.glsl`, which are based on SoftFloat.

```
License for Berkeley SoftFloat Release 3e

John R. Hauser
2018 January 20

The following applies to the whole of SoftFloat Release 3e as well as to
each source file individually.

Copyright 2011, 2012, 2013, 2014, 2015, 2016, 2017, 2018 The Regents of the
University of California.  All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

 1. Redistributions of source code must retain the above copyright notice,
    this list of conditions, and the following disclaimer.

 2. Redistributions in binary form must reproduce the above copyright
    notice, this list of conditions, and the following disclaimer in the
    documentation and/or other materials provided with the distribution.

 3. Neither the name of the University nor the names of its contributors
    may be used to endorse or promote products derived from this software
    without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE REGENTS AND CONTRIBUTORS "AS IS", AND ANY
EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE, ARE
DISCLAIMED.  IN NO EVENT SHALL THE REGENTS OR CONTRIBUTORS BE LIABLE FOR ANY
DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF
THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## Fuchsia radix sort: BSD-2-Clause (26.2 only)

`src/vulkan/runtime/radix_sort`

```
Copyright 2019 The Fuchsia Authors.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## C11 threads emulation: BSL-1.0

`src/c11`

```
C11 <threads.h> emulation library

(C) Copyright yohhoy 2012.
Copyright 2022 Yonggang Luo
Distributed under the Boost Software License, Version 1.0.

Boost Software License - Version 1.0 - August 17th, 2003

Permission is hereby granted, free of charge, to any person or organization
obtaining a copy of the software and accompanying documentation covered by
this license (the "Software") to use, reproduce, display, distribute,
execute, and transmit the Software, and to prepare derivative works of the
Software, and to permit third-parties to whom the Software is furnished to
do so, all subject to the following:

The copyright notices in the Software and this entire statement, including
the above license grant, this restriction and the following disclaimer,
must be included in all copies of the Software, in whole or in part, and
all derivative works of the Software, unless such copies or derivative
works are solely in the form of machine-executable object code generated by
a source language processor.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE, TITLE AND NON-INFRINGEMENT. IN NO EVENT
SHALL THE COPYRIGHT HOLDERS OR ANYONE DISTRIBUTING THE SOFTWARE BE LIABLE
FOR ANY DAMAGES OR OTHER LIABILITY, WHETHER IN CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.
```

## BLAKE3: CC0-1.0

`src/util/blake3`, a copy of BLAKE3 1.8.2 by the BLAKE3 authors. BLAKE3 is dedicated to the public
domain under CC0 1.0, and alternatively licensed under Apache-2.0 or Apache-2.0 WITH
LLVM-exception. It is used here under CC0 1.0.

## libdivide reference code: public domain

`src/util/fast_idiv_by_const.c` is MIT (Copyright 2018 Advanced Micro Devices, Inc.) and
includes code from ridiculous_fish's libdivide reference implementation: "This is free and
unencumbered software. Any copyright is dedicated to the Public Domain."

## Linux kernel UAPI headers: GPL-2.0 WITH Linux-syscall-note

`src/freedreno/vulkan/msm_kgsl.h`, the KGSL kernel interface (Copyright (c) 2018-2021, The Linux
Foundation; Copyright (c) Qualcomm Technologies, Inc. and/or its subsidiaries). For the Linux
driver, also `include/drm-uapi/dma-buf.h`. These headers describe the kernel's interface for
programs that call it. The Linux-syscall-note keeps such programs outside the GPL:

```
NOTE! This copyright does *not* cover user programs that use kernel
services by normal system calls - this is merely considered normal use
of the kernel, and does *not* fall under the heading of "derived work".
```

`src/freedreno/vulkan/ion/ion.h` is generated from a kernel header and, as the file states, has
no copyrightable information.

## Generated parser and scanner

The ir3 assembler's parser is generated by GNU Bison 3.8.2. Its skeleton is GPL-3.0-or-later with
this exception, which lets the generated parser be distributed under any terms:

```
As a special exception, you may create a larger work that contains
part or all of the Bison parser skeleton and distribute that work
under terms of your choice, so long as that work isn't itself a
parser generator using the skeleton or a modified version thereof
as a parser skeleton.
```

Its scanner is generated by flex 2.6.4, whose license puts no conditions on generated scanners.

## Wayland protocols: MIT (DroidDeck bundle, Linux driver)

The Linux driver contains code that wayland-scanner generates from these Wayland protocols, under
the MIT license above:

- presentation-time: Copyright © 2013-2014 Collabora, Ltd.
- linux-dmabuf-v1: Copyright © 2014, 2015 Collabora, Ltd.
- linux-drm-syncobj-v1: Copyright 2016 The Chromium Authors, 2017 Intel Corporation, 2018
  Collabora, Ltd, 2021 Simon Ser.
- tearing-control-v1: Copyright © 2021 Xaver Hugl.
- fifo-v1, commit-timing-v1: Copyright © 2023 Valve Corporation.
- color-management-v1: Copyright 2019 Erwin Burema, 2019 Sebastian Wick, 2020 AMD, 2020-2024
  Collabora, Ltd., 2022-2025 Red Hat, Inc., 2024 Xaver Hugl.

## X11-style license (DroidDeck bundle, Linux driver)

`src/x11/x11_dri3.c` (Copyright © 2013 Keith Packard, Copyright © 2015 Boyan Ding) and
`src/loader/loader_dri_helper.c`:

```
Permission to use, copy, modify, distribute, and sell this software and its
documentation for any purpose is hereby granted without fee, provided that
the above copyright notice appear in all copies and that both that copyright
notice and this permission notice appear in supporting documentation, and
that the name of the copyright holders not be used in advertising or
publicity pertaining to distribution of the software without specific,
written prior permission.  The copyright holders make no representations
about the suitability of this software for any purpose.  It is provided "as
is" without express or implied warranty.

THE COPYRIGHT HOLDERS DISCLAIM ALL WARRANTIES WITH REGARD TO THIS SOFTWARE,
INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS, IN NO
EVENT SHALL THE COPYRIGHT HOLDERS BE LIABLE FOR ANY SPECIAL, INDIRECT OR
CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE,
DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER
TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE
OF THIS SOFTWARE.
```

## LLVM runtime libraries: Apache-2.0 WITH LLVM-exception (Android drivers)

The Android drivers are linked statically with the C++ standard library (libc++, libc++abi) and
with parts of compiler-rt and libunwind from the Android NDK r30, which are part of the LLVM
Project. They are under the Apache License 2.0 ([licenses/Apache-2.0.txt](licenses/Apache-2.0.txt))
with the LLVM exceptions:

```
---- LLVM Exceptions to the Apache 2.0 License ----

As an exception, if, as a result of your compiling your source code, portions
of this Software are embedded into an Object form of such source code, you
may redistribute such embedded portions in such Object form without complying
with the conditions of Sections 4(a), 4(b) and 4(d) of the License.

In addition, if you combine or link compiled forms of this Software with
software that is licensed under the GPLv2 ("Combined Software") and if a
court of competent jurisdiction determines that the patent provision (Section
3), the indemnity provision (Section 9) or other Section of the License
conflicts with the conditions of the GPLv2, you may retroactively and
prospectively choose to deem waived or otherwise exclude such Section(s) of
the License, but only in their entirety and only with respect to the Combined
Software.
```

The Android drivers are also compiled against Android headers: the NDK's Bionic headers (BSD and
Apache-2.0) and the Android Open Source Project headers that Mesa carries in
`include/android_stub` (Apache-2.0, Copyright The Android Open Source Project). These headers
contribute declarations, macros and small inline functions.

## System libraries (not included)

The drivers load these libraries from the system they run on. They are not part of the packages:

- **Android drivers:** libc, libm, libdl, liblog, libz, libsync, libnativewindow and libhardware
  of the device.
- **Linux driver:** glibc, libstdc++ and libgcc_s, libdrm, libxcb, libX11-xcb, libxshmfence,
  wayland-client, zlib and zstd of DroidDeck's runtime.

The Linux driver also contains GCC's startup code and runtime support routines, which come under
the GCC Runtime Library Exception.
