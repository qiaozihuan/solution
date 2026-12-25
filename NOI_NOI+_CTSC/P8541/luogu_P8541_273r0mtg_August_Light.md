# P8541 「Wdoi-2」死亡之后愈发愉悦 题解

[题目传送门](https://www.luogu.com.cn/problem/P8541)

## 写在前面

倍增好题。好题。好题。

~~所需知识不超过 CSP-J 范围，但是它却是一道紫题~~。

## 题意简述

**【这是一道交互题】**

定义 $f(x)$ 表示严格大于 $x$ 的最小的完全平方数，定义 $g(x)$ 为小于等于 $x$ 的最大的完全平方数。

一个正整数是可爱数，当且仅当 $x-g(x)<f(x)-x$。

每组数据的答案为一个正整数 $a$，每次询问请输出一个参数 $x\quad(x\in[0,10^9])$，交互库会返回 $a+x$ 是不是可爱数。

请通过适当的询问找出 $a$。

$1 \le a \le 10^{12}$。询问次数小于 $64$ 次。

## 解法

使用 [Maxmilite](https://www.luogu.com.cn/user/274993) 老师在[洛谷 2022 算法竞赛秋令营 - 基础组](https://class.luogu.com.cn/course/yugu22ajc)课件中的做法。

> 未知上界二分的最好方法是倍增。

### 朴素做法（44pts）

记 $ask(x)$ 为 $a+x$ 是否珂爱。

首先一眼就知道在 $[i^2, (i+1)^2)$ 中前 $i+1$ 个数珂爱，后 $i$ 个数不珂爱。

用粉色代表珂爱数，用绿色代表非珂爱数。不妨打一个小表。

$$\textcolor{#FF9ADE}{\text{1 2 }} \textcolor{#71C047}{\text{3 }}\textcolor{#FF9ADE}{\text{4 5 6 }}\textcolor{#71C047}{\text{7 8 }}\textcolor{#FF9ADE}{\text{9 10 11 12 }}\textcolor{#71C047}{\text{13 14 15}} \dots$$

把数轴分为一个一个一个同色的区域。

发现粉色区域和绿色区域的长度都依次递增。

据此，我们发现我们只需要根据：

- $a$ **是否珂爱**
- $a$ **所在区间的下一个区间的左端点和右端点**

这样三个信息就可以得到 $a$ 的值。

（取下一个区间是因为只能查询比 $a$ 大的信息，查不到 $a$ 所在区间左端点）

为方便说明，记 $a$ 所在下一个区间为 $[a+l,a+r]$。

交互题，肯定是 $\log$ 级别的解法，想到二分和倍增。

二分有一个巨大的问题：$ask$ 函数不满足单调性。

考虑倍增。

我们查询 $a+2^0, a+2^1, a+2^2, a+2^3, \dots$，直到 $a+2^k$ 时 $ask$ 的值与 $ask(0)$ 不同，可以证明 $a+2^k$ **就在下一个区间内**。

证明：极端情况下 $a$ 应该出现在一个粉色区间的最左侧（即 $a$ 为完全平方数），设该粉色区间长为 $len$，则后面的绿色区间长为 $len-1$。显然在粉色区间内最长的一步只能跳 $len-1$ 的长度，下一步无法直接越过绿色区间。

接下来我们在 $(a+2^{k-1},a+2^k]$ 间二分或倍增，可以获得 $l$ 的值。

同理，以 $l$ 为起点再次倍增，可以获得 $r$ 的值。

记 $len = r - l + 1$。

- 如果 $a$ 是可爱数，那么答案为 $len^2+len+1-l$。
- 如果 $a$ 不是可爱数，那么答案为 $(len-1)^2-l$。

这个做法时间复杂度正确，但是询问次数炸了，可以获得 $44$ 分的好成绩。

> 这是紫题！你写到 $44$ 分！多好的成绩呐。

### 正解（100pts）

算一下现在需要多少询问。当前区间的长度大约为 $\sqrt a$，因为要进行四次倍增或二分，所以询问次数大约是 $4 \log \sqrt a$，约为 $80$，不能卡进 $64$ 次的限制（悲）。

但是我们发现第 $1$ 次和第 $3$ 次倍增是可以合并的。具体来说，在以 $l$ 为起点试图得到 $r$ 的值时，并不需要从 $2^0$，开始，我们直接从第一次倍增结束时的步长开始就行了。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;

bool ask(LL x) {
    printf("? %lld\n", x); fflush(stdout);
    int ret; scanf("%d", &ret);
    return ret;
}
void print(LL a) {
    printf("! %lld\n", a); fflush(stdout);
}

LL step = 0, l = 0, r = 0;
void binary_lifting1(LL &v, LL start, bool stat) { // 正着倍增
    for (;;step++) {
        LL pos = start + (1ll << step);
        if (ask(pos) != stat)
            break;
        v = pos;
    }
}
void binary_lifting2(LL &v, bool stat) { // 反着倍增
    for (step--; step >= 0; step--) {
        LL pos = (1ll << step);
        if (ask(v + pos) != stat)
            continue;
        v += pos;
    }
}

int main() {
    int t; for (scanf("%d", &t); t--;) {
        step = l = r = 0;

        bool ask0 = ask(0);
        binary_lifting1(l, 0, ask0);
        LL tmp = step; step--;
        binary_lifting2(l, ask0); l++;
        // 此时 l 已算好

        r = l; step = tmp;
        binary_lifting1(r, l, !ask0);
        binary_lifting2(r, !ask0);
        // 此时 r 已算好

        LL len = r - l + 1;
        if (ask0)
            print(len*len + len + 1 - l);
        else
            print((len-1)*(len-1) - l);
    }
    return 0;
}
```
