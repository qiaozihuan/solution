# 题解 倍增 + 并查集

双倍经验 [P3295 萌萌哒](https://www.luogu.com.cn/problem/P3295)

使用了 AI 进行复杂度计算，并不确保时间复杂度计算绝对正确，只需要知道第一种做法暴力肯定过不了就行了，见谅。

## 题目概述

给定 $n$ 个灯泡和 $m$ 个约束，每个约束要求区间 $[a_i, a_i+l_i-1]$ 和 $[b_i, b_i+l_i-1]$ 的灯泡颜色完全相同。求满足所有约束时，灯链最多能有多少种不同颜色（即等价集合的数量）。

问题本质是维护灯泡位置的等价关系（同一等价集合中的灯泡颜色必须相同），最终答案为等价集合的数量，通俗的说其实就是找满足每个集合里的灯泡颜色得一样，不同组可以不一样的集合个数。

## 暴力并查集

### 思路

每个要求 $a$ 开始 $l$ 个和 $b$ 开始 $l$ 个颜色相同，说白了就是：

- 第 $a$ 个和第 $b$ 个要同色

- 第 $a+1$ 个和第 $b+1$ 个要同色

- ...

- 第 $a+l-1$ 个和第 $b+l-1$ 个要同色

每个约束 $a, b, l$ 使用并查集维护等价于对 $0 \leq k < l$，合并位置 $a+k$ 和 $b+k$。直接暴力遍历每个约束的所有位置，用基础并查集维护等价集合。

### 代码实现 $O(m \cdot l + n \cdot \alpha(n))$

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define endl '\n'

const int N = 5e5 + 86;
ll fa[N];
inline ll find(ll x) {
    if(fa[x] == x) return x;
    return fa[x] = find(fa[x]);
}
inline void merge(ll x, ll y) {
    fa[find(x)] = find(y);
}

int main() {
    ll n, m;
    cin >> n >> m;
    for(ll i = 1; i <= n; i++) fa[i] = i;
    // 处理每个约束
    for(ll i = 1; i <= m; i++) {
        ll x, y, len;
        cin >> x >> y >> len;
        // 逐位置合并，暴力处理
        for(ll j = 0; j < len; j++) {
            merge(x + j, y + j);
        }
    }
    // 统计等价集合数量
    unordered_set<ll> book;
    for(ll i = 1; i <= n; i++) book.insert(find(i));
    cout << book.size();
    return 0;
}
```

这肯定过不了，所以我们考虑优化。



## 倍增并查集

### 思路

核心想法就是不逐个合并灯泡，而是批量合并一段一段的灯泡，最后再把大段拆成小段，直到每个灯泡的关系都确定。

借鉴倍增思想，我们可以尝试着将连续区间的合并转化为 $2$ 的幂次长度的区间合并，再从大到小拆分，最终还原到单个位置的等价关系。

我们将并查集的 $\text{fa}$ 数组重定义为 $\text{fa}[i][k]$，表示以 $i$ 为起点、长度为 $2^k$ 的区间的 **代表元**。例如：

- $\text{fa}[i][0]$ 对应单个位置 $i$（长度为 $2^0=1$）；
- $\text{fa}[i][3]$ 对应区间 $[i, i+7]$（长度为 $2^3=8$）。

合并长度为 $2^k$ 的区间 $[x, x+2^k-1]$ 和 $[y, y+2^k-1]$，等价于合并它们的代表元 $\text{fa}[x][k]$ 和 $\text{fa}[y][k]$。

### 步骤

初始化，对每个 $k$（$0 \leq k < 30$，覆盖 $2^{30} > 5 \times 10^5$），初始化 $\text{fa}[i][k] = i$，即每个长度为 $2^k$ 的区间初始代表元为自身起点。

处理约束，对每个约束 $a, b, l$，将长度 $l$ 拆分为若干个 $2^k$ 的和（二进制拆分），合并对应长度的区间：

- 从大到小枚举 $k$（如 $k=29$ 到 $0$）；
- 若 $2^k \leq l$，则合并 $\text{fa}[a][k]$ 和 $\text{fa}[b][k]$；
- 将 $a, b$ 分别向后移动 $2^k$，$l$ 减去 $2^k$，直到 $l=0$。

下推合并，枚举 $k$ 从大到小，将长度为 $2^k$ 的区间合并下推到长度为 $2^{k-1}$ 的子区间：

- 对每个起点 $i$，找到长度为 $2^k$ 的区间的代表元 $\text{root} = \text{find}(i, k)$；
- 合并 $\text{fa}[i][k-1]$ 和 $\text{fa}[\text{root}][k-1]$（左半子区间）；
- 合并 $\text{fa}[i+2^{k-1}][k-1]$ 和 $\text{fa}[\text{root}+2^{k-1}][k-1]$（右半子区间）。

统计答案，遍历所有位置 $i$，统计 $\text{fa}[i][0]$ 的不同代表元数量（即单个位置的等价集合数量）。



### 代码实现 $O((n + m) \cdot \log n \cdot \alpha(n))$

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define endl '\n'
#define dbug(x) (void)(cerr << #x << " = " << (x) << endl)


const int N = 5e5 + 86;
ll fa[N][32];

inline ll find(ll x , ll k){
    if(fa[x][k] == x) return x;
    return fa[x][k] = find(fa[x][k] , k);
}

inline void merge(ll x , ll y , ll k){
    fa[find(x , k)][k] = find(y , k);
}

int main(){
    ll n ,m;
    cin >> n >> m;
    for(ll k = 0;k < 30;k++){
        for(ll i = 1;i + (1 << k) - 1 <= n;i++){
            fa[i][k] = i;
        }
    }

    for(ll i = 1;i <= m;i++){
        ll x , y , len;
        cin >> x >> y >> len;
        for(ll k = 30;k >= 0;k--){
            if((1 << k) <= len){
                merge(x , y , k);
                x += (1 << k);
                y += (1 << k);
                len -= (1 << k);
            }
        }
    }

    for(ll k = 30; k > 0;k--){
        for(ll i = 1;i + (1 << k) - 1 <= n;i++){
            merge(i , find(i , k) , k - 1);
            merge(i + (1 << k - 1) , find(i , k) + (1 << k - 1) , k - 1);
        }
    }

    unordered_set<ll> book;
    for(ll i = 1;i <= n;i++){
        book.insert(find(i , 0));
    }
    cout << book.size() << endl;
    return ~~ (0 ^ 0);
}

```
