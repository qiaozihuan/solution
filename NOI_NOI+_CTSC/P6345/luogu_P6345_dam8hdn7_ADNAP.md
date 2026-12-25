显然，答案可以由各处雨滴高度和柱子总高度作差得到。

我们找到最高的一个柱子，观察发现其两边的雨滴高度是由中间向两边单调不增的。更具体地，左边的雨滴高度是前缀最大值，右边的雨滴高度是后缀最大值。

由于柱子总高度固定，所以两种答案相同的方案为两种雨滴高度和相同的方案。

于是我们可以将以最高柱子为 $mid$，归并左右两边的雨滴高度。这样，我们可以证明，任何一种合法的答案，都可以由一种以最高柱子在最后面的方案贡献得到。

考虑从小到大摆放柱子，那么对于一个柱子 $i$，它可以不作为前缀最大值，放入集合 $S$；也可以作为前缀最大值，并从 $S$ 中选择一个子集 $T \subseteq S$，插入到主子 $i$ 后面，并以 $h_i$ 的高度前缀最大值做出贡献，贡献为 $h_i \times (|T|+1)$，然后将 $T$ 从 $S$ 中刨去，设为 $S-T$。

可以看到，我们在计算贡献的时候，并不关心 $T$ 中元素，只关心 $T$ 的大小。

这样我们就可以dp了，记 $f(i,j,k)$ 表示插入完第 $i$ 小的柱子，集合 $S$ 的大小为 $j$，雨滴高度和为 $k$ 是否合法。转移贡献到 $\forall t \le j,f(i+1,j-t,k+h_i) \times (t+1)$，这样的时间复杂度为 $O(n^3 max h_i)$，类似完全背包。

由于dp状态表示是否合法，是一个 $01$ 的dp，我们可以用 $bitset$ 进行优化，时间复杂度变成 $O(\frac{n^3  \max h_i}{w})$。

另外，注意到 $h_i$ 的值域很小，我们并不需要把 $h_i$ 全部枚举一遍，枚举值域即可。最后时间复杂度可以达到 $O(\frac{n^2 \max^2h_i}{w})$。
```
#include <bits/stdc++.h>
using namespace std;
typedef int ll;
const ll N=5e2+1e1,D=55;
bitset<N*D>bit,res;
ll n;
ll h[N];
ll cnt[D];
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(ll i=1;i<=n;i++)cin>>h[i];
    sort(h+1,h+n+1);
    bit[0]=1;
    for(ll i=1;i<n;i++)cnt[h[i]]++;
    ll mx=h[n-1];
    for(ll i=1;i<n;i++)
    {
        if(h[i]==h[n-1])continue;
        res.reset(0);
        for(ll j=h[i]+1;j<=mx;j++)
            if(cnt[j])res|=bit<<(j-h[i]);
        bit|=res;
    }
    for(ll i=0;i<=n*50;i++)
        if(bit[i])
            cout<<i<<" ";
}
```
