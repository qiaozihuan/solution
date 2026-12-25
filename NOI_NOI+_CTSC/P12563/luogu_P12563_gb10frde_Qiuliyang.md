# 题解：P12563 [UTS 2024] Remove Node

## 思路

很明显要想把一个大小为 $n$ 的子树合并成一个点需要 $n-1$ 次。而最后剩下的一定是子树内的最小值。

观察发现较大的合并后会消失，所以我们考察一下每次绝对值中较大的数。不难发现，除了子树内的最小值，每个节点都**会且仅会一次**作为绝对值中的较大的那个出现。

这就代表如果我们把绝对值拆成大减小的话，那么加法部分的和已经确定了。只需要维护出子树权值和和子树最小值即可。

然后我们贪心地想让减去的部分较大一点，这样总共的就小一点。

对于减去的部分，我们现在可以称两个数合并的意义是小的那个通过大的那个做贡献。

那么一个简单的贪心策略就出来了，子树内按照权值排序，从大到小，如果其邻域内有比当前节点权值大的，那就合并，直到没有。但是这样动态的肯定不好算。我们发现对于原树上的一个点 $u$，如果其邻域内有 $cnt$ 个点的权值大于 $a_u$，那么它就能做出 $cnt$ 次贡献，即贡献 $cnt \times a_u$。证明是简单的，如果其邻域内有大于它的，因为是按权值顺序合并的，那么它最终只会剩一个，因为已经被更大的合并掉了。

因为邻域是包括父亲的，所以我们统一一下，把贡献都挂在父亲上。那么对于一个节点 $u$ 其贡献为：

$$
val_u = \sum_{v \in son_u \land a_v \ge a_u} a_v + \sum_{v \in son_u \land a_v < a_u} a_u
$$

这个用平衡树维护集合一下即可。

然后就结束了，用一个线段树维护再 dfn 序上的区间 $val$ 之和和权值和和权值最小值。

每次更新就更新 $x$ 的权值和 $val$。还有其父亲的集合和 $val$。

## AC code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,q,a[200005],tree[200005],fa[200005],sz[200005],dfn[200005],tot,val[200005];
int suma[800005],sumv[800005],mina[800005],rnk[200005];
vector<int> g[200005];
struct node{
	int ch[2],key,pri,sz,sum;
};
struct treap{
	vector<node> t;
	int root;
	treap()
	{
		root = 0,t.resize(1);
	}
	int newnode(int x)
	{
		node newnode = {{0,0},x,rand(),1,x};
		t.push_back(newnode);
		int len = t.size()-1;
		return len;
	}
	void push_up(int p)
	{
		t[p].sz = t[t[p].ch[0]].sz + t[t[p].ch[1]].sz + 1;
		t[p].sum = t[t[p].ch[0]].sum + t[t[p].ch[1]].sum + t[p].key;
	}
	void split(int p,int x,int &l,int &r)
	{
		if(!p)
		{
			l = r = 0;
			return;
		}
		if(t[p].key < x) l = p,split(t[p].ch[1],x,t[p].ch[1],r);
		else r = p,split(t[p].ch[0],x,l,t[p].ch[0]);
		push_up(p);
	}
	int merge(int l,int r)
	{
		if(!l || !r) return l + r;
		if(t[l].pri > t[r].pri)
		{
			t[l].ch[1] = merge(t[l].ch[1],r);
			push_up(l);
			return l;
		}
		else
		{
			t[r].ch[0] = merge(l,t[r].ch[0]);
			push_up(r);
			return r;
		}
	}
	void insert(int x)
	{
		int l,r;
		split(root,x,l,r);
		root = merge(merge(l,newnode(x)),r);
	}
	void del(int x)
	{
		int l,r,p;
		split(root,x,l,r);
		split(r,x+1,p,r);
		p = merge(t[p].ch[0],t[p].ch[1]);
		root = merge(l,merge(p,r));
	}
	int get_rank(int x)
	{
		int l,r;
		split(root,x,l,r);
		int res = t[l].sz;
		root = merge(l,r);
		return res+1;
	}
	int size()
	{
		if(!root) return 0;
		return t[root].sz;
	}
}s[200005];
int ls(int p)
{
	return p * 2;
}
int rs(int p)
{
	return p * 2 + 1;
}
void push_up(int p)
{
	suma[p] = suma[ls(p)] + suma[rs(p)];
	sumv[p] = sumv[ls(p)] + sumv[rs(p)];
	mina[p] = min(mina[ls(p)],mina[rs(p)]);
}
void build(int pl,int pr,int p)
{
	if(pl == pr)
	{
		suma[p] = mina[p] = a[rnk[pl]];
		sumv[p] = val[rnk[pl]];
		return;
	}
	int mid = (pl+pr)/2;
	build(pl,mid,ls(p));
	build(mid+1,pr,rs(p));
	push_up(p);
}
void update(int x,int pl,int pr,int p,int a,int v)
{
	if(pl == pr)
	{
		suma[p] = mina[p] = a,sumv[p] = v;
		return;
	}
	int mid = (pl+pr)/2;
	if(x <= mid) update(x,pl,mid,ls(p),a,v);
	else update(x,mid+1,pr,rs(p),a,v);
	push_up(p);
}
array<int,3> query(int l,int r,int pl,int pr,int p)
{
	if(l <= pl && pr <= r) return {suma[p],sumv[p],mina[p]};
	int mid = (pl+pr)/2,cnt = 0;
	array<int,3> lt,rt;
	if(l <= mid) lt = query(l,r,pl,mid,ls(p)),cnt += 1;
	if(mid+1 <= r) rt = query(l,r,mid+1,pr,rs(p)),cnt += 2;
	if(cnt == 1) return lt;
	if(cnt == 2) return rt;
	return {lt[0]+rt[0],lt[1]+rt[1],min(lt[2],rt[2])};
}
void dfs(int u,int father)
{
	dfn[u] = ++tot;
	rnk[tot] = u;
	sz[u] = 1;
	fa[u] = father;
	for(int v : g[u])
	{
		if(v == fa[u]) continue;
		s[u].insert(a[v]);
		dfs(v,u);
		sz[u] += sz[v];
	}
	int l,r;
	s[u].split(s[u].root,a[u],l,r);
	val[u] = s[u].t[l].sum + s[u].t[r].sz * a[u];
	s[u].root = s[u].merge(l,r);
}
signed main()
{
//	freopen("P12563_21.in","r",stdin);
//	freopen("print.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin >> n;
	for(int i = 1; i <= n; i++)
	{
		cin >> a[i];
	}
	for(int i = 2; i <= n; i++)
	{
		int f;
		cin >> f;
		g[f].push_back(i);
		g[i].push_back(f);
	}
	dfs(1,0);
	build(1,n,1);
	cin >> q;
	while(q--)
	{
		int opt,x,y;
		cin >> opt;
		if(opt == 1)
		{
			cin >> x >> y;
			int l,r;
			s[x].split(s[x].root,y,l,r);
			val[x] = s[x].t[l].sum + s[x].t[r].sz * y;
			s[x].root = s[x].merge(l,r);
			update(dfn[x],1,n,1,y,val[x]);
			if(fa[x])
			{
				int f = fa[x],l,r;
				s[f].del(a[x]);
				a[x] = y;
				s[f].insert(a[x]);
				s[f].split(s[f].root,a[f],l,r);
				val[f] = s[f].t[l].sum + s[f].t[r].sz * a[f];
//				cout << s[f].t[l].sum << " " << s[f].t[r].sz << endl;
				s[f].root = s[f].merge(l,r);
				update(dfn[f],1,n,1,a[f],val[f]);
			}
			a[x] = y;
//			cout << a[x] << " " << val[x] << " " << val[fa[x]] << endl;
		}
		else
		{
			cin >> x;
			auto [suma,sumv,mina] = query(dfn[x],dfn[x]+sz[x]-1,1,n,1);
//			cout << suma << " " << sumv << " " << mina << endl;
			cout << suma-sumv-mina << '\n';
		}
	}
	return 0;
}
```
