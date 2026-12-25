可能写得不太好，请大家见谅。

## 题目分析

题目要求我们从集合 $\{1,2,…,n\}$ 中选出**最大子集** $S$，满足 $\forall x,y\in S,\ x\oplus y \notin S$。

## 解题思路

设 $h$ 为**不大于 $n$ 的最大 $2$ 的幂**，即 $h = 2^{\left\lfloor\log_2{n}\right\rfloor}$。令 $x = \frac{h}{2}$

我们可以构造满足条件的最大子集为：

$$S = \left\{ x, x+1, \dots, \min(3x-1, n) \right\}$$

也就是取闭区间 $[x,\ \min(3x-1,n)]$ 作为答案集合。

---

### 证明：

##### 第一部分：区间 $[x, 3x-1]$ 的合法性证明：

我们将区间 $[x, 3x-1]$ 分为两部分：

1. $A = [x, 2x-1]$（最高位为 $x$）；

2. $B = [2x, 3x-1]$（最高位为 $2x$）。

任取 $a,b\in [x, 3x-1], a < b$，分三种情况讨论：

1. $a,b\in A$：

   这时 $a,b$ 的二进制最高位均为第 $\log_2{x}$ 位；
   
   $a\oplus b$ 的最高位会抵消，故 $a\oplus b < x$，不在 $[x, 3x-1]$ 中。

2. $a,b\in B$：

    令 $a = 2x + a',\ b = 2x + b'$，其中 $a',b'\in [0, x-1]$；

   $a\oplus b = (2x\oplus 2x)\oplus (a'\oplus b') = a'\oplus b' < x$，不在 $[x, 3x-1]$ 中。

3. $a\in A,\ b\in B$：

   $a$ 的最高位是 $x$，$b$ 的最高位是 $2x$；

   $a\oplus b$ 的最高位是 $x\oplus 2x = 3x$，故 $a\oplus b \ge 3x$，不在 $[x, 3x-1]$) 中。

综上，区间 $[x, 3x-1]$ 满足约束条件。

##### 第二部分：最优性证明：

~~我暂时不会~~

## 代码

``` cpp
#include <iostream>
using namespace std;
int main(){
    int t,c;
    scanf("%d%d",&t,&c);
    while(t--){
        int n;
        scanf("%d",&n);
        if(n==1){ // 特判：n=1时只有{1}一个解
            printf("1\n1\n");
            continue;
        }
        int x=1<<(30-__builtin_clz(n)); // n的二进制第二高位
        int y=min(x*3-1,n);
        printf("%d\n",y+1-x);
        while(x<=y){
            printf("%d%c",x," \n"[x==y]);
            ++x;
        }
    }
}
```
