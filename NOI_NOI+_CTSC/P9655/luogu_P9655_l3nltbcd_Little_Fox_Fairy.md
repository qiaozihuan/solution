怎么没有我们高贵的线段树合并做法。

首先应该可以容易写出暴力 DP。令 $($ 为 $1$，$)$ 为 $-1$，那么设 $f_{u,i}$ 表示从 $rt$ 到 $u$ 的前缀和为 $i$ 的方案数，转移是容易的。

::::info[参考代码]
```cpp
void dfs(int u,int fa) {
	dep[u]=1;
	if (s[u]=='(') {
		for (auto v : e[u]) {
			if (v==fa) continue;
			dfs(v,u);
			dep[u]=max(dep[u],dep[v]+1);
			rep(i,0,dep[v]-1) {
				if (f[v][i+1]<0) continue;
				if (f[u][i]<0) f[u][i]=f[v][i+1];
				else f[u][i]+=f[v][i+1];
			}
		}
		rep(i,0,dep[u]) if (f[u][i]>0) f[u][i]++;
		res=max(res,f[u][0]);
	} else {
		f[u][1]=0;
		for (auto v : e[u]) {
			if (v==fa) continue;
			dfs(v,u);
			dep[u]=max(dep[u],dep[v]+1);
			rep(i,1,dep[v]+1) {
				if (f[v][i-1]<0) continue;
				if (f[u][i]<0) f[u][i]=f[v][i-1];
				else f[u][i]+=f[v][i-1];
			}
		}
		rep(i,0,dep[u]) if (f[u][i]>=0) f[u][i]++;
	}
	return ;
}
```
::::

对于 $f_{u,i}$，我们要合并上儿子 $v$ 的 $f_{v,i+w_u}$ 的贡献。

发现这个区间平移很坏啊，一会加一会减的，根本没法用整体平移标记来维护。

令 $s_u$ 表示从根到 $u$ 的 $w_u$ 前缀和，那么我们要是将下标改成 $j = s_{fa_{u}} - i $，就有 $ s_{u} - (i+w_u) = s_{fa_u}-i=j  $。

这样父亲和儿子就共用同一个下标了！！！可以直接用线段树合并维护。

还要考虑线段树维护的有效值域。

注意到有 $s_{fa_{u}} - j \ge 0 $ 且 $s_u - j \ge 0 $，所以我们只能维护所有 $j \le \min(s_{fa_u},s_u) $ 的下标的值。

最后给所有合法的状态的值加一即可。

时间复杂度 $O(n \log n)$，空间复杂度 $O(n \log n)$。

::::info[参考代码]
```cpp
#include<bits/stdc++.h>
#define pb push_back
#define eb emplace_back
#define pii pair<int,int>
#define rep(i,a,b) for (int i=(a);i<=(b);i++)
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
using namespace std;
namespace fast_IO {
    // fast_IO...
} using namespace fast_IO;
const int N=5e5+10;

int n,m,a[N];
string s;
vector<int> e[N];
struct node {
	int ls,rs,add;
	#define ls(u) (t[u].ls)
	#define rs(u) (t[u].rs)
	#define add(u) (t[u].add)
}t[N<<5];
int cnt=0,rt[N];
void push_down(int u) {
	if (!add(u)) return ;
	if (ls(u)) add(ls(u))+=add(u);
	if (rs(u)) add(rs(u))+=add(u);
	add(u)=0;
	return ;
}
int merge(int u,int v,int L,int R) {
	if (!u or !v) return u|v;
	if (L==R) {
		add(u)+=add(v);
		return u;
	}
	push_down(u),push_down(v);
	int mid=L+R>>1;
	ls(u)=merge(ls(u),ls(v),L,mid),rs(u)=merge(rs(u),rs(v),mid+1,R);
	return u;
}
int keep(int u,int L,int R,int p) {
	if (!u or R<=p) return u;
	if (L>p) return 0;
	push_down(u);
	int mid=L+R>>1;
	ls(u)=keep(ls(u),L,mid,p);
	rs(u)=keep(rs(u),mid+1,R,p);
	if (!ls(u) and !rs(u)) return 0;
	return u;
}
int query(int u,int L,int R,int p) {
	if (!u) return 0;
	if (L==R) return add(u);
	push_down(u);
	int mid=L+R>>1;
	if (p<=mid) return query(ls(u),L,mid,p);
	else return query(rs(u),mid+1,R,p);
}
int insert(int u,int L,int R,int p) {
	if (!u) u=++cnt;
	if (L==R) return u;
	push_down(u);
	int mid=L+R>>1;
	if (p<=mid) ls(u)=insert(ls(u),L,mid,p);
	else rs(u)=insert(rs(u),mid+1,R,p);
	return u;
}
int res=0;
void dfs(int u,int fa,int all) {
	int sum=all+(s[u]=='('?1:-1);
	for (auto v : e[u]) {
		if (v==fa) continue;
		dfs(v,u,sum);
		rt[u]=merge(rt[u],rt[v],0,2*n);
	}
	int up=min(sum,all)+n;
	rt[u]=keep(rt[u],0,2*n,up);
	if (s[u]==')') rt[u]=insert(rt[u],0,2*n,sum+n);
	if (rt[u]) add(rt[u])++;
	res=max(res,query(rt[u],0,2*n,all+n));
	return ;
}
signed main() {
	cin>>n;cin>>s;s=" "+s;
	rep(i,1,n-1) {
		int u,v;cin>>u>>v;
		e[u].eb(v),e[v].eb(u);
	}
	dfs(1,0,0);
	cout<<res<<endl;
	return (0-0);
} 
```
::::
