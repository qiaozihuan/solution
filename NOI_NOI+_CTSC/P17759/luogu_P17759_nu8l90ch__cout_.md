审核题解，管理员辛苦了。

我们先考虑暴力 dp。

设 $dp_i$ 表示选到前 $i$ 个点所分的方案数，我们直接枚举 $j$ 钦定 $i\sim j$ 为一段，暴力转移即可。

我们考虑怎么优化，这个 $\gcd=1$ 看上去就很难受的样子，这里介绍一个新的转化 $\gcd$ 的方式。

不会莫反的自己看一下，这里只需要了解定义与求法即可，后面的反演部分不会没关系。

我们获得了一个式子为
$$
[\gcd(i,j)=1]=\sum \mu(d)[d\mid i][d\mid j],
$$
简单证明一下就是如果不互质的话正负 $\mu$ 值就会抵消，所以只有在互质时等于 $1$。

获得了这个我们再看一看式子

之后的 $d$ 都是大于一的，因为要容斥一下，然后 $\mu(1)=1$ 就直接消了，就不用加一了。

$$
dp_i=\sum_{j=last_i+1}^{i} f_{i-1}\times \sum \mu(d)[d\mid \max][d\mid \min].
$$

我们改变枚举顺序，先枚举 $d$，变为
$$
\sum \mu(d)[d\mid \max][d\mid \min]\times \sum_{j=last_i+1}^{i} f_{i-1}.
$$

然后考虑我们新加入一个值，会改变一个后缀的最大值以及最小值，这个可以维护两个单调栈分别维护最大值与最小值，由于有 $last$ 的限制，我们维护一个单调队列，令其可以将右端点小的块都弹掉。

我们考虑更新的时候。

1. 前面删除右端点较小的，一段一段考虑比较麻烦，可以直接暴力扫（反正也均摊），然后每次将贡献扣出去。
2. 弹栈顶，我们枚举所有 $d$，扣掉原答案，计算一下新答案。

现在我们有两个问题，一是枚举所有 $d$ 会超时，另一个是怎么快速计算出原答案与新答案。

第一个问题是好解决的，我们考虑 $\mu=0$ 的点对答案没有任何贡献，而 $\mu$ 有值的方案每个数最多有 64 个（每个数最多有 6 个互不相同的质因子），均摊下来就是 $64\times n$ 级别的。

第二个问题怎么办呢，我们对于每一个值域开一颗动态开点线段树（对于 $\max$ 与 $\min$ 的栈分别开），每次我们弹出一个值（这里以弹出 $\max$ 举例，弹 $\min$ 同理），我们就在 $mn$ 的线段树上查一下两个区间的交集，扣出贡献更新即可。

如果用离散化的话空间会少一个 $\log$ 但是不知道为什么，就是卡不过去。

这里介绍一种教练创造的 `tr`，我们称其为 whs tree，不过这是我的题解，我当然要叫其为 lyc tree。

那么我们考虑这个树的构造是什么样的。

我们可以理解为这棵树是根据栈的大小动态调整的线段树，且根据修改的区间大小动态扩充（比如区间修改最深就到第三层，我就坚决不建第四层）。

我们考虑一些不同的操作。

1. 栈顶加值，我们将其直接挂上，我们一直跳左链（如果走到左儿子就不更新了，因为右儿子可能是垃圾值）。
2. 弹栈顶，我们直接删除就行，为什么不用更新我们一会查询再解决这个问题。
3. 查询 $1\sim x$ 与给的区间的交集，我们用类似线段树二分的思想，这里直接看代码吧，不然不好解释。

```cpp
int query(int l,int r,int x,int p)
{
    int d=tree.size();
    if(d==0 || x<tree[0].l|| l>=d || tree[l].l>x)//查询区间不合法
        return 0;
    if(x>=tree[tree.size()-1].r)//区间过大
        return sum.back();
    if(r-l==1)//查到叶子单独处理
    {
        int res=min(x,tree[l].r);
        return (dp[res]-dp[tree[l].l-1]+mod)%mod;
    }
    int mid=(l+r)>>1;
    if(mid<=d && tree[mid-1].r<=x)//向右走，注意这里只会用到dis[p<<1]，也就是左儿子，所以我们的思路是完全正确的，右儿子被删了也没事，所以根本不需要重新更新，而如果上面的判断保证了左儿子仍存在所以在删除时可以不用重新更新
        return (dis[p<<1]+query(mid,r,x,p<<1|1))%mod;
    return query(l,mid,x,p<<1);//向左儿子走
}
```

所以这使我们删除变得十分简单。

然后用这棵树代替线段树即可。

空间复杂度也减少 $\log$ 且时空间常数更小，可以通过，只是真的很难写啊。

```cpp
#include <bits/stdc++.h>
#define N 200005
using namespace std;
const int mod=998244353;
struct node
{
    int l,r,w;
};
int dp[N];
struct whs
{
    int sz;
    vector <node> tree;
    vector <int> dis;
    vector <int> sum;
    whs()
    {
        sz=1;
    }
    void build()
    {
        if(dis.empty())
            sz=1;
        else
            sz*=2;
        dis.resize(sz*2);
        for(int i=0;i<tree.size();i++)
            dis[sz+i]=tree[i].w;
        for(int p=sz-1;p>=1;p--)
            dis[p]=(dis[p<<1]+dis[p<<1|1])%mod;
        sum.clear();
        for(int i=0;i<tree.size();i++)
        {
            int last=0;
            if(!sum.empty())
                last=sum.back();
            sum.push_back((last+tree[i].w)%mod);
        }
    }
    void update(int l,int r,int w)
    {
        if(dis.empty() || tree.size()==sz)
            build();
        int p=sz+tree.size();
        tree.push_back({l,r,w});
        int last=0;
        if(!sum.empty())
            last=sum.back();
        sum.push_back((last+w)%mod);
        dis[p]=w;
        while(p&1)
        {
            dis[p>>1]=(dis[p-1]+dis[p])%mod;
            p>>=1;
        }
    }
    void del()
    {
        tree.pop_back();
        sum.pop_back();
    }
    int query(int l,int r,int x,int p)
    {
        int d=tree.size();
        if(d==0 || x<tree[0].l|| l>=d || tree[l].l>x)
            return 0;
        if(x>=tree[tree.size()-1].r)
            return sum.back();
        if(r-l==1)
        {
            int res=min(x,tree[l].r);
            return (dp[res]-dp[tree[l].l-1]+mod)%mod;
        }
        int mid=(l+r)>>1;
        if(mid<=d && tree[mid-1].r<=x)
            return (dis[p<<1]+query(mid,r,x,p<<1|1))%mod;
        return query(l,mid,x,p<<1);
    }
};
whs tr[N][2];
int mu[N],ans=0;
void updatee(int d,int s,int l,int r,bool op)
{
    if(l>r)
        return;
    if(tr[d][s^1].tree.empty()||r<tr[d][s^1].tree[0].l||l>tr[d][s^1].tree[tr[d][s^1].tree.size()-1].r)
        return;
    int dis=(tr[d][s^1].query(0,tr[d][s^1].sz,r,1)-tr[d][s^1].query(0,tr[d][s^1].sz,l-1,1)+mod)%mod;
    if(op==(mu[d]==-1))
        ans=(ans+dis)%mod;
    else
        ans=(ans-dis+mod)%mod;
}
int a[N],last[N],vis[N],pr[N],pos[2],tp[2];
struct edge
{
    int l,val;
};
edge st[2][N];
vector <int> mp[N];
signed main()
{
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    int n,k,tot=0;
    cin>>n>>k;
    for(int i=1;i<=n;i++)
    {
        cin>>a[i];
        if(a[i]==1)
        {
            cout<<0;
            return 0;
        }
    }
    for(int i=1;i<=k;i++)
    {
        int u,v;
        cin>>u>>v;
        last[v]=max(last[v],u);
    }
    for(int i=1;i<=n;i++)
        last[i]=max(last[i],last[i-1]);
    dp[1]=1;
    mu[1]=1;
    for(int i=2;i<=200000;i++)
    {
        if(!vis[i])
        {
            vis[i]=i;
            mu[i]=-1;
            pr[++tot]=i;
        }
        for(int j=1;j<=tot;j++)
        {
            if(pr[j]>200000/i)
                break;
            vis[i*pr[j]]=pr[j];
            if(i%pr[j]==0)
                break;
            mu[i*pr[j]]=-mu[i];
        }
    }
    for(int i=1;i<=n;i++)
    {
        int x=a[i],y=x;
        if(!mp[y].empty())
            continue;
        mp[y].push_back(1);
        while(x>1)
        {
            int p=vis[x],len=mp[y].size();
            for(int j=0;j<len;j++)
                mp[y].push_back(mp[y][j]*p);
            while(x%p==0)
                x/=p;
        }
        mp[y][0]=mp[y][mp[y].size()-1];
        mp[y].pop_back();
    }
    for(int i=1;i<=n;i++)
    {
        for(int o=0;o<=1;o++)
            pos[o]=min(pos[o],tp[o]);
        for(int j=last[i-1]+1;j<=last[i];j++)
        {
            for(int o=0;o<=1;o++)
            {
                while(pos[o]+1<=tp[o] && st[o][pos[o]+1].l<=j)
                    pos[o]++;
            }
            int mx=st[0][pos[0]].val;
            int mn=st[1][pos[1]].val;
            if(__gcd(mx,mn)>1)
                ans=(ans-(dp[j]-dp[j-1]+mod)%mod+mod)%mod;
        }
        int p=last[i]+1;
        for(int o=0;o<=1;o++)
        {
            int l=i;
            while(tp[o] && ((o==0 && st[o][tp[o]].val<=a[i]) || (o==1 && st[o][tp[o]].val>=a[i])))
            {
                edge res=st[o][tp[o]];
                tp[o]--;
                for(int g=0;g<mp[res.val].size();g++)
                {
                    int d=mp[res.val][g];
                    updatee(d,o,max(res.l,p),l-1,0);
                    tr[d][o].del();
                }
                l=res.l;
            }
            int w=(dp[i]-dp[l-1]+mod)%mod;
            for(int g=0;g<mp[a[i]].size();g++)
            {
                int d=mp[a[i]][g];
                updatee(d,o,max(l,p),i,1);
                tr[d][o].update(l,i,w);
            }
            st[o][++tp[o]]={l,a[i]};
        }
        dp[i+1]=(dp[i]+ans)%mod;
    }
    cout<<ans%mod<<"\n";
}
```
