应该是退役前的最后一篇题解了吧。

## 简要题意

对于长度为 $n$ 的排列 $p$，对其构建大根笛卡尔树后断掉每个节点与右儿子的连边形成森林 $T(p)$，求有多少个排列 $p$，满足指定节点 $x,y$ 属于同一连通分量。

## 思路

当 $x=y$ 时答案显然为 $n!$，下面考虑 $x<y$ 的情况。 

注意到基本性质：每个连通分量构成一条左链，节点 $x,y$ 从属于同一连通分量当且仅当它们位于同一条左链，那么在原排列中 $x,y$ 应当享有相同的左侧第一个最大元素，此时可分为下面两种情况：

若 $x,y$ 均为前缀最大值，考虑前 $y$ 个元素的随机排列，最大值位于位置 $y$ 的概率为 $\frac{1}{y}$，前 $x$ 个元素的随机排列，最大值位于位置 $x$ 的概率为 $\frac{1}{x}$，对应总排列数 $\frac{n!}{x \cdot y}$。

否则，令位置 $i$ 上的数同时是 $x,y$ 左侧第一个比其大的数，考虑区间 $[i,y]$ 上的随机排列，位置 $i$ 为 $[i,y]$ 上最大值的概率为 $\frac{1}{y-i+1}$，剩余 $y-i$ 个位置中，位置 $y$ 为最大值的概率为 $\frac{1}{y-i}$，在区间 $[i+1,x]$ 中，位置 $x$ 为最大值的概率为 $\frac{1}{x-i}$，对应总排列数 $\frac{n!}{(x-i)(y-i)(y-i+1)}$。

综上，总排列数应为：

$$n!\Bigg[\frac{1}{x \cdot y}+\sum_{i=1}^{x-1}\frac{1}{(x-i)(y-i)(y-i+1)}\Bigg]$$

考虑计算时的优化：

$$n!\Bigg[\frac{1}{x \cdot y}+\sum_{i=1}^{x-1}\frac{1}{(x-i)(y-i)(y-i+1)}\Bigg]$$

$$=n!\Bigg[\frac{1}{x \cdot y}+\sum_{i=1}^{x-1}\bigg[\frac{\frac{1}{(y-x)(y-x+1)}}{x-i}+\frac{-\frac{1}{y-x}}{y-i}+\frac{\frac{1}{y-x+1}}{y-i+1}\bigg]\Bigg]$$

$$=n!\Bigg[\frac{1}{x \cdot y}+\frac{1}{(y-x)(y-x+1)} \cdot \sum_{i=1}^{x-1}\frac{1}{x-i}-\frac{1}{y-x} \cdot \sum_{i=1}^{x-1}\frac{1}{y-i}+\frac{1}{y-x+1} \cdot \sum_{i=1}^{x-1}\frac{1}{y-i+1}\Bigg]$$

$$=n!\Bigg[\frac{1}{x \cdot y}+\frac{1}{(y-x)(y-x+1)} \cdot H(x-1)-\frac{1}{y-x} \cdot \bigg[H(y-1)-H(y-x)\bigg]+\frac{1}{y-x+1} \cdot \bigg[H(y)-H(y-x+1)\bigg]\Bigg]$$

其中 $$H(k)=\sum\limits_{i=1}^{k}$$ 为第 $k$ 个调和级数，需要预处理逆元的前缀和。

时间复杂度 $\mathcal O(n+T)$。

## Code

```c++
#include<iostream>
#define IOS ios::sync_with_stdio(false),cin.tie(0),cout.tie(0)
using namespace std;
const int N=5e6+5;
int T,MOD,n,x,y,fac[N],inv_num[N],pre[N];
void Init(int n)
{
    fac[0]=1;
    for(int i=1;i<=n;i++)
        fac[i]=1ll*fac[i-1]*i%MOD;
    inv_num[1]=1;
    for(int i=2;i<=n;i++)
        inv_num[i]=1ll*(MOD-MOD/i)*inv_num[MOD%i]%MOD;
    for(int i=1;i<=n;i++)
        pre[i]=(pre[i-1]+inv_num[i])%MOD;
}
int main()
{
    IOS;
    cin>>T>>MOD;
    Init(N-1);
    while(T--)
    {
        cin>>n>>x>>y;
        if(x==y)
        {
            cout<<fac[n]<<'\n';
            continue;
        }
        if(x>y) swap(x,y);
        int tmp1=1ll*inv_num[x]*inv_num[y]%MOD;
        int tmp2=1ll*inv_num[y-x]*inv_num[y-x+1]%MOD*pre[x-1]%MOD;
        int tmp3=1ll*(MOD-inv_num[y-x])%MOD*(((pre[y-1]-pre[y-x]+MOD)%MOD)%MOD)%MOD;
        int tmp4=1ll*inv_num[y-x+1]*((pre[y]-pre[y-x+1]+MOD)%MOD)%MOD;
        cout<<1ll*fac[n]*((((1ll*tmp1+tmp2)%MOD+tmp3)%MOD+tmp4)%MOD)%MOD<<'\n';
    }
    return 0;
}
```

“待到缘分耗尽，关系断裂，我们还会在一起吗？”

“连续梦到一个人三次，这个人就在渐渐忘掉你。”
