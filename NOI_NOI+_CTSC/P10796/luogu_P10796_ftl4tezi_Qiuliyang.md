# 题解：P10796 『SpOI - R1』我看到了，谢谢你们

## 思路
建出 nxt 树，然后贪心地想其实就是要一次操作拿下严格大于一半的票，同时求出最小花费。

投票操作只可能投给自己，这个单开一个线段树维护一下即可。每次查询是就判断最大的 $a_i$ 是否严格大于 $\large \frac{\sum_{i=0}^n a_i}{2}$ 即可。

然后考虑揽票操作。这可以看做选两个点 $x,y$，满足 $x$ 是 $y$ 的祖先并且：

$$\sum_{u\in \operatorname{subtree}(y)} a_u > \frac{\sum_{i=0}^n a_i}{2}$$

然后最小化：

$$w_x + \sum_{u\in \operatorname{subtree}(y)} w_u$$

我们考虑把原树树链剖分，然后把按 dfn 序排序后的 $a$ 数组存下来。由于 $y$ 的子树这个区间之和严格大于 $sum$ 的一半，所以把 $a_i$ 展开为 $a_i$ 个 $1$ 后，这个区间一定会经过最中间的一个或两个关键点。两个关键点取 lca 就可以变为一个关键点。由于区间一定包含关键点，所以 $y$ 一定在关键点到根节点的链上。修改操作的话，树状数组维护即可，完全不需要线段树上二分，倍增查询可以做到 $O(\log^2 n)$ 单次。

然后知道了 $y$ 的范围就可以考虑求出答案最值，观察答案组成可以发现 $x$ 所占部分较少，考虑把答案挂在 $y$ 上面。结合树链剖分，用线段树维护即可，记录两个变量 $v,s$ 分别表示当前区间的最小 $\sum_{u\in \operatorname{subtree}(y)} w_u$ 和最小 $w_x + \sum_{u\in \operatorname{subtree}(y)} w_u$。修改的时候对子树内的 $v$ 和 $s$ 区间减即可，对到根节点的链区间取 $\min$ 即可，具体来说 $s \gets \min(s,v+d)$。简单分讨之后可以发现不合法的情况一定是不优的。

所以总的时间复杂度就是 $O(n \log^2 n)$。

## AC code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int inf = 1e18;
int t,n,q,type,nxt[100005],s[100005],v1[100005],a[100005],w[100005];
vector<int> g[100005];
namespace tc{
	int fa[100005][18],sz[100005],dep[100005],son[100005],dfn[100005],top[100005],rnk[100005],tot;
	void dfs1(int u,int father)
	{
		fa[u][0] = father;
		for(int i = 1; i <= 17; i++)
		{
			if(fa[u][i-1] == -1) fa[u][i] = -1;
			else fa[u][i] = fa[fa[u][i-1]][i-1];
		}
		sz[u] = 1;
		son[u] = -1;
		v1[u] = s[u] = w[u];
		if(fa[u][0] != -1) s[u] = min(s[u],s[fa[u][0]]);
		for(int v : g[u])
		{
			if(v == fa[u][0]) continue;
			dep[v] = dep[u] + 1;
			dfs1(v,u);
			sz[u] += sz[v];
			v1[u] += v1[v];
			if(son[u] == -1 || sz[son[u]] < sz[v]) son[u] = v;
		}
		s[u] += v1[u];
	}
	void dfs2(int u,int tp)
	{
		dfn[u] = ++tot;
		rnk[tot] = u;
		top[u] = tp;
		if(son[u] == -1) return;
		dfs2(son[u],tp);
		for(int v : g[u])
		{
			if(v == fa[u][0] || v == son[u]) continue;
			dfs2(v,v);
		}
	}
	int lca(int u,int v)
	{
		while(top[u] != top[v])
		{
			if(dep[top[u]] < dep[top[v]]) swap(u,v);
			u = fa[top[u]][0];
		}
		return dep[u] < dep[v] ? u : v;
	}
}
namespace bit{
	int tree[100005];
	int lowbit(int x)
	{
		return x & -x;
	}
	void updata(int x,int d)
	{
		while(x <= n+1)
		{
			tree[x] += d;
			x += lowbit(x);
		}
	}
	int query(int x)
	{
		int sum = 0;
		while(x > 0)
		{
			sum += tree[x];
			x -= lowbit(x);
		}
		return sum;
	}
}
namespace st{
	struct Tree{
		int s,v1,add,chkmin;
	}tree[400005];
	int ls(int p)
	{
		return p * 2;
	}
	int rs(int p)
	{
		return p * 2 + 1;
	}
	void push_up(Tree &p,Tree lt,Tree rt)
	{
		p.s = min(lt.s,rt.s);
		p.v1 = min(lt.v1,rt.v1);
	}
	void add(int p,int d)
	{
		tree[p].s += d,tree[p].v1 += d;
		tree[p].add += d;
	}
	void chkmin(int p,int d)
	{
		tree[p].chkmin = min(tree[p].chkmin,d);
		tree[p].s = min(tree[p].s,tree[p].v1 + d);
	}
	void push_down(int p)
	{
		if(tree[p].add)
		{
			add(ls(p),tree[p].add);
			add(rs(p),tree[p].add);
			tree[p].add = 0;
		}
		if(tree[p].chkmin != inf)
		{
			chkmin(ls(p),tree[p].chkmin);
			chkmin(rs(p),tree[p].chkmin);
			tree[p].chkmin = inf;
		}
	}
	void build(int pl,int pr,int p)
	{
		tree[p].add = 0,tree[p].chkmin = inf;
		if(pl == pr)
		{
			tree[p].s = s[tc::rnk[pl]];
			tree[p].v1 = v1[tc::rnk[pl]];
			return;
		}
		int mid = (pl+pr)/2;
		build(pl,mid,ls(p));
		build(mid+1,pr,rs(p));
		push_up(tree[p],tree[ls(p)],tree[rs(p)]);
	}
	void updata(int l,int r,int pl,int pr,int p,int d,bool k)
	{
		if(l <= pl && pr <= r)
		{
			if(k) add(p,d);
			else chkmin(p,d);
			return;
		}
		push_down(p);
		int mid = (pl+pr)/2;
		if(l <= mid) updata(l,r,pl,mid,ls(p),d,k);
		if(mid+1 <= r) updata(l,r,mid+1,pr,rs(p),d,k);
		push_up(tree[p],tree[ls(p)],tree[rs(p)]);
	}
	Tree query(int l,int r,int pl,int pr,int p)
	{
		if(l <= pl && pr <= r)
		{
			return tree[p];
		}
		push_down(p);
		int mid = (pl+pr)/2,cnt = 0;
		Tree lt,rt,res;
		if(l <= mid) lt = query(l,r,pl,mid,ls(p)),cnt += 1;
		if(mid+1 <= r) rt = query(l,r,mid+1,pr,rs(p)),cnt += 2;
		if(cnt == 1) return lt;
		if(cnt == 2) return rt;
		push_up(res,lt,rt);
		return res;
	}
}
void init()
{
	for(int i = 0; i <= n; i++)
	{
		g[i].clear();
		s[i] = v1[i] = a[i] = w[i] = nxt[i] = 0;
	}
	tc::tot = 0;
	memset(bit::tree,0,sizeof(bit::tree));
}
namespace max_sgt{
	struct Tree{
		int a,w;
	}tree[400005];
	bool operator < (const Tree &x,const Tree &y)
	{
		if(x.a != y.a) return x.a < y.a;
		return x.w > y.w;
	}
	int ls(int p)
	{
		return p * 2;
	}
	int rs(int p)
	{
		return p * 2 + 1;
	}
	void push_up(Tree &p,Tree lt,Tree rt)
	{
		p = max(lt,rt);
	}
	void build(int pl,int pr,int p)
	{
		if(pl == pr)
		{
			tree[p] = {a[pl],w[pl]};
			return;
		}
		int mid = (pl+pr)/2;
		build(pl,mid,ls(p));
		build(mid+1,pr,rs(p));
		push_up(tree[p],tree[ls(p)],tree[rs(p)]);
	}
	void updata(int x,int pl,int pr,int p,Tree d)
	{
		if(pl == pr)
		{
			tree[p] = d;
			return;
		}
		int mid = (pl+pr)/2;
		if(x <= mid) updata(x,pl,mid,ls(p),d);
		else updata(x,mid+1,pr,rs(p),d);
		push_up(tree[p],tree[ls(p)],tree[rs(p)]);
	}
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin >> t;
	while(t--)
	{
		cin >> n >> q >> type;
		string S;
		cin >> S;
		init();
		nxt[1] = 0;
		for(int i = 2; i <= n; i++)
		{
			int j = nxt[i-1];
			while(j && S[j] != S[i-1]) j = nxt[j];
			if(S[j] == S[i-1]) j++;
			nxt[i] = j;
		}
		for(int i = 1; i <= n; i++) g[nxt[i]].push_back(i);
//		for(int i = 1; i <= n; i++) cout << nxt[i] << " " << i << endl;
//		cout << endl;
		for(int i = 0; i <= n; i++) cin >> a[i] >> w[i];
		tc::dfs1(0,-1);
		tc::dfs2(0,0);
		for(int i = 0; i <= n; i++) bit::updata(tc::dfn[i],a[i]);
		max_sgt::build(0,n,1);
		st::build(1,n+1,1);
//		st::Tree res = st::query(1,1,1,n+1,1);
//		cout << "0:" << res.s << " " << res.v1 << endl;
//		cout << "0:" << s[0] << " " << v1[0] << endl;
		//prework end
		int lst = 0;
		int l = 1,r = n+1,sum = bit::query(n+1);
		while(l <= r)
		{
			int mid = (l+r)/2;
			if(2*bit::query(mid) >= sum) r = mid-1;
			else l = mid+1;
		}
		int u = 0;
		if(2*bit::query(l) == sum) u = tc::lca(tc::rnk[l],tc::rnk[l+1]);
		else u = tc::rnk[l];
//		cout << "u:" << u << endl;
		for(int j = 17; j >= 0; j--)
		{
			if(tc::fa[u][j] == -1) continue;
			if(2*(bit::query(tc::dfn[tc::fa[u][j]] + tc::sz[tc::fa[u][j]] - 1) - bit::query(tc::dfn[tc::fa[u][j]] - 1)) > sum) continue;
			u = tc::fa[u][j];
		}
		if(2*(bit::query(tc::dfn[u] + tc::sz[u] - 1) - bit::query(tc::dfn[u] - 1)) <= sum) u = tc::fa[u][0];
//		cout << "u:" << u << endl;
		st::Tree ans = {inf,inf,0,inf};
		while(u != -1)
		{
//			cout << tc::dfn[tc::top[u]] << " " << tc::dfn[u] << endl;
			st::Tree res = st::query(tc::dfn[tc::top[u]],tc::dfn[u],1,n+1,1);
//			cout << "0:" << res.s << " " << res.v1 << endl;
			st::push_up(ans,ans,res);
			u = tc::fa[tc::top[u]][0];
		}
		lst = ans.s;
//		cout << "max:" << max_sgt::tree[1].a << endl;
		if(2*max_sgt::tree[1].a > bit::query(n+1)) lst = min(lst,max_sgt::tree[1].w);
		cout << lst << '\n';
		lst = abs(lst);
		while(q--)
		{
			int opt,x,d;
			cin >> opt >> x >> d;
			opt = opt ^ (type*lst),x = x ^ (type*lst),d = (abs(d) ^ (type*lst))*pow(-1,(d <= 0));
//			cout << "input:" << opt << " " << x << " " << d << endl;
			if(opt == 1)
			{
//				cout << x << " " << d << endl;
				bit::updata(tc::dfn[x],d-a[x]);
				a[x] = d;
				max_sgt::updata(x,0,n,1,{a[x],w[x]});
			}
			else
			{
				int u = x;
				st::updata(tc::dfn[x],tc::dfn[x]+tc::sz[x]-1,1,n+1,1,d,0);
				while(u != -1)
				{
					st::updata(tc::dfn[tc::top[u]],tc::dfn[u],1,n+1,1,d-w[x],1);
					u = tc::fa[tc::top[u]][0];
				}
				w[x] = d;
				max_sgt::updata(x,0,n,1,{a[x],w[x]});
			}
			int l = 1,r = n+1,sum = bit::query(n+1);
			while(l <= r)
			{
				int mid = (l+r)/2;
				if(2*bit::query(mid) >= sum) r = mid-1;
				else l = mid+1;
			}
			int u = 0;
			if(2*bit::query(l) == sum) u = tc::lca(tc::rnk[l],tc::rnk[l+1]);
			else u = tc::rnk[l];
//			cout << "u:" << u << " " << l << endl;
			for(int j = 17; j >= 0; j--)
			{
				if(tc::fa[u][j] == -1) continue;
				if(2*(bit::query(tc::dfn[tc::fa[u][j]] + tc::sz[tc::fa[u][j]] - 1) - bit::query(tc::dfn[tc::fa[u][j]] - 1)) > sum) continue;
				u = tc::fa[u][j];
			}
//			cout << "u:" << u << endl;
			if(2*(bit::query(tc::dfn[u] + tc::sz[u] - 1) - bit::query(tc::dfn[u] - 1)) <= sum)u = tc::fa[u][0];
//			cout << "u:" << u << endl;
			st::Tree ans = {inf,inf,0,inf};
			while(u != -1)
			{
				st::Tree res = st::query(tc::dfn[tc::top[u]],tc::dfn[u],1,n+1,1);
				st::push_up(ans,ans,res);
				u = tc::fa[tc::top[u]][0];
			}
			lst = ans.s;
			if(2*max_sgt::tree[1].a > bit::query(n+1)) lst = min(lst,max_sgt::tree[1].w);
			cout << lst << '\n';
			lst = abs(lst);
		}
	}
	return 0;
}
```
