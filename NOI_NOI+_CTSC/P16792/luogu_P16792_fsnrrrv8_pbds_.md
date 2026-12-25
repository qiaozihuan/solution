首先显然这个博弈可以用 SG 函数来刻画，然后显然一个数的 SG 值是固定的，这意味着我们只要计算出每个数的 SG 值剩下的套经典结论（多个游戏的 SG 值等于每个单独游戏的 SG 值的异或）即可。

怎么求每个数的 SG 值呢？直接暴力求是 $O(V^2)$ 的，达到了 $4.5\times10^{10}$（因为显然有一半常数），肯定不行。考虑拆贡献，和 $n$ 不互质的数一定和 $n$ 有一个共同的质因数 $p$，枚举这个 $p$，然后只需要实时维护每个质数的小于 $n$ 的倍数的 SG 值的集合即可，可以直接用手写 bitset 维护。时间复杂度 $O(\frac{n^2\log\log n}{w})$，很难通过，并且即使能过，空间也不允许（本题内存限制只有 512MB，可不像追忆那样给了 2GB）。

然后有一些优化：
- 大于 $1.5\times10^5$ 的质数没用（只有一个倍数是本身），可以删了。
- 对于 $k\ge1$，偶数 $2k$ 的 SG 值是 $k-1$，奇数 $2k+1$ 的 SG 值不超过 $k-1$（$1$ 是例外，因为 $1$ 和任何数都互质，在考虑范围之外）。
  :::info[证明]
  使用数学归纳法。首先 $2$ 的 SG 值是 $0$，$3$ 的 SG 值是 $0$，规律成立。假设对于小于 $2k$ 的数都成立，则小于 $2k$ 的数的 SG 值不超过 $k-2$，因此 $2k$ 的 SG 值不超过 $k-1$。又因为 $2k$ 和所有小于 $2k$ 的偶数都不互质，且 $2,4,6,\ldots,2k-2$ 的 SG 值分别为 $0,1,2,\ldots,k-2$，因此 $2k$ 的 SG 值至少是 $\operatorname{mex}(0,1,2,\ldots,k-2)=k-1$，所以 $2k$ 的 SG 值就是 $k-1$。考虑 $2k+1$，小于 $2k+1$ 的数中，只有 $2k$ 的 SG 值大于等于 $k-1$，而 $2k$ 又和 $2k+1$ 互质，所以 $2k+1$ 的 SG 值不可能取到 $k$，只能小于等于 $k-1$。
  :::
  这意味着每个数的 SG 值最多是本身的一半，因此 bitset 只用开到 $1.5\times10^5$，可以省一半内存。而且偶数可以直接判掉，不需要再去求一遍 SG 值，减少一半常数。
- 大于 $10^5$ 的质数也都没用（最多有两个倍数，一个是本身，一个是偶数），可以删了。
- bitset 进行或操作的时候，直接操作到目前最大的 SG 值即可，没必要操作到 $1.5\times10^5$ 的上限。

此时时间复杂度大约带个 $\frac{1}{4}$（我也不太会算）的常数，可以通过。总内存 $1.5\times10^5\times\pi(10^5)\times\frac{1}{8}\approx172\text{MB}$，随便开。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ull=unsigned long long;
int Lim;
struct BitSet{
    ull a[2347];
    BitSet(){for(int i=0;(i<<6)<=Lim;i++)a[i]=0;}
    void Set(int x){a[x>>6]|=(1ull<<(x&63));}
    void Or(const BitSet&o){for(int i=0;(i<<6)<=Lim;i++)a[i]|=o.a[i];}
    int Get(){for(int i=0;;i++){if(a[i]!=(ull)(-1))return (i<<6)+__builtin_ctzll(~a[i]);}}
}b[9595];
int sg[300005];
vector<int>c[300005];
int cnt;
void init(){
    Lim=1;
    for(int i=2;i<=300000;i++){
        if(!c[i].size()){
            if(i>100000)continue;
            b[cnt].Set(0);
            for(int j=2*i;j<=300000;j+=i)c[j].push_back(cnt);
            cnt++;
        }
        else{
            if(i&1){
                BitSet a;
                for(auto v:c[i])if(v<=100000)a.Or(b[v]);
                sg[i]=a.Get();
            }
            else sg[i]=(i>>1)-1;
            for(auto v:c[i])b[v].Set(sg[i]);
        }
        Lim=max(Lim,sg[i]+1);
    }
}
int main(){
    init();
    ios::sync_with_stdio(0);cin.tie(0);
    int T;
    cin>>T;
    while(T--){
        int n;
        cin>>n;
        int ans=0;
        for(int i=1;i<=n;i++){
            int x;
            cin>>x;
            ans^=sg[x];
        }
        puts(ans?"Yes":"No");
    }
}
```
