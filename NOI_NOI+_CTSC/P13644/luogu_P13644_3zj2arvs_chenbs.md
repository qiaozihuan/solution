为了庆祝 $O(n \sqrt q \log^2 n)$ 直接卡过，来发一篇题解。

---

题目可以转换为：找一个深度最大的节点，他的子树中所含的在 $[l,r]$ 内的节点数量 $\ge k$。

先考虑暴力做法：由于一个子树内节点的 dfs 序是连续的，我们可以给节点赋点权，当节点编号 $\in [l,r]$ 时点权为 $1$，否则为 $0$，然后维护**子树点权和**（推荐树状数组，常数小）。每次询问尝试所有节点，时间复杂度 $O(qn\log n)$。

然后我们会发现，可以先把询问离线下来再用**回滚莫队**（只增加）来处理，省去了大量重复计算。

考虑莫队时如何扩展一个节点。设这个新节点为 $u$。首先在树状数组上单点加 $1$，然后尝试用 $u$ 及其祖先来更新答案。注意到跳父亲时，子树权值单调不降，所以直接倍增找即可。

时间复杂度最坏 $O(n \sqrt q \log^2 n)$，但事实上常数很小，注意细节还是能过的。

一些小技巧：

+ 可以尝试调块长来平衡时间。

+ 在倍增更新答案时，如果深度已经小于原来的答案，可以直接 `break`。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=100005, B=300;
int n,q,k;
vector<int> G[N];
int t[N];
#define lowbit(x) (x&-x)
void add(int x, int v) {
	while(x<=n) t[x]+=v, x+=lowbit(x);
}
int query(int x) {
	int s=0;
	while(x) s+=t[x], x-=lowbit(x);
	return s;
}
int T,fa[N][17],sz[N],dfn[N],dep[N];
void dfs(int x) {
	for(int i=1; i<17; i++) fa[x][i]=fa[fa[x][i-1]][i-1];
	sz[x]=1, dfn[x]=++T;
	for(auto &y:G[x]) {
		if(y==fa[x][0]) continue;
		fa[y][0]=x, dep[y]=dep[x]+1, dfs(y);
		sz[x]+=sz[y];
	}
}
int getsum(int x) {
	return query(dfn[x]+sz[x]-1)-query(dfn[x]-1);
}
void back(int x, int y) {
	for(int i=x; i<=y; i++) add(dfn[i], -1);
}
struct node {
	int l,r,id;
	bool operator < (const node& y) const {
		int xb=l/B, yb=y.l/B;
		return xb==yb ? r<y.r : xb<yb;
	}
} a[100005];
int output[100005];
int addnode(int x, int cut) {
	add(dfn[x], 1);
	if(getsum(x)>=k) return dep[x];
	for(int j=16; j>=0; j--) {
		if(fa[x][j] && getsum(fa[x][j])<k) {
			x=fa[x][j];
			if(dep[x]-1<=cut) break;
		}
	}
	return dep[x]-1;
}
int main() {
	scanf("%d%d%d",&n,&q,&k);
	for(int i=1; i<n; i++) {
		int u,v;
		scanf("%d%d",&u,&v);
		G[u].push_back(v), G[v].push_back(u);
	}
	dep[1]=1, dfs(1);
	for(int i=1; i<=q; i++) scanf("%d%d",&a[i].l,&a[i].r), a[i].id=i;
	sort(a+1,a+1+q);
	int cur=-1,l,r,ans;
	for(int i=1; i<=q; i++) {
		if(cur!=a[i].l/B) {
			memset(t,0,sizeof t);
			l=(a[i].l/B+1)*B-1, r=l, ans=1;
			cur=a[i].l/B;
		}
		if(cur==a[i].r/B) {
			int ans2=1;
			for(int j=a[i].l; j<=a[i].r; j++) ans2=max(ans2, addnode(j, ans2));
			back(a[i].l, a[i].r);
			output[a[i].id]=ans2;
		} else {
			while(r<a[i].r) ans=max(ans, addnode(++r, ans));
			int ans2=1;
			for(int j=a[i].l; j<=l; j++) ans2=max(ans2, addnode(j, ans2));
			back(a[i].l, l);
			output[a[i].id]=max(ans,ans2);
		}
	}
	for(int i=1; i<=q; i++) printf("%d\n",output[i]);
	return 0;
}
```
