<p align="center">
  <img src="https://img.shields.io/badge/uranest-llvm-2F74E8" alt="uranest/llvm">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="0.0.1">
  <img src="https://img.shields.io/badge/llvm-12%2B-555" alt="llvm 12+">
</p>

<h1 align="center">llvm</h1>

<p align="center">
  LLVM bindings for <a href="https://github.com/uranest/ura">ura</a>.<br>
  Build IR from Ura, write a <code>.ll</code> file, and emit a native object.
</p>

---

## Use

```ura
use "@/core"
use "@/llvm"

fn main() i32:
    llvm LLVM = LLVM::new("hello")
    i32t LLVMType = llvm.int(32)
    params Array<LLVMType>
    fty LLVMType = llvm.func(i32t, params, False)
    mainFn LLVMValue = llvm.func("main", fty)
    entry LLVMBlock = llvm.block(mainFn, "entry")
    llvm.at(entry)
    llvm.ret(llvm.int(i32t, 0))
    llvm.write("hello.ll")
    return 0
```

```
ura.lock
  dep llvm 0.0.1 https://github.com/uranest/llvm <commit>
```

```
ura install
ura main.ura
./main
```

## Native library

```
make          # install LLVM if it is missing, any OS and arch
make check
```

`ura install` installs the Ura package. The C library is installed by `make` in that package folder. If the C library is missing, the package prints the full folder path and the command to copy: `make -C` followed by that path.

If LLVM is missing, the package prints the full folder path and `make -C` with that path, then skips the bindings.

## Layout

```
_.ura             entry — loads the bindings when an LLVM library is present
bindings/         LLVM-C proto declarations, links the newest LLVM 12–23
ref/              LLVMType, LLVMValue, LLVMBlock
module/           LLVM builder
                  type.ura func.ura data.ura mem.ura
                  flow.ura math.ura cast.ura life.ura
                  life also makes the target machine, checks the module,
                  and emits an object file
```

## Used by

This library stays in [uranest](https://github.com/uranest). These apps use it:

No demo app in this tree uses it yet.

## Ura

- Compiler: [uranest/ura](https://github.com/uranest/ura)
- Site: [uranest.github.io/website](https://uranest.github.io/website)
- Repos: [github.com/uranest](https://github.com/uranest)
