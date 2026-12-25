### 0 Intro

1. ~~我不会 dp 状物。我不会贪心状物。~~

2. 要是我有 chx 一半的注意力就好了。

---

### 1.1 全选

首先超过值域范围的 $L$ 可以直接判无解，下文不讨论。

如果我们把所有物品都选上，总重量是固定的：

$$
sum = \sum_{i = -m}^m i \times a_i
$$

此时选的物品数是最多的，但总重量 $sum$ 不一定等于 $L$。

### 1.2 调整

通过 **删除** 或 **添加** 物品来调整 $sum$ 到 $L$，同时尽量保持物品数量多。

- $sum > L$ 说明太重，删除。
- $sum < L$ 说明太轻，添加。

---

考虑贪心粗调。

### 2.1 贪心策略

为了尽量保持物品数量多，我们选择**对物品数量影响小、但对重量影响大的物品**来调整，也即质量绝对值大的物品。

- $sum > L$ 从 **最重** 的物品 $m$ 开始删除
- $sum < L$ 从 **最轻** 的物品 $-m$ 开始删除

:::success[greedy-CODE]
```cpp
void greedy() {
    
    int i = 2 * m;
    while(sum > L && i > m) {
        LL del = min((sum - L) / (i - m), a[i]);
        val[i] = a[i] - del;
        sum -= (i - m) * del;
        i--;
    }
    
    i = 0;
    while(sum < L && i < m) {
        LL del = min((L - sum) / (m - i), a[i]);
        val[i] = a[i] - del;
        sum -= (i - m) * del;
        i++;
    }
    
}
```
:::

### 2.2 贪心结论

贪心调整后，$sum$ 离 $L$ 最多差 $m$。

:::info[证明]
不妨 $sum > L$，要证 $sum - L \le m$。

考虑反证：若 $sum - L > m$，则必然可以再**删去一个重量 $\in [1, m]$ 的物品**或加上一个重量 $\in [-m, -1]$ 的物品，使得 $sum$ 更接近 $L$。

$sum < L$ 时同理。
:::

也即 **$sum \in [L - m, L + m]$**。

---

考虑背包细调。

### 3.1 值域范围

其实本题是裸的多重背包，但 $L$ 范围达到了 $10^{18}$，显然需要通过**平移值域**（我不太确定 OI 里是否这么称呼，姑且这么说吧）进行优化。

在贪心调整后，由于 $|sum - L| \le m$，可以平移值域至 $[0, m]$ 范围。

在背包过程中，我们可能暂时偏移（比如先加后减），所以值域会超出 $[0, m]$。

分析上述调整，可得值域范围在 $[-m^2, m^2]$ 内，只需在这个范围内做背包。

:::info[证明]
我们回顾刚才的贪心。对于贪心能达到的 $sum$，其答案一定是最优解。

（我们之所以还要背包，是因为贪心不能直达 $L$。）

故如果一个 $sum$ 的值在贪心和背包的调整中都出现了，贪心的解一定不劣。

那么 $[L - m, L]$（或者 $[L, L + m]$）中的每个 $sum$ 都至多出现一次，所以调整过程中每个物品最多被添加或删除 $m$ 次，每次最大影响为 $m$，于是确定值域为 $[-m^2, m^2]$。
:::

### 3.2 背包

设 $f[x]$ 表示总重量与 $L$ 的差值为 $x$ 时，能得到的 **最大物品数量**

初始状态：贪心调整后的重量差 $tmp = m \times m - L + sum$（这里二次平移了值域，平移 $m^2$ 避免负数下标。）

二进制拆一下跑多重背包即可。

:::success[dp-CODE1]
```cpp
void dp(LL w, LL v, int cnt) {
    
    if(w > 0) {
        for(int i = 0; cnt > 0; i++) {
            int num = min((1 << i), cnt);
            cnt -= num;
            LL W = w * num, V = v * num;
            for(int j = M; j >= W; j--) f[j] = max(f[j], f[j - W] + V);
        }
    }else {
        for(int i = 0; cnt > 0; i++) {
            int num = min((1 << i), cnt);
            cnt -= num;
            LL W = w * num, V = v * num;
            for(int j = 0; j - W <= M; j++) f[j] = max(f[j], f[j - W] + V);
        }
    }
    
}
```
:::

注意每个物品都有删除和添加两种操作。

:::success[dp-CODE2]
```cpp
for(int i = 0; i <= (m << 1); i++) {
        if(i == m) continue;
        if(val[i]) dp(-(i - m), -1, min(val[i], M)); // 删除 
        if(a[i] - val[i]) dp(i - m, 1, min(a[i] - val[i], M)); // 添加 
    }
```
:::

做完后，看 $f[m \times m]$（即重量差为 $0$ 的状态）的值：

- 如果为负数，说明不可达，输出 `impossible`
- 否则输出 $f[m \times m]$，即最大物品数

---

### 4 实现

核心是 **先贪心调整到接近 $L$，再用背包精确调整**。

:::success[CODE]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define LL long long
const int N = 305;

int m, st;
LL L, sum, M;
LL a[N << 1], val[N << 1], f[N * N << 1];

void greedy() {
    
    int i = 2 * m;
    while(sum > L && i > m) {
        LL del = min((sum - L) / (i - m), a[i]);
        val[i] = a[i] - del;
        sum -= (i - m) * del;
        i--;
    }
    
    i = 0;
    while(sum < L && i < m) {
        LL del = min((L - sum) / (m - i), a[i]);
        val[i] = a[i] - del;
        sum -= (i - m) * del;
        i++;
    }
    
}

void dp(LL w, LL v, int cnt) {
    
    if(w > 0) {
        for(int i = 0; cnt > 0; i++) {
            int num = min((1 << i), cnt);
            cnt -= num;
            LL W = w * num, V = v * num;
            for(int j = M; j >= W; j--) f[j] = max(f[j], f[j - W] + V);
        }
    }else {
        for(int i = 0; cnt > 0; i++) {
            int num = min((1 << i), cnt);
            cnt -= num;
            LL W = w * num, V = v * num;
            for(int j = 0; j - W <= M; j++) f[j] = max(f[j], f[j - W] + V);
        }
    }
    
}
void solve() {
    for(int i = 0; i <= (m << 1); i++) {
        if(i == m) continue;
        if(val[i]) dp(-(i - m), -1, min(val[i], M)); // 删除 
        if(a[i] - val[i]) dp(i - m, 1, min(a[i] - val[i], M)); // 添加 
    }
}
void init() {
    M = (m * m << 1), st = m * m + (sum - L);
    memset(f, -0x3f, sizeof(f));
    f[st] = 0;
    for(int i = 0; i <= (m << 1); i++) f[st] += val[i];
}
int main() {
    
    // 1. 计算全选的总重量范围 [up, dn]
    scanf("%d %lld", &m, &L);
    LL up = 0, dn = 0;
    for(int i = 0; i <= (m << 1); i++) {
        scanf("%lld", &a[i]);
        val[i] = a[i];
        if(i < m) dn += a[i] * (i - m);
        else up += a[i] * (i - m);
    }
    
    // 2. 如果 L 不在这个范围，直接无解
    if(L < dn || L > up) {
        printf("impossible\n");
        return 0;
    } 
    
    sum = dn + up;
    greedy(); // 3. 贪心调整，让 sum 进入 [L-m, L+m]
    
    init();
    solve(); // 4. 二进制优化多重背包。
    
    if(f[m * m] < 0) printf("impossible\n");
    else printf("%lld\n", f[m * m]); 
    
    return 0;
}
```
:::

~~dp 好难我好菜。~~
