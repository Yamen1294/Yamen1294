<div align="center">

<pre>
 ▄████▄   ▒█████   ██▀███   ██▒   █▓ █    ██   ██████ 
▒██▀ ▀█  ▒██▒  ██▒▓██ ▒ ██▒▓██░   █▒ ██  ▓██▒▒██    ▒ 
▒▓█    ▄ ▒██░  ██▒▓██ ░▄█ ▒ ▓██  █▒░▓██  ▒██░░ ▓██▄   
▒▓▓▄ ▄██▒▒██   ██░▒██▀▀█▄    ▒██ █░░▓▓█  ░██░  ▒   ██▒
▒ ▓███▀ ░░ ████▓▒░░██▓ ▒██▒   ▒▀█░  ▒▒█████▓ ▒██████▒▒
░ ░▒ ▒  ░░ ▒░▒░▒░ ░ ▒▓ ░▒▓░   ░ ▐░  ░▒▓▒ ▒ ▒ ▒ ▒▓▒ ▒ ░
  ░  ▒     ░ ▒ ▒░   ░▒ ░ ▒░   ░ ░░  ░░▒░ ░ ░ ░ ░▒  ░ ░
░          ░ ░ ░ ▒    ░░   ░    ░░   ░░░ ░ ░ ░  ░  ░  
░ ░            ░ ░     ░        ░     ░           ░  
░                                     ░               
</pre>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=2500&pause=900&color=00FF9C&center=true&vCenter=true&width=600&lines=root%40corvus%3A~%23+whoami;reverse+engineer+%2F%2F+malware+dev;windows+internals+%2F%2F+x86-x64+asm;%5Bok%5D+identity+resolved" /></a>

<img src="https://img.shields.io/badge/root-corvus-00ff9c?style=flat-square&labelColor=0a0a0a">
<img src="https://img.shields.io/badge/location-alexandria%2C%20eg-8be9fd?style=flat-square&labelColor=0a0a0a">
<img src="https://img.shields.io/badge/status-compiling-ff3860?style=flat-square&labelColor=0a0a0a">

</div>

<br>

```
┌─[ boot sequence ]───────────────────────────────────────────────┐
│                                                                    │
│  [ 0.001s ] loading kernel modules ......................... ok  │
│  [ 0.043s ] mounting /home/yamen ............................ ok │
│  [ 0.112s ] init subsystem: cs+ai @ pharos university ....... ok │
│  [ 0.230s ] init subsystem: reverse-engineering ............. ok │
│  [ 0.310s ] init subsystem: malware-development .............. ok │
│  [ 0.402s ] init subsystem: windows-internals ................ ok │
│  [ 0.480s ] loading personal shell: zsh + neovim + hyprland .. ok │
│  [ 0.512s ] flag: caffeine_required ........................ true │
│                                                                    │
│  system ready. type 'about' to continue_                          │
└────────────────────────────────────────────────────────────────┘
```

<br>

## `~$ cat about.md`

I take binaries apart to understand how they *really* work — then I build
things with that knowledge. Reverse engineering is how I learn the system;
malware development is how I stress-test that knowledge against real
defenses. Memory, registers, syscalls, calling conventions — home turf.
No black boxes, no "trust me it works."

```diff
- what the docs say the program does
+ what the program actually does at runtime
```

<br>

## `~$ neofetch`

```
        _/\_              root@corvus
       ( o.o )             ----------
        > ^ <               os      : arch linux + hyprland
                             shell   : zsh
     /\_/\   /\_/\           editor  : neovim
    ( ^.^ ) ( o.o )          field   : cs/ai — cybersecurity track
     > ^ <   > ^ <           path    : c -> asm -> win internals -> malware
                             uptime  : ~12h/day, learning on repeat
                             wm      : hyprland
                             terminal: kitty
```

<br>

## `~$ ls -la ./focus`

<table>
<tr><td width="50%" valign="top">

**online**
```diff
+ reverse engineering
+ malware development
+ windows internals
+ x86 / x64 assembly
+ C — systems level
```

</td><td width="50%" valign="top">

**compiling**
```diff
+ rust
+ C — memory model / ABI, deeper
+ x86/x64 asm — godbolt-driven
+ winapi internals
```

</td></tr>
</table>

<br>

## `~$ ./arsenal --list`

<div align="center">
<img src="https://skillicons.dev/icons?i=c,cpp,csharp,dotnet,python,rust,linux,git,vim,windows&theme=dark&perline=10" />
<br><br>
<img src="https://img.shields.io/badge/Ghidra-1e1e1e?style=for-the-badge&logoColor=00ff9c&labelColor=0a0a0a"/>
<img src="https://img.shields.io/badge/x64dbg-0a0a0a?style=for-the-badge&color=ff3860"/>
<img src="https://img.shields.io/badge/IDA%20Free-0a0a0a?style=for-the-badge&color=6E4C13"/>
<img src="https://img.shields.io/badge/Godbolt-0a0a0a?style=for-the-badge&color=005f73"/>
<img src="https://img.shields.io/badge/Wireshark-0a0a0a?style=for-the-badge&color=1679A7"/>
<img src="https://img.shields.io/badge/nmap-0a0a0a?style=for-the-badge&color=00ff9c"/>
</div>

<br>

## `~$ ./builds --featured`

<details open>
<summary><b>🔻 retool</b> — PE/ELF binary dissection, CLI</summary>
<br>

Python CLI reverse engineering tool for dissecting **PE & ELF** binaries.
Independently-designed modular package architecture, built on `capstone`,
`pefile`, `pyelftools` — actively expanding toward `pwntools`,
`keystone-engine`, `unicorn`, `angr`.

```
stack   : python · capstone · pefile · pyelftools
status  : active development
next    : pwntools integration -> unicorn emulation
```

</details>

<details open>
<summary><b>🔻 CORVUS</b> — RE / malware-dev framework</summary>
<br>

Personal reverse-engineering & malware-development framework — a full
learning roadmap, a 137-instruction x86 reference (color-coded, with C
equivalents), and hands-on builds: a Windows keylogger via
`SetWindowsHookExA` / `WH_KEYBOARD_LL`, and a C reverse shell.

```
stack   : c · winapi · x86 asm · offensive security
builds  : keylogger (SetWindowsHookExA) · reverse shell (c)
```

</details>

<details>
<summary><b>🔻 Telegram Downloader Bot</b> — universal media grabber</summary>
<br>

Pulls media from virtually any site straight into Telegram, no browser
required.

```
stack   : python · telegram api · automation
```

</details>

<br>

## `~$ ./stats --proficiency`

```
low-level / offensive
  C                    ▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░  70%
  x86/x64 ASM          ▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░  55%
  reverse engineering  ▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░  60%
  windows internals    ▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░  50%

development
  python               ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░  80%
  c# / .net            ▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░  65%
  linux / shell        ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░  75%
  rust                 ▓▓▓▓▓░░░░░░░░░░░░░░░  25%
```

<br>

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Yamen1294&show_icons=true&theme=chartreuse-dark&hide_border=true&count_private=true&bg_color=0a0a0a&title_color=00ff9c&icon_color=00ff9c&text_color=c9d1d9" height="165"/>
<img src="https://github-readme-streak-stats.herokuapp.com/?user=Yamen1294&theme=dark&hide_border=true&background=0a0a0a&ring=00ff9c&fire=ff3860&currStreakLabel=00ff9c" height="165"/>

</div>

<br>

```
┌────────────────────────────────────────────────────────────┐
│  root@corvus:~# cat philosophy.txt                          │
│  ────────────────────────────                                │
│  "I don't trust what a program says it does —                │
│   I read what it actually does."                             │
│                                                                │
│  root@corvus:~# exit                                         │
│  [ session closed ]                                           │
└────────────────────────────────────────────────────────────┘
```

</div>
