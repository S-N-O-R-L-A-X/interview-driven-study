# Typescript

## Typescript 泛型

## 柯里化

柯里化在类型层面的难点在于：需要将函数参数元组拆开，返回一个递归嵌套的一元函数类型，直到参数耗尽。

```ts
type Curried<F> = F extends (...args: infer A) => infer R
  ? A extends [infer First, ...infer Rest]
    ? (arg: First) => Curried<(...args: Rest) => R>
    : R
  : never;

function curry<F extends (...args: any[]) => any>(fn: F): Curried<F> {
  return function curried(...args: any[]): any {
    if (args.length >= fn.length) {
      return fn(...args);
    }
    return (...nextArgs: any[]) => curried(...args, ...nextArgs);
  } as any;
}
```


## `type`和`interface`的区别

<table>
  <th>
    <td>type</td>
    <td>interface</td>
  </th>
  <tr>
    <td>定义广度</td>
    <td>可以声明任何类型，包括基本类型、联合类型（|）、元组、枚举，甚至映射类型。</td>
    <td>只能描述对象结构（包括函数签名、类构造器）</td>
  </tr>
  <tr>
    <td>同名类型</td>
    <td>同名会报编译错误</td>
    <td>定义多个同名的 interface 会自动合并为一个</td>
  </tr>
  <tr>
    <td>扩展方式</td>
    <td> 使用 &（交叉类型）扩展。如果同名属性冲突，它会直接生成 never 类型或者直接用后面的覆盖，不会主动报错</td>
    <td> 使用 extends 关键字扩展。如果两个父类型存在同名属性且类型不兼容，它会直接报错</td>
  </tr>
  <tr>
    <td>应用</td>
    <td>类型检查性能较差</td>
    <td>类型检查性能更好（缓存机制更优），且在 IDE 中的错误提示通常更清晰</td>
  </tr>
</table>
