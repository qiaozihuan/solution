来一个纯倍增的做法，好想但是常数有点大。

对于每一个询问，假设点对为 $(u,v)$，很经典的做法就是拆成 $2$ 部分，把 $2$ 点的 LCA 求出来，设为 $w$。

令 $dis_u$ 表示 $u$ 到根节点的距离。

第一部分就是 $u->w$，先不考虑颜色相同的点，把路径合法的条件列出来。

对于路径上的点 $i$，都要满足，$T+dis_u-dep_i < t_i$，移项一下的到 $T+dis_u < t_i+dep_i$，于是需要维护一下区间最小值。

类似的，第二部分是 $w->v$，合法的条件是 $(T+dis_u-dis_w)+dis_i-dis_w < t_i$，移项得到 $T+dis_u-2\times dis_w < t_i-dis_i$，同样维护最小值即可。

考虑加上颜色的限制怎么做。

这个其实也很经典，对于每个区间维护最小值，最小值对应的颜色，次小值，次小值对应的颜色即可。

然后每次询问，如果是 $u->w$ 的话直接往上跳即可，时间复杂度 $O(\log n)$。对于 $w->v$，可以二分一个中间点，判断这个点 $g$ 往上跳合不合法，时间复杂度 $O(\log^2 n)$。

实现方面，注意一下这道题的细节即可，然后我写的有点丑陋，写了快 300 行，最大点跑了 988ms。

代码
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e5+5;
ll n,a[N],t[N],m,dep[N],f[N][20],dis[N];
struct data
{
    ll min1,min2,col1,col2;
    data(){}
    data(ll _min1,ll _min2,ll _col1,ll _col2):min1(_min1),min2(_min2),col1(_col1),col2(_col2){};
}add[N][20],del[N][20];
//add:t[i]+dis[i]
//del:t[i]-dis[i]
data operator + (const data &a,const data &b)
{
    data c=data(1e18,1e18,1e18,1e18);
    ll minn=min(a.min1,b.min1);
    c.min1=minn;
    if(minn==a.min1)
    {
    	c.col1=a.col1;
    	if(a.col1!=b.col1)
    	{
    		if(a.min2<b.min1) c.min2=a.min2,c.col2=a.col2;
    		else c.min2=b.min1,c.col2=b.col1;
		}
		else
		{
			minn=min(a.min2,b.min2);
			c.min2=minn;
			if(minn==a.min2) c.col2=a.col2;
			else c.col2=b.col2; 
		}
	}
	else
	{
		c.col1=b.col1;
		if(a.col1!=b.col1)
		{
			if(b.min2<a.min1) c.min2=b.min2,c.col2=b.col2;
			else c.min2=a.min1,c.col2=a.col1;
		}
		else
		{
			minn=min(a.min2,b.min2);
			c.min2=minn;
			if(minn==a.min2) c.col2=a.col2;
			else c.col2=b.col2;
		}
	}
	return c;

    /*vector<pair<ll,ll>> vec; //also can AC
    auto add = [&](ll v, ll c) {
        if(v < 1e18) vec.emplace_back(v,c);
    };
    add(a.min1, a.col1);
    add(a.min2, a.col2);
    add(b.min1, b.col1);
    add(b.min2, b.col2);
    sort(vec.begin(), vec.end());
    data res;
    if(vec.empty()) return res;
    res.min1 = vec[0].first;
    res.col1 = vec[0].second;
    for(auto &p : vec)
    {
        if(p.second != res.col1)
        {
            res.min2 = p.first;
            res.col2 = p.second;
            break;
        }
    }
    return res;*/
}
struct st
{
    ll nxt,val;
};
vector<st> e[N];
void dfs(ll u,ll fa)
{
	dep[u]=dep[fa]+1;
    f[u][0]=fa;
    if(fa!=0)
	{
        if(t[u]+dis[u]<t[fa]+dis[fa])
		{
            add[u][0].min1=t[u]+dis[u];
			add[u][0].col1=a[u];
            if(a[u]!=a[fa])
			{
                add[u][0].min2=t[fa]+dis[fa];
                add[u][0].col2=a[fa];
            }
            else add[u][0].min2=1e18;
        }
        else
		{
            add[u][0].min1=t[fa]+dis[fa];
			add[u][0].col1=a[fa];
            if(a[u]!=a[fa])
			{
                add[u][0].min2=t[u]+dis[u];
                add[u][0].col2=a[u];
            }
            else add[u][0].min2=1e18;
        }
    }
    else
	{
        add[u][0].min1=t[u]+dis[u];
		add[u][0].col1=a[u];
        add[u][0].min2=1e18;
    }
    if(fa!=0)
	{
        if(t[u]-dis[u]<t[fa]-dis[fa])
		{
            del[u][0].min1=t[u]-dis[u];
			del[u][0].col1=a[u];
            if(a[u]!=a[fa])
			{
                del[u][0].min2=t[fa]-dis[fa];
                del[u][0].col2=a[fa];
            }
            else del[u][0].min2=1e18;
        }
        else
		{
            del[u][0].min1=t[fa]-dis[fa];
			del[u][0].col1=a[fa];
            if(a[u]!=a[fa])
			{
                del[u][0].min2=t[u]-dis[u];
                del[u][0].col2=a[u];
            }
            else del[u][0].min2=1e18;
        }
    }
    else
	{
        del[u][0].min1=t[u]-dis[u];
		del[u][0].col1=a[u];
        del[u][0].min2=1e18;
    }
    for(int i=0;i<e[u].size();i++)
    {
        ll v=e[u][i].nxt;
        if(v==fa) continue;
        dis[v]=dis[u]+e[u][i].val;
        dfs(v,u);
    }
}
void init()
{
    for(int j=1;j<=19;j++)
    {
        for(int i=1;i<=n;i++)
        {
            f[i][j]=f[f[i][j-1]][j-1];
            if(f[i][j-1]) add[i][j]=add[i][j-1]+add[f[i][j-1]][j-1];
            else add[i][j]=add[i][j-1];
            if(f[i][j-1]) del[i][j]=del[i][j-1]+del[f[i][j-1]][j-1];
            else del[i][j]=del[i][j-1];
        }
    }
}
ll LCA(ll u,ll v)
{
	if(dep[u]<dep[v]) swap(u,v);
	for(int i=19;i>=0;i--)
	{
		if(dep[f[u][i]]>=dep[v]) u=f[u][i];
	}
	if(u==v) return u;
	for(int i=19;i>=0;i--)
	{
		if(f[u][i]!=f[v][i])
		{
			u=f[u][i];
			v=f[v][i];
		}
	}
	return f[u][0];
}
ll up(ll u,ll v,ll col,ll D)
{
	for(int i=19;i>=0;i--)
	{
		if(dep[f[u][i]]>=dep[v])
		{
			if(add[u][i].col1==col)
			{
				if(add[u][i].min2<=D) continue;
			}
			else
			{
				if(add[u][i].min1<=D) continue;
			}
			u=f[u][i];
		}
	}
	if(u==v) return -1;
	return f[u][0];
}
ll jump(ll u,ll len)
{
	for(int i=19;i>=0;i--)
	{
		if(len&(1<<i)) u=f[u][i];
	}
	return u;
}
bool check(ll u,ll v,ll col,ll D)
{
	//true:不合法 
	for(int i=19;i>=0;i--)
	{
		if(dep[f[u][i]]>=dep[v])
		{
			if(del[u][i].col1==col)
			{
				if(del[u][i].min2<=D) return true; 
			}
			else
			{
				if(del[u][i].min1<=D) return true;
			}
			u=f[u][i];
		}
	}
	return false;
}
ll down(ll u,ll v,ll col,ll D)
{
	ll l=dep[u]-1,r=dep[v]+1,res=-1;
	while(l+1<r)
	{
		ll mid=(l+r)>>1;
		ll g=jump(v,dep[v]-mid);
		if(check(g,u,col,D)) r=mid,res=g;
		else l=mid;
	}
	return res;
}
int main()
{
    scanf("%lld",&n);
    for(int i=2;i<=n;i++)
    {
        ll v,w;
        scanf("%lld%lld",&v,&w);
        e[i].push_back((st){v,w});
        e[v].push_back((st){i,w});
    }
    for(int i=1;i<=n;i++) scanf("%lld",&a[i]);
    for(int i=1;i<=n;i++) scanf("%lld",&t[i]);
    dfs(1,0);
    init();
    scanf("%lld",&m);
    while(m--)
    {
    	ll u,v,col,T;
    	scanf("%lld%lld%lld%lld",&u,&v,&col,&T);
    	if(T>=t[u]&&col!=a[u])
    	{
    		printf("%lld\n",u);
    		continue;
		}
    	ll w=LCA(u,v);
    	ll ans=up(u,w,col,T+dis[u]);
    	if(ans!=-1)
    	{
    		printf("%lld\n",ans);
    		continue;
		}
		ans=down(w,v,col,T+dis[u]-2*dis[w]);
		printf("%lld\n",ans);
	}
    return 0;
}
```
