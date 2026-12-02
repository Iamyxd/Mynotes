---
created: 2026-09-12T07:55
updated: 2026-09-13T07:32
---

# Rustlings 练习笔记

## 错误处理

`Option(T)`表示"有/没有",`Result<T, E>` 表示“成功 / 失败，而且失败时告诉你为什么”

### Result 的用法

```rust
if someone is true{
	Ok("This is true!");
}else{
	Err("This is false!");
}
```

### 问号运算符

`let qty = item_quantity.parse::<i32>()?;` 
这里的`item_quantity`是`&str`类型,此句的意思就是说:将`item_quantity`解析成`i32`的类型,如果成功就将此值赋给qty,否则就把Err直接返回给qty,相当于:

```rust
let result = item_quantity.parse::<i32>();

let qty = match result {
    Ok(value) => value,
    Err(error) => return Err(error),
};
```

### map 与 map_err

- `map` → 对 `Ok` 里面的值进行转换
- `map_err` → 对 `Err` 里面的错误进行转换

[[Rust 目录#语言基础与练习|Rust 目录]] · [[笔记导航|总目录]]
