<p align="center">
  <img src="https://img.shields.io/badge/uranest-llvm-2F74E8" alt="uranest/llvm">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="0.0.1">
  <img src="https://img.shields.io/badge/llvm-12-555" alt="llvm 12">
</p>

<h1 align="center">llvm</h1>

<p align="center">
  LLVM 12 bindings for <a href="https://github.com/uranest/ura">ura</a>.<br>
  Build IR from Ura and write a <code>.ll</code> file.
</p>

---

## Use

```ura
use "@/core"
use "@/llvm"

fn main() i32:
    llvm Llvm = Llvm::create("hello")
    i32t LLVMType = llvm.int_type(32)
    params Array<LLVMType>
    fty LLVMType = llvm.fn_type(i32t, params, False)
    main_fn LLVMValue = llvm.add_fn("main", fty)
    entry LLVMBlock = llvm.block(main_fn, "entry")
    llvm.at(entry)
    llvm.ret(llvm.const_int(i32t, 0))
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

## Layout

```
llvm.ura          entry — loads the bindings when LLVM-12 is present
llvm/bindings.ura LLVM-C proto declarations, link "LLVM-12"
llvm/ref.ura      LLVMType, LLVMValue, LLVMBlock
llvm/llvm.ura     Llvm builder
```
