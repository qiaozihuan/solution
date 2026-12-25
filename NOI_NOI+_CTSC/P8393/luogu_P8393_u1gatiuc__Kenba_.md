这道题我觉得思维非常奇特，我使用的是克鲁斯卡尔重构树。

首先我们可以把村庄看作一个点，然后根据道路给他们建边，然后我们发现这样做的话会T飞，所以我们要根据村庄人数给他们排序，然后开一张新图，按顺序把点放进去，如果他跟已经放进去的点有边的联系，就把他建边。注意此时是要跟他的父亲建边，这样是等价的。这样我们就得到了一个父亲人数比儿子多的图，然后遍历整棵树，如果这个点加上他的所有子树大于等于父亲的人数就说明这个点是合法的，最后遍历树，合法的点就是可能的结果。

下面是代码：
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m;
int head[200010],tot;
int father[200010];
struct node {
	int to,nxt;
} e[500010];
struct st {
	int id,val;
} h[200010];
void add(int x,int y) {
	e[++tot].to=y;
	e[tot].nxt=head[x];
	head[x]=tot;
}
bool cmp(st a,st b) {
	return a.val <b.val ;
}
int hd[200010],tt;
struct w {
	int to,nxt;
} r[500010];
int vis[200010];
void ad(int x,int y) {
	r[++tt].to=y;
	r[tt].nxt=hd[x];
	hd[x]=tt;
}
int vs[200010],cnt[200010];
int zal[200010];
int find(int x) {
	if(father[x]!=x) {
		father[x]=find(father[x]);
	}
	return father[x];
}
int ans[200010];
void dfs(int u) {
	cnt[u]=zal[u];
	for(int i=hd[u]; i; i=r[i].nxt) {
		int y=r[i].to;
		dfs(y);
		if(cnt[u]<=cnt[y]) {
			vs[y]=1;
		}
	}
	for(int i=hd[u]; i; i=r[i].nxt ) {
		int y=r[i].to;
		cnt[u]+=cnt[y];
	}
}
void dfs2(int u) {
	for(int i=hd[u]; i; i=r[i].nxt ) {
		int y=r[i].to;
		if(vs[y]) {
			ans[y]=1;
			dfs2(y);
		}
	}
}
signed main() {
	cin>>n>>m;
	for(int i=1; i<=n; i++) {
		father[i]=i;
	}
	for(int i=1; i<=n; i++) {
		cin>>h[i].val;
		h[i].id=i;
		zal[i]=h[i].val;
	}
	for(int i=1; i<=m; i++) {
		int a,b;
		cin>>a>>b;
		add(a,b);
		add(b,a);
	}
	sort(h+1,h+n+1,cmp);
	for(int i=1; i<=n; i++) {
		for(int j=head[h[i].id]; j; j=e[j].nxt ) {
			int y=e[j].to;//cout<<h[i].id;
			if(vis[y]==1) {
				int a=find(y);
				if(a!=h[i].id) {
					ad(h[i].id,a);
					father[a]=h[i].id;
					//cout<<father[a]<<" "<<h[i].id;
				}
			}
		}
		vis[h[i].id]=1;
	}
	dfs(h[n].id);
	dfs2(h[n].id);
	ans[h[n].id]=1;
	for(int i=1; i<=n; i++) {
		if(ans[i]==1) {
			cout<<1;
		} else cout<<0;
	}
	return 0;
}
```
