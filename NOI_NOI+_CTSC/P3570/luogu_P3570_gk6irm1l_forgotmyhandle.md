[题目传送门](https://www.luogu.com.cn/problem/P3570)

## 分析
下文左边的指的就是 Bitie 的，右边的指的就是 Bytie 的。

首先不难想到枚举相遇点，然后看左边的出发位置左边和右边的出发位置右边有没有重复位置。

---

根据贪心的原则，我们希望求出最靠右的左出发位置和最靠左的右出发位置。左右是对称的，所以只考虑一边。有一个朴素的想法，就是对每个位置维护每种颜色在这个位置之前最后一次的出现位置，然后暴力跳。但是这样显然过不去，我们考虑优化。

注意到每种颜色在左边的抢劫序列中最多只会出现一次，也就是说每种颜色的前驱是一定的。所以我们就只需要对每个位置维护其颜色的前驱颜色在这个位置之前的最后一次出现是在哪里。然后每次就顺着记录的位置往前跳，直到跳到左边抢劫序列的开头颜色。此时的位置就是最靠右的左出发位置。容易发现暴力跳的过程可以用类似路径压缩的方法搞到 $\mathcal{O}(1)$，所以这部分就是 $\mathcal{O}(n)$ 的。

---

接下来的问题是给定 $x, y$，求 $[1, x]$ 和 $[y, n]$ 中是否有相同颜色。观察到当相遇点单增时，$x, y$ 都是单增的。所以可以使用双指针维护。这也是 $\mathcal{O}(n)$ 的。

## 代码
```cpp
#include <iostream>
using namespace std;
int n, k;
int pc[1000005], nc[1000005];
int cpc[1000005], cnc[1000005];
int clr[1000005];
int a, b;
int ca[1000005], cb[1000005];
int lst[1000005];
int L[1000005], R[1000005];
int cl[1000005], cr[1000005];
int ans[1000005], acnt;
int ocnt;
void Add(int x) { ocnt += (cl[clr[x]]++ == 0 && cr[clr[x]]); }
void Del(int x) { ocnt -= (--cr[clr[x]] == 0 && cl[clr[x]]); }
int main() {
    cin >> n >> k;
    for (int i = 1; i <= n; i++) cin >> clr[i];
    cin >> a >> b;
    for (int i = 1; i <= a; i++) cin >> ca[i];
    for (int i = 1; i <= b; i++) cin >> cb[i];
    for (int i = 1; i <= b / 2; i++) swap(cb[i], cb[b - i + 1]);
    for (int i = 1; i <= a; i++) cpc[ca[i]] = (i == 1 ? ca[i] : ca[i - 1]);
    for (int i = 1; i <= b; i++) cnc[cb[i]] = (i == b ? cb[i] : cb[i + 1]);
    for (int i = 1; i <= n; i++) {
        if (cpc[clr[i]]) 
            L[i] = (cpc[clr[i]] == clr[i] ? i : L[lst[cpc[clr[i]]]]);
        lst[clr[i]] = i;
    }
    for (int i = 1; i <= k; i++) lst[i] = n + 1;
    R[n + 1] = n;
    for (int i = n; i; i--) {
        if (cnc[clr[i]]) 
            R[i] = (cnc[clr[i]] == clr[i] ? i : R[lst[cnc[clr[i]]]]);
        lst[clr[i]] = i;
    }
    for (int i = 1; i <= n; i++) cr[clr[i]]++;
    for (int i = 1, l = 0, r = 1; i <= n; i++) {
        if (clr[i] != ca[a]) 
            continue;
        while (l < L[i]) Add(l++);
        while (r <= R[i]) Del(r++);
        ocnt ? (ans[++acnt] = i) : 0;
    }
    cout << acnt << "\n";
    for (int i = 1; i <= acnt; i++) cout << ans[i] << " ";
    cout << "\n";
    return 0;
}
```
### 注意

请注意输入的右序列的顺序。
