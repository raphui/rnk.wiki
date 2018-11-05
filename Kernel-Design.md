# Kernel Design

## Overview

![rnk_architecture](https://i.imgur.com/q0DFrQK.png)

## Userspace

rnk takes advantage of unprivileged and privileged mode of the Cortex-M4.

Interaction between the kernel and the user mode is performed using syscalls.

Also, when available, MPU is used to isolate user application.