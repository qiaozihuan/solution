下文用「节点」代替题目中的「箱子」。

算方案数有点小困难，我们考虑算概率。

设节点 $i$ 有猫的概率为 $p_i$。

那么答案的方案数也就是 $p_n\cdot 2^{c_{\texttt?}}$，其中 $c_{\texttt?}$ 是未知是否有猫的节点数。

由于原图中每个节点都恰好有一条出边，所以这是一个内向基环树森林。那么显然不和 $n$ 连通的点都不用管。考虑剩下的这一棵内向基环树要怎么处理。

如果是一棵内向树，那这是简单的，我们可以直接模拟一下猫的移动情况，并更新每个节点有猫的概率。假如目前在节点 $i$，它连向的边是 $a_i$，那么
节点 $i$ 仍然有猫的概率被更新为 $p_i\cdot p_{a_i}$，而节点 $a_i$ 的概率就被更新为 $p_i+p_{a_i}-p_i\cdot p_{a_i}$。

但是我们现在多了一条边。我们可以直接枚举这条边两侧的节点是否有猫的情况，即枚举这两个点有猫的概率是 $1$ 还是 $0$，然后我们对应地更新即可。

```cpp
#include<bits/stdc++.h>
#define N 5005
#define ll long long
#define mod 1000000007
using namespace std;

struct dsuni{
    int fa[N];
    void init(int n){iota(fa+1,fa+n+1,1);}
    int find(int x){return x==fa[x]?x:fa[x]=find(fa[x]);}
    bool merge(int u,int v)
    {
        u=find(u);
        v=find(v);
        if(u==v) return 0;
        fa[v]=u;
        return 1;
    }
}dsu;
vector<int>vec;
string s;
int n,nxt[N];
ll p[N],ans;

void sol()
{
    cin>>n>>s;
    s=' '+s;
    ans=0;
    vec.clear();
    dsu.init(n);
    for(int i=1;i<=n;i++)
    {
        cin>>nxt[i];
        dsu.merge(i,nxt[i]);
    }
    for(int i=n;i;i--)
    {
        if(dsu.find(i)^dsu.find(n)) continue;
        vec.push_back(i);
    }
    dsu.init(n);
    int cyc;
    for(auto i:vec)
    {
        if(dsu.merge(i,nxt[i])) continue;
        cyc=i;
        break;
    }
    for(int i=0;i<2;i++)
    {
        for(int j=0;j<2;j++)
        {
            for(int k=1;k<=n;k++) p[k]=s[k]=='.'?0:s[k]=='C'?1:(mod+1>>1);
            ll s;
            for(int k=1;k<=n;k++)
            {
                if(k==cyc)
                {
                    s=((i?p[k]:mod+1-p[k])*(j?p[nxt[k]]:mod+1-p[nxt[k]]))%mod;
                    p[k]=i;
                    p[nxt[k]]=j;
                }
                ll x=p[k],y=p[nxt[k]];
                p[k]=x*y%mod;
                p[nxt[k]]=(x+y-p[k]+mod)%mod;
            }
            (ans+=s*p[n]%mod)%=mod;
        }
    }
    for(int i=1;i<=n;i++) (ans*=s[i]=='?'?2:1)%=mod;
    static int cas=0;
    cout<<"Case #"<<++cas<<": "<<ans<<'\n';
}

int main()
{
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int t;
    cin>>t;
    while(t--) sol();
    return 0;
}
```
