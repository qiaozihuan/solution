## P3552 [POI2013] SPA-Walk
[P3552](https://www.luogu.com.cn/problem/P3552 "P3552")
现在只考虑 $n$，在 $n$ 等于 $1$ 时是一条线，$n$ 变成 $2$，向外拓展一维，$n$ 每增加一维，就在当前基础上向外拓展一维（拓展前增加的位上的数字是 $0$，拓展出来增加位为一的所有数并且向原来的数连边，整体构造方法：拓展、平移、连边），所以我们可以把每一个数当作一个点，向它所能直接到达的点（只有一位不同的数）连边，得到了一个**超立方体**，下面是 $n$ 等于 $4$ 的示意图：

![](https://cdn.luogu.com.cn/upload/image_hosting/26t17lps.png)

现在描述几个性质：
1. 将 $n$ 维超立方体分成两部分，则连接两部分的边数不少于最少的那部分的点数。$\left\vert E_{middle}\right\vert \geqslant \min(\left\vert v_1\right\vert,\left\vert v_2\right\vert)$。
1. 去掉$n$维超立方体中任意$k$个点，剩下的点最多形成一个点数大于$nk+1$的连通块。$\sum_{V_i\in V-V_k}[\left\vert V_i\right\vert>nk]\leqslant 1$。

现在证明上述的性质：
1. 对于第一个性质，设一条边连接点 $x$ 和点 $y$，经过这条边只改变了一位，对于这一位，由 $x$ 拓展的部分和 $x$ 相同，由 $y$ 拓展的部分和 $y$ 相同，剩余的位可以自由组合，所以经过这条边二进制从前向后更改一共有 $2^{n-1}$ 种数，设两个不交集合为 $S,T$ 两个集合的点能互相到达的路径条数为 $\left\vert S\right\vert(2^n-\left\vert S\right\vert)$，$\left\vert S\right\vert\leqslant 2^{n-1}$，所以两个集合中间连接的边数 $\leqslant\frac{\left\vert S\right\vert(2^n-\left\vert S\right\vert)}{2^{n-1}}\leqslant\frac{\left\vert S\right\vert2^{n-1}}{2^{n-1}}=\left\vert S\right\vert$。
1. 对于第二个性质，可以假设有两个部分点数大于 $nk$，把大于 $nk$ 的部分拿出来，则连接两部分的边至少有 $nk+1$ 条，删除 $k$ 个点只能删除 $nk$ 条边，无法把两部分分开，所以不会出现大于一个的连通块点数大于 $nk+1$。

利用这两个性质就可以进行 $bfs$ 搜索，分别从给定两个点出发，向外搜索$nk+1$个点，如果给定两点在同一个小连通块中，可以直接搜索到，如果搜索完任意给定点所在的连通块找不到另一个给定点，则不能到达，否则给定两个点都在大连通块中，可以到达。（由于这道题的数据实在太大gp_hash_table寄了，需要手写哈希表）。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
ll n,k,s,t;
const int maxn=1e6+10;
ll a[maxn];
queue<ll> q;
char tmp[70];
ll trans(char *str)
{
    ll res=0;
    int len=strlen(str);
	ll k=1;
    for(int i=len-1;i>=0;i--)
    {
        if(str[i]=='1')res+=k;
        k<<=1;
    }
    return res;
}
const int mod=1234577,maxk=5e6+10;
#define LL ll
struct Hash_Map
{
    int nxt[maxk],cnt[maxk],head[mod+100],tot;
    ll val[maxk];
    void clear()
    {
    	memset(head,0,sizeof(head));
    	memset(cnt,0,sizeof(cnt));
    	memset(nxt,0,sizeof(nxt));
    	memset(val,0,sizeof(val));tot=0;
	}
    void add(int u,LL v)
    {
        tot++;
        val[tot]=v,nxt[tot]=head[u];cnt[tot]=1;
        head[u]=tot;
    }
    int Hash(LL x)
    {
        return x%mod;
    }
    void ins(LL x)
    {
        int u=Hash(x);
        for(int i=head[u];i;i=nxt[i])
        {
            if(val[i]==x)
            {
                cnt[i]++;
                return;
            }
        }
        add(u,x);
    }
    bool find(LL x)
    {
        int u=Hash(x);
        for(int i=head[u];i;i=nxt[i])
        {
            if(val[i]==x)return true;
        }
        return false;
    }
};	
Hash_Map hh;
int bfs(ll x,ll y)
{
	int cnt=0;
	if(x==y) return 1;
	hh.clear();
	for(int i=1;i<=k;i++)
	{
		hh.ins(a[i]);
	}
	while(!q.empty()) q.pop();
	q.push(x);cnt++;
	hh.ins(x);
	while(!q.empty())
	{
		ll u=q.front(); q.pop();
		for(int i=0;i<n;i++)
		{
			ll v=(u^(1ll<<i));
			if(v==y)return 1;
			if(hh.find(v))continue;
			cnt++;
			if(cnt>1ll*n*k) return 1;
			q.push(v);
			hh.ins(v);
		}
	}
	return 0;
}
int main()
{
	scanf("%lld%lld",&n,&k);
	scanf("%s",tmp);s=trans(tmp);
	scanf("%s",tmp);t=trans(tmp);
	for(int i=1;i<=k;i++)
	{
		scanf("%s",tmp); a[i]=trans(tmp);
	}
	int res=bfs(s,t);
	if(!res) {cout<<"NIE";return 0;}
	res&=bfs(t,s);
	if(!res) {cout<<"NIE";return 0;}
	cout<<"TAK";
}
```
