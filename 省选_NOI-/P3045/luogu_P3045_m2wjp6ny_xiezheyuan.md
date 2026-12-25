**摘要：本文将从模拟费用流的角度来研究本题。**

## 简要题意

有 $n$ 头牛，$K$ 张优惠券，$M$ 块钱。购买第 $i$ 头牛有两种方法：

- 花费 $p_i$ 元。
- 花费一张优惠券，然后只需要花费 $c_i$ 元。

求最终钱数非负的前提下，最多可以购买多少头牛。

$1\leq K\leq n\leq 5\times10^4,1\leq c_i\leq p_i\leq 10^9,1\leq M\leq 10^{14}$

## 思路

看到这道题，不难想到一个经典的费用流模型。大概长这样（以 $4$ 头牛为例）：

![](https://cdn.luogu.com.cn/upload/image_hosting/do76itf6.png)

[Graphviz 链接](http://u5a.cn/itIMB)

其中形如 Ix 的点表示牛。形如 Ox 的点表示牛选择使用原价购买，C 表示牛选择使用优惠券购买。S 和 T 分别表示超级源点和超级汇点。边上的二元组中，第一个表示容量，第二个表示费用。

原问题就转变成了限制总费用 $\leq M$ 的最大流问题。

先考虑随便选择一种方案，然后再逐步进行调整。假如我们选择 $c$ 的前 $k$ 小选择使用优惠券，其他的暂时不知道怎么选。

考虑新的一个点我们该如何选择，说白了就是如何在图上增广。我们事实上有下面几种增广情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/6vasly90.png)

第一种，如上图所示，直接原价购买。

第二种情况显然需要使用优惠券，但是优惠券已经被我们提前用光了，所以只能通过先走反悔边退流，让出 $1$ 个单位的流量。

实际上还有一种情况，就是干脆以前的点不选了，改选其他点，这种决策会导致答案不变，而费用增加，我们就没必要干了（具体原因和之后的贪心策略有关，假如之前选择 C 现在还选 C 反而更优，则违反堆性质，假如之前选 C 现在改选 P 反而更优，则违反先选择最小的这一性质，其余情况同理，不过现在请大家忽略这一种情况）。

第一部分，退流：

![](https://cdn.luogu.com.cn/upload/image_hosting/m9eltpfj.png)

第二部分，重新走 C 点：

![](https://cdn.luogu.com.cn/upload/image_hosting/v33mrboj.png)

分析完这些情况后，我们再来看一下费用的变化：

- 第一种情况，需要增加 $p_i$ 的费用。
- 第二种情况，假设被退流的是 $j$，则需要增加 $p_j-c_j+c_i$ 的费用。

第一种情况，我们可以开一个关键字为 $p$ 的小根堆。第二种情况，由于选择哪个 $j$ 只对费用产生影响，所以我们可以用小根堆找出走过 C 的点中 $p-c$ 最小值。至于 $c_i$，我们同样可以开一个关键字为 $c$ 的小根堆。

对于之后 $k+1\sim n$，我们找出 $p,c$ 关键字小根堆各自的堆顶，$p$ 对应增加 $p_i$ 费用，$c$ 对应增加 $p_j-c_j+c_i$ 费用，找出最小值，对这个最小值对应的增广路进行增广即可。

注意题目要求费用 $\leq M$，而之后的过程中我们不可能减少费用（题目限制 $p,c$ 均为正数，且 $p\geq c$）。所以只要当前费用 $>M$ 就结束循环是靠谱的。

时间复杂度 $O(n\log n)$。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 5e4 + 5;
struct cow { int c, p; } a[N];
int n, m, k, ans;

template<class T> using heap = priority_queue<T, vector<T>, greater<T> >;
bitset<N> used;
heap<int> q;
heap<pair<int,int> > sp, sc;

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n >> k >> m;
    for(int i=1;i<=n;i++){
        cin >> a[i].p >> a[i].c;
    }
    sort(a+1, a+n+1, [](cow x, cow y){return x.c < y.c;});
    for(int i=1;i<=k;i++){
        if(m < a[i].c) break;
        ans++; m -= a[i].c;
        q.push(a[i].p - a[i].c); used[i] = 1;
    }
    for(int i=(k+1);i<=n;i++){
        sp.push({a[i].p, i});
        sc.push({a[i].c, i});
    }
    for(int i=(k+1);i<=n;i++){
        while(!sc.empty() && used[sc.top().second]) sc.pop();
        while(!sp.empty() && used[sp.top().second]) sp.pop();
        // cout << sc.size() << sc.top().second << ' ' << sp.size() << sp.top().second << '\n';
        int xc = sc.top().second, xp = sp.top().second;
        int yc = (q.empty() ? LLONG_MAX : (q.top() + a[xc].c)), yp = a[xp].p;
        if(yc < yp){
            // cout << xc << '\n';
            if(m < yc) break;
            ans++; m -= yc;
            q.pop(); used[xc] = 1; q.push(a[xc].p - a[xc].c); sc.pop();
        }
        else{
            // cout << xp << '\n';
            if(m < yp) break;
            ans++; m -= yp; used[xp] = 1; sp.pop();
        }
    }
    cout << ans << '\n';
    return 0;
}

// Written by xiezheyuan
```
