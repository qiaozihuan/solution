做题的时候总感觉自己想复杂了 QwQ。

---

考虑把 $0$ 当作箱子，把 $1$ 看作空位。称前半部分序列为 $a$，后半部分序列为 $b$。两个序列箱子的编号相互独立。设 $a$ 中原有 $la$ 个箱子，原逆序对数 $va$，$b$ 中原有 $lb$ 个箱子原逆序对数 $vb$，注意 $la,lb,va,vb$ 始终不变。

交换两个数字 $0$ 和 $1$ 的过程可以看作推箱子。对于一个序列，可以花费 $1$ 的代价使它的逆序对数增加或减少 $1$，因此考虑不同情况下两个序列逆序对的绝对差、加上走到当前情况的代价。对于第 $i$ 个箱子，假设其位于 $pos_i$，则无论怎么操作都需要保证 $pos_i-i$ 的序列不减。称第 $i$ 箱子的**权**为 $pos_i-i$。一个序列的逆序对数就是这个序列里所有箱子的权之和，权相同的箱子一定相邻，不同的箱子一定不相邻。令 $f_i$ 为 $a$ 中原有权 $i$ 箱子的个数，$g_i$ 为 $b$ 中原有权 $i$ 箱子的个数。$f,g$ 也始终不变。

先考虑把 $a$ 中的箱子往 $b$ 推。下文的 $p$ 用于指代 $a$ 中箱子的位置，即 $pos$ 在 $a$ 中的部分。

先考虑只推一个箱子推到 $b$ 的最前端。这个箱子一定是 $a$ 中最后一个箱子，把它推到 $b$ 的 $1$ 位置的代价为 $n-p_{la} + 1$，另外要把 $b$ 中所有权为 $0$ 的箱子向后推一次，由于 $b$ 多了一个箱子，所有箱子的编号都增加了 $1$，原权为 $0$ 的箱子后移了一格。所以 $b$ 中原来权非 $0$ 的箱子的权都减去了 $1$，权为 $0$ 的箱子权不变。操作完成后 $a$ 的逆序对数为 $va-(p_{la}-la)$，$b$ 的逆序对数为 $vb - (lb-g_0)$，总代价就是 $n-p_{la} + 1 + g_0 + |va-p_{la}+la- vb + lb-g_0|$。

接着上面的情况，考虑再推一个箱子到 $b$ 的最前端，即上一个被推过去箱子变为 $b$ 的第二个。此时发现有 $g_0+g_1+1$ 个箱子现在也要右移，$a$ 的逆序对减少了 $p_{la-1} - la + 1$，$b$ 的逆序对减少了 $lb - g_0 - g_1$，额外又要做 $g_0+g_1+1+(n-p_{la-1}+1)$ 次操作以达到当前局面。令 $sum$ 为**当前**局面 $a$ 的逆序对，$tmp$ 为**当前**局面 $b$ 的逆序对，初始值分别为 $va,vb$，则如果向 $b$ 中放入 $i$ 个箱子，则 $sum$ 会减小 $p_{la-i+1} - (la-i+1)$，$tmp$ 会减少 $\displaystyle \sum_{j=i}^{lb} g_i$，当前步**额外**产生的代价是 $\displaystyle(n-p_{la-i+1} + 1)+(\sum_{j=0}^{i-1} g_i) + (i-1)$。**当前**代价需要对**额外**代价做累加。

现在该考虑 $b$ 中的箱子往 $a$ 推了。下文的 $q$ 用于指代 $b$ 中箱子的位置，即 $pos$ 在 $b$ 中的部分。

设 $b$ 中有 $i$ 个箱子要向左推到 $a$，定义 $c$ 为 $n-la-i+1$，其是 $i$ 的因变量，则 $a$ 中所有箱子的权必须**小于** $c$。下面考虑从推 $i-1$ 个箱子的情况变为推 $i$ 个箱子的情况。

令 $sum$ 为**当前**局面 $a$ 的逆序对，$tmp$ 为**当前**局面 $b$ 的逆序对，初始值分别为 $va,vb$。推第 $i$ 个箱子时，**额外**产生的代价是 $q_i + i-1+\displaystyle \sum^{n-la}_{j = c}f_j$，**当前**代价需要对**额外**代价做累加。$sum$ 会牺牲 $i-1+\displaystyle \sum^{n-la}_{j = c}f_j$ 个逆序对，但是会多 $n-la-i$ 个逆序对，$b$ 会多 $lb-i$ 个逆序对，但是会牺牲 $q_i-1$ 个逆序对。

码风偏难懂，不喜见谅。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 100010
#define INF 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
int n,a[N],b[N],la,lb,ca,cb,f[N],g[N];
ll va,vb,ans;

// 主函数
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n;
    for(int i = 1;i <= n;++i){
        int tmp;cin >> tmp;
        if(tmp == 0){
            a[++la] = i,va += i-la;
            a[la] -= la,++f[a[la]];
        }
    }
    for(int i = 1;i <= n;++i){
        int tmp;cin >> tmp;
        if(tmp == 0){
            b[++lb] = i,vb += i-lb;
            b[lb] -= lb,++g[b[lb]];
        }
    }
    ca = n-la,cb = n-lb,ans = abs(vb-va);
    ll sum = va,pre = 0,tal = lb,tmp = vb;
    // 把 a 中的 0 给 b
    for(int i = la;i >= 1;--i){
        if(la-i+1 + lb > n)break;
        tal -= g[la-i];tmp -= tal;
        pre += (n-a[i]-i+1) + (lb-tal)+la-i;
        sum -= a[i];
        ans = min(ans,abs(sum-tmp)+pre);
    }
    // 把 b 中的 0 给 a
    tmp = vb,pre = 0,tal = 0,sum = va;
    for(int i = 1;i <= lb;++i){
        if(la + i > n)break;
        tmp += lb-i,tmp -= b[i]+i-1;
        tal += f[ca-i+1];
        pre += b[i]+i+tal+i-1;
        sum -= tal + (i-1);sum += (n-la-i);
        ans = min(ans,abs(sum-tmp)+pre);
    }
    cout << ans;
    return 0;
}
```
