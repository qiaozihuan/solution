## [P3588 [POI2015] PUS](https://www.luogu.com.cn/problem/P3588)

考虑条件的对应关系，其相当于是一串大于的传递关系，如果这个传递关系出现了环，则说明无解。

这样的话，便考虑转化成图论问题，将若干个数大于另外若干个数转化成单向边，但是这样子边的复杂度是 $O(N^2)$ 量级的，于是考虑优化，观察到 $k$ 很小，而且需要的是点之间的关系，根据优化建图的理论，建立虚点与 $k$ 的关系，然后再用虚点连向对应点。

具体而言，考虑这个大于关系有点难转化，可能要把一些未知点赋值成无限大，但显然把未知点赋值为 $1$ 更好想。于是转化问题成 $u\rightarrow v$ 表示 $u$ 的权值比 $v$ 小。于是建立出树（其边权为 $0$），对于 $m$ 个条件建立虚点，虚点分别向 $k$ 个点连边，其余 $r-l+1-k$ 个点最多有 $k+1$ 个区间连向虚点，为了体现严格关系，钦定虚点的出边有边权 $1$。

然后跑拓扑排序，$f_i$ 记为其可能的最大值，因为 $i$ 的入边 $u\rightarrow i$ 表示 $u$ 的点权严格小于 $v$。$known_i$ 表示其点权是否已知，不合法的情况即 $f_u+w>f_i$ 且 $known_i=1$ 或者 $f_i>10^9$。

空间复杂度 $O((N+M)\log N)$，时间复杂度$O((N+\sum k)\log N)$。

## code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define lson (now<<1)
#define rson (now<<1|1)
#define mid ((l+r)>>1)
const int maxn=1e6;
int n,s,m,cnt;
int du[maxn],f[maxn],id[maxn],rd[maxn],known[maxn];
struct node { int v,w; };
vector<node>ad[maxn];
struct TREE {
	void build(int now,int l,int r) {
		cnt=max(cnt,now);
		if(l==r) { id[l]=now;return; }
		build(lson,l,mid);
		build(rson,mid+1,r);
		ad[lson].push_back({now,0}),du[now]++;
		ad[rson].push_back({now,0}),du[now]++;
	}
	void update(int now,int l,int r,int x,int y,int z) {
		if(x<=l&&r<=y) {
			ad[now].push_back({z,0}),du[z]++;
			return;
		}
		if(x<=mid)update(lson,l,mid,x,y,z);
		if(mid<y)update(rson,mid+1,r,x,y,z);
	}
}t;
bool topo() {
	queue<int>Q;
	for(int i=1;i<=cnt;i++)
		if(!du[i])Q.push(i),f[i]=(known[i]?f[i]:1);
	while(!Q.empty()) {
		int u=Q.front();
		Q.pop();
		for(auto i:ad[u]) {
			int v=i.v,w=i.w;
			if(known[v]&&f[u]+w>f[v])return 0;
			f[v]=max(f[v],f[u]+w);
			du[v]--;
			if(!du[v])Q.push(v);
		}
	}
	for(int i=1;i<=n;i++)if(f[id[i]]>1000000000)return 0;
	for(int i=1;i<=cnt;i++)if(du[i])return 0;
	return 1;
}
int main() {
	scanf("%d%d%d",&n,&s,&m);
	t.build(1,1,n);
	for(int i=1;i<=s;i++) {
		int pos,x;
		scanf("%d%d",&pos,&x);
		f[id[pos]]=x,known[id[pos]]=1;
	}
	for(int i=1;i<=m;i++) {
		int l,r,k;
		scanf("%d%d%d",&l,&r,&k);
		++cnt;
		for(int j=1;j<=k;j++) {
			scanf("%d",&rd[j]);
			ad[cnt].push_back({id[rd[j]],1}),du[id[rd[j]]]++;
		}
		int L=l;
		for(int j=1;j<=k;j++) {
			if(L<rd[j]) t.update(1,1,n,L,rd[j]-1,cnt),L=rd[j]+1;
			if(L==rd[j]) {L++;continue;}
		}
		if(L<=r)t.update(1,1,n,L,r,cnt);
	}
	bool pd=topo();
	printf(pd?"TAK\n":"NIE");
	if(pd)for(int i=1;i<=n;i++)printf("%d ",f[id[i]]);
	return 0;
}
```
