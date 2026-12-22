---
title: Times Now
difficulty: Hard
date: 2026-12-22
---

# Times Now

Hello Hackers! This is going to be a quick one as my exams are going on right now, and I don't really have much time on my hands :')

Today we will be looking at a challenge from BlitzCTF 2025. The challenge archive can be found [here](https://github.com/1nv1sibl3/BlitzCTF-2025-Challenge-Archive/). All the challenges are GOATed so you should definitely check them out. 

We will be looking at `Times Now` from rev. It was a 500 point challenge and had only 2 solves so this should be fun. 
  

> NOTE: This is NOT a detailed reversal of the binary and I really recommend you do it youself first, the author, [5h1kh4r](https://blog.5h1kh4r.dev/) has done a great job with this binary. Mine is just an unintended solution, which felt like the easiest way to retrieve the flag. 

## Introduction

From our initial analysis, we can see that the binary has traces of OCaml. You should read more about that. Essentially, we trace the OCaml symbols to reach the actual logic of the binary which lives in `camlTimes_now.entry`. This is how we traced it:

```mermaid
flowchart TD
    A[caml_main] --> B[caml_startup_common] --> C[caml_start_program] --> D[caml_program] --> E[camlTimes_now.entry]
```
## The Exploitation

When going through the decompile and inner functions, I noticed `caml_unix_time_unboxed(1)` and also, the README gave a timestamp. Also I saw this function:

```c
/* DISPLAY WARNING: Type casts are NOT being printed */

void camlTimes_now.fun_632(void)

{
  ulong in_RAX;
  undefined8 uVar1;
  long unaff_RBX;
  long unaff_R14;
  undefined1 local_148 [312];
  undefined8 uStack_10;
  
  if (local_148 < *(unaff_R14 + 0x28)) {
    uStack_10 = 0x1646d7;
    in_RAX = caml_call_realloc_stack();
  }
  uStack_10 = 0x1646b4;
  uVar1 = camlStdlib__Char.chr_272
                    (((in_RAX ^ 0x4ab) >> 1) + (((in_RAX ^ 0x4ab) >> 8) >> 0x38) &
                     0xffffffffffffff00);
  uStack_10 = 0x1646cb;
  caml_c_call(*(unaff_RBX + 0x10),uVar1);
  return;
}
```
Note the usage of `0x10` here. This will come in handy later.

Now this is a part where I tried my luck. Instead of reversing the whole encryption algorithm, I just had a feeling that it *might* be symmetric. 
I spun up `gdb` to do this dynamically as we needed to modify the timestamp for it to work properly. 

What is need to achieve is, break where the timestamp is set, modify the register that contains it, and then continue execution. I just renamed my encrypted flag file to flag.txt so the binary automatically picks it up. 

![Failed attempt](fail.png)

If you are wondering how I found the registers, it from from this block of disassembly, which mentions `xmm0` register. The I just used `p xmm0` to figure out the exact location. 

```asm
        00164711 48 89 e3        MOV        RBX,RSP
        00164714 49 8b 66 40     MOV        RSP,qword ptr [R14 + 0x40]
        00164718 e8 b3 d0        CALL       caml_unix_time_unboxed                           undefined caml_unix_time_unboxed()
                 04 00
        0016471d 48 89 dc        MOV        RSP,RBX
        00164720 f2 48 0f        CVTTSD2SI  RAX,XMM0
                 2c c0
        00164725 48 d1 e0        SHL        RAX,0x1
        00164728 48 ff c0        INC        RAX
```
```c
b aml_unix_time_unboxed
finish
p xmm0
// you see this 
$2 = {
  v8_bfloat16 = {0, -2.602e-18, -5.079e+06, 27.25, 0, 0, 0, 0},
  v8_half = {0, -0.012207, -13.211, 2.9258, 0, 0, 0, 0},
  v4_float = {-2.60208521e-18, 27.3489285, 0, 0},
  v2_double = {1797942921, 0},
  v16_int8 = {0, 0, 64, -94, -101, -54, -38, 65, 0, 0, 0, 0, 0, 0, 0, 0},
  v8_int16 = {0, -24000, -13669, 16858, 0, 0, 0, 0},
  v4_int32 = {-1572864000, 1104857755, 0, 0},
  v2_int64 = {4745327927179083776, 0},
  uint128 = 4745327927179083776
}

//we see the timestamp

p $xmm0.v2_double[0]

// Just set it to the one in the readme. 

set $xmm0.v2_double[0]=1751634980
c

```

But as you can see, we failed to retrieve the flag. But then we remember the key detail. The mention of `0x10`. There is a very good chance that those might be metadata/headers. Let's try to strip those and do the same again. 

```bash
tail -c +17 flag.txt.enc > flag.txt
```

![Success](success.png)

And as you can see, it worked :))

```text
9<!/.3942
80==(Blitz{C4m3L_T1m3S_h3h3}
```

## Conclusion

![Solved](solved.png)

I later talked to 5h1kh4r about this and he said this was an unintended solve which nobody thought of during the CTF. Solving it the intended way would be much harder and time consuming. 

This might not be the cleanest method to do this, but this is definitely the fastest. This writeup is more about intuition in reversing than actually reading the complete code and tracing the binary. 

I highly recommend you check out other challenges from the [archive](https://github.com/1nv1sibl3/BlitzCTF-2025-Challenge-Archive/) as I found them very fun. Coming from the pre-AI era, they are also a lot more approachable than many of the current crackmes that are filled with anti-AI junk. 

That was it for today's writeup, I hope you had fun and learnt something new. I will see you soon with another fun article, until then,

Happy Hacking! :))