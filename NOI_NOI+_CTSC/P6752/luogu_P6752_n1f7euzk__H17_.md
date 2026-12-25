## 知识引入

独热编码 one-hot encoding：该编码使用 $N$ 位二进制数表示 $1\sim N$ 的数值。对于给定数字 $X$，我们仅将第 $X$ 位设为 $1$，其余位均设为 $0$。

此方法有如下特点：
1. 写入：每次只需写入 $1$ 位数据；

2. 读取：读取数值最多需 $N-1$ 次检测（需扫描寻找值为 $1$ 的位）；

3. 比较：数值比较稍快，平均仅需 $\frac{N-1}{2}$ 次检测（只需从当前位置向最近的端点 $1$ 或 $N$ 方向搜索）。

## 题目分析

首先有一个部分分做法：二进制分解，较为简单，这里不在阐述。

此时我们遇到了瓶颈，【知识引入】中的独热编码可以尝试加进制。

经过尝试、计算，我们发现这并不可行。

由于 $MaxA+MaxB=10$ 才可以获得 $100$ 分，考虑找到两者关系。

$MaxB$ 的数值是进制 $MaxA+\frac{k}{2}$（如果最高位相同直接往下走，不然的话枚举较接近的一半）。

不难发现两者“相似度”越高，$B$ 越大，$MaxB$ 也越大（$B$ 表示单次，如果下文有 $A$，同理）。

考虑多往后考虑一位需要多 $1$ 的代价，摊到 $\frac{k}{2}$ 上的话应该让 $k\gets k-2$。

考虑使用**不同进制**，分别表示这个数。

我们不妨尝试 $A$：（此处会省略部分枚举，列举部分见下）

- $MaxA=3,MaxB=7$，进制 $14,12,10$，数量 $14\times 12\times 10<4096$；

- $MaxA=4,MaxB=6$，进制 $12,10,8,6$，数量 $12\times 10\times 8\times 6>4096$；

- $MaxA=5,MaxB=5$，进制 $10,8,6,4,2$，数量 $10\times 8\times 6\times 4\times 2<4096$。

取 $MaxA=4,MaxB=6$ 即可。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
extern"C" void bit_set(int);
extern"C" int bit_get(int);
extern"C" void remember(int a){
    int w=(a/1)%6+31,z=(a/6)%8+23,y=(a/48)%10+13,x=(a/480)%12+1;
    bit_set(x),bit_set(y),bit_set(z),bit_set(w);
    return;
}
extern"C" int compare(int a){
    int w=(a/1)%6+1,z=(a/6)%8+1,y=(a/48)%10+1,x=(a/480)%12+1;
    if(bit_get(x))
        goto g;
    if(x<=6){
        for(int i=1;i<x;i++)
            if(bit_get(i))
                return 1;
        return-1;
    }
    else{
        for(int i=12;i>x;i--)
            if(bit_get(i))
                return-1;
        return 1;
    }
    g:;
    if(bit_get(y+12))
        goto h;
    if(y<=5){
        for(int i=1;i<y;i++)
            if(bit_get(i+12))
                return 1;
        return-1;
    }
    else{
        for(int i=10;i>y;i--)
            if(bit_get(i+12))
                return-1;
        return 1;
    }
    h:;
    if(bit_get(z+22))
        goto q;
    if(z<=4){
        for(int i=1;i<z;i++)
            if(bit_get(i+22))
                return 1;
        return-1;
    }
    else{
        for(int i=8;i>z;i--)
            if(bit_get(i+22))
                return-1;
        return 1;
    }
    q:;
    if(bit_get(w+30))
        return 0;
    if(w<=3){
        for(int i=1;i<w;i++)
            if(bit_get(i+30))
                return 1;
        return-1;
    }
    else{
        for(int i=6;i>w;i--)
            if(bit_get(i+30))
                return-1;
        return 1;
    }
}
```
