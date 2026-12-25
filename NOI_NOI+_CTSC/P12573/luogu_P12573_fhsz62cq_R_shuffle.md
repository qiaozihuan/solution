首先拜谢队长[Purslane](https://www.luogu.com.cn/user/120947)推题并贡献题解。

-----------

考虑暴力，就是一个一个数代入，可以做到 $O(2^mn)$ 回答单次查询。

考虑优化暴力，不难想到把每个数插入到 Trie 里面，然后就可以直接考虑 Trie 的每一层，这个用树形 dp 是容易求解的，复杂度最坏为 $O(2^mn)$ 单次查询，但是考虑到 Trie 可以插入、删除，所以不难用莫队来维护所有询问，做到 $O(2^mn\sqrt n)$ 的复杂度。但是显然我们可以在插入删除的时候顺便改变 dp 数组，所以这样就是 $O(nm\sqrt n)$ 的。其实也可以认为是比较经典的 $O(n\sqrt n\log V)$，只能跑几万的数据。

考虑优化，不难发现 dp 实际上是选取从根开始到叶子的一条链，把链上所有没有兄弟的节点的贡献加上。所以不妨考虑每个数的每一位的最近的兄弟在哪，不妨设左边最近的是 $l_i$，右边最近的是 $r_i$，显然如果区间 $[l,r]$ 满足 $l_i< l\leq r<r_i$，那么这一位就有贡献。由于对于每一个数，每一位都对应一个最大的区间，所以对于这个数，不同的情况只会有 $m^2$ 种，而这个本身就是经典的二维数点问题，所以复杂度为 $O(q\log n+nm^2\log n)$。

由于此处修改和查询的复杂度相同，但是修改和查询的次数不对等，考虑用分块平衡一下复杂度，做到 $O(q\sqrt n+nm^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
inline long long read()
{
    long long re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int N=1e5+5,B=400;
int n,m,q,bl[N];
long long a[N],maxn[N],mtag[N],ans[N*5];
vector<pair<int,long long> >vl[N],vr[N],smx[N];
int tot=1,t[N*55][2],vis[N*55];
int L[N][55],R[N][55];
void insert(long long x)
{
    int pos=1;
    for(int i=m-1;~i;i--)
    {
        bool val=(x>>i)&1;
        if(!t[pos][val]) t[pos][val]=++tot;
        pos=t[pos][val];
    }
}
void get_l(long long x,int num)
{
    int pos=1;
    for(int i=m-1;~i;i--)
    {
        bool val=(x>>i)&1;
        if(!t[pos][val^1]||!vis[t[pos][val^1]]) L[num][i]=0;
        else L[num][i]=vis[t[pos][val^1]];
        vis[pos]=num;
        pos=t[pos][val];
    }
    vis[pos]=num;
}
void get_r(long long x,int num)
{
    int pos=1;
    for(int i=m-1;~i;i--)
    {
        bool val=(x>>i)&1;
        if(!t[pos][val^1]||!vis[t[pos][val^1]]) R[num][i]=n+1;
        else R[num][i]=vis[t[pos][val^1]];
        vis[pos]=num;
        pos=t[pos][val];
    }
    vis[pos]=num;
}
void modify(int pos,long long val)
{
    maxn[pos]=max(maxn[pos],val);
    mtag[bl[pos]]=max(mtag[bl[pos]],val);
}
long long query(int l)
{
    long long ans=0;
    for(int i=1;i<bl[l];i++) ans=max(ans,mtag[i]);
    for(int i=l;bl[i]==bl[l];i--) ans=max(ans,maxn[i]);
    return ans;
}
signed main(){
#if __MY_TEST__
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    n=read(),q=read(),m=read();
    for(int i=1;i<=n;i++) insert(a[i]=read());
    for(int i=1;i<=n;i++) get_l(a[i],i);
    memset(vis,0,sizeof vis);
    for(int i=n;i>=1;i--) get_r(a[i],i);
    for(int i=1;i<=n;i++)
    {
        vector<pair<int,int> >vecl,vecr;
        for(int j=0;j<m;j++) vecl.emplace_back(L[i][j],j);
        sort(vecl.begin(),vecl.end(),greater<>());
        int pos=0;
        long long val=0;
        while(pos<vecl.size())
        {
            int p=vecl[pos].first;
            if(p==0) break;
            vl[i].emplace_back(p,val);
            while(pos<vecl.size()&&vecl[pos].first==p) val|=1ll<<vecl[pos].second,pos++;
        }
        vl[i].emplace_back(0,val);
        for(int j=0;j<m;j++) vecr.emplace_back(R[i][j],j);
        sort(vecr.begin(),vecr.end());
        pos=0,val=0;
        while(pos<vecr.size())
        {
            int p=vecr[pos].first;
            if(p==n+1) break;
            vr[p-1].emplace_back(i,val);
            while(pos<vecr.size()&&vecr[pos].first==p) val|=1ll<<vecr[pos].second,pos++;
        }
        vr[n].emplace_back(i,val);
    }
    for(int l=1,r,tot=1;l<=n;l=r+1,tot++)
    {
        r=min(l+B-1,n);
        for(int j=l;j<=r;j++) bl[j]=tot;
    }
    for(int i=1;i<=q;i++)
    {
        int l=read(),r=read();
        smx[r].emplace_back(l,i);
    }
    for(int i=n;i>=1;i--)
    {
        for(auto xr:vr[i]) for(auto xl:vl[xr.first])
        {
            xl.second|=xr.second,xl.second^=(1ll<<m)-1;
            modify(xl.first+1,xl.second);
        }
        for(auto x:smx[i]) ans[x.second]=query(x.first);
    }
    for(int i=1;i<=q;i++) cout<<ans[i]<<'\n';
}
```
