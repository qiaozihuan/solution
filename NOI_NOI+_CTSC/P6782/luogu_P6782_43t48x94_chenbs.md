非常好的根号算法题。

首先我们可以想到一个容斥：记 $f(u,l,r)$ 表示满足 $l \le i < j \le r$，且 $i,j$ 都在 $u$ 子树中的点对数量。一个询问的答案就是 $f(x,l,r) - \sum_{y \in \text{son}(x)} f(y,l,r)$。

考虑根号分治。对于度数 $\le \sqrt n$ 的点，可以直接用上式计算。具体地，将一个询问拆成 $O(\sqrt n)$ 个 $f$ 函数的询问（下文称为一个询问组），“在子树中”相当于 dfn 的范围限制，这样就是一个二维偏序，用扫描线即可。需要注意询问有 $O(n \sqrt n)$ 个，修改只有 $O(n)$ 个，要用一个分块平衡复杂度。

然而如果直接挂询问，空间是开不下的。我们发现扫描 dfn 这一维后，每个询问组除了第一个，都是若干个连续、不交的区间。要将一个询问组统一挂在 $x$ 上，扫描线的时候处理一下父节点上挂的询问即可。

然后考虑度数 $> \sqrt n$ 的点（下文简称大点），这个时候就不能依次计算所有 $f$ 值了。但是这样的大点只有 $O(\sqrt n)$ 个，可以依次处理。枚举每个大点，将每个子树染成一种颜色，莫队计算它上的所有询问。

使用数学方法计算一下可以知道，这样的时间复杂度在某些情况下会退化。我们将上面两种方法结合一下，将前 $\sqrt n$ 大的子树用前一种方法，其他子树用后一种方法，这样**其他子树都不是大点**，也就是说进行莫队时，**每个点只会被一个大点考虑到**，于是时间复杂度就有保证了。

设 $n,m$ 同阶，时间复杂度 $O(n \sqrt n)$，空间复杂度 $O(n)$。

由于莫队常数小，实现的时候把阈值调小一点跑得更快。代码中的 `ATRI1` 和 `ATRI2` 分别对应上面讲的两种算法。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int B=100, B2=400, B3=400; // 分治阈值；ds 块长；莫队块长
int n,m,rt,fa[200005],ord[200005],d[200005];
int dfn[200005],rk[200005],ed[200005],T;
vector<int> G[200005], G2[200005]; // G 是原图，G2 是排序好的儿子
struct ask {
	int l,r,x,lst,lst2;
	long long ans;
} q[200005];
vector<int> Q[200005];
bool cmp(int i, int j) {
	return d[i]>d[j];
}
void dfs(int x, int fa) {
	for(auto y:G[x]) {
		if(y==fa) continue;
		dfs(y,x);
		G2[x].push_back(y);
	}
}
void dfs2(int x) {
	dfn[x]=++T, rk[T]=x;
	for(int i=0; i<G2[x].size(); i++) {
		int y=G2[x][i];
		fa[y]=x, ord[y]=i, dfs2(y);
	}
	ed[x]=T;
}
struct DS {
	int s[201005], s2[1005];
	void add(int x, int v) {
		int xb=x/B2;
		for(int i=x; i<(xb+1)*B2; i++) s[i]+=v;
		for(int i=xb; i<=n/B2; i++) s2[i]+=v;
	}
	int query(int l, int r) {
		int lb=l/B2, rb=r/B2;
		if(lb==rb) return s[r]-(l==lb*B2 ? 0 : s[l-1]);
		else return s[r]+(s2[rb-1]-s2[lb])+(s[lb*B2+B2-1]-(l==lb*B2 ? 0 : s[l-1]));
	}
} ds;
int cur[200005], cnt, col[200005], cc[200005];
struct node {
	int l,r,id;
} a[200005];
int acnt;
void ATRI1() { // deg <= B
	for(int ii=1; ii<=n; ii++) {
		int i=rk[ii];
		ds.add(i, 1);
		if(ii!=n) {
			int x=rk[ii+1];
			for(auto j:Q[x]) q[j].lst=ds.query(q[j].l, q[j].r);
		}
		for(auto j:Q[i]) q[j].lst2=ds.query(q[j].l, q[j].r);
		for(int x=i; ed[x]==ii; x=fa[x]) {
			for(auto j:Q[x]) {
				int t=(ds.query(q[j].l, q[j].r)-q[j].lst);
				q[j].ans+=1ll*t*(t-1)/2;
			}
			if(ord[x]<B) {
				for(auto j:Q[fa[x]]) {
					int t=ds.query(q[j].l, q[j].r), t2=(t-q[j].lst2);
					q[j].lst2=t, q[j].ans-=1ll*t2*(t2-1)/2;
				}
			}
		}
	}
}
void ATRI2() { // deg > B
	for(int i=1; i<=n; i++) {
		if(d[i]<=B) continue;
		cnt=0, acnt=0;
		for(int j=1; j<=d[i]-B; j++) cc[j]=0;
		for(int j=B; j<d[i]; j++) {
			int x=G2[i][j];
			for(int k=dfn[x]; k<=ed[x]; k++) cur[++cnt]=rk[k];
		}
		sort(cur+1, cur+1+cnt);
		for(int j=B; j<d[i]; j++) {
			int x=G2[i][j];
			for(int k=dfn[x]; k<=ed[x]; k++) col[lower_bound(cur+1, cur+1+cnt, rk[k])-cur]=j-B+1;
		}
		for(auto j:Q[i]) {
			a[++acnt].l=lower_bound(cur+1, cur+1+cnt, q[j].l)-cur;
			a[acnt].r=upper_bound(cur+1, cur+1+cnt, q[j].r)-cur-1;
			a[acnt].id=j;
		}
		sort(a+1,a+1+acnt,[](const node &i, const node &j) {
			int ib=i.l/B3, jb=j.l/B3;
			if(ib!=jb) return ib<jb;
			else return (ib&1) ? i.r>j.r : i.r<j.r;
		});
		int l=1,r=0;
		long long v=0;
		for(int i=1; i<=acnt; i++) {
			while(l>a[i].l) --l, v+=cc[col[l]], ++cc[col[l]];
			while(r<a[i].r) ++r, v+=cc[col[r]], ++cc[col[r]];
			while(l<a[i].l) --cc[col[l]], v-=cc[col[l]], ++l;
			while(r>a[i].r) --cc[col[r]], v-=cc[col[r]], --r;
			q[a[i].id].ans-=v;
		}
	}
}
char buf[1<<20],*p1,*p2;
#define fast_getchar() (((p1==p2)&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin))),*p1++)
int rd() {
	int s=0;
	char c=fast_getchar();
	while(c<48) c=fast_getchar();
	while(c>47) s=s*10+(c^48), c=fast_getchar();
	return s;
}
int main() {
	n=rd(),m=rd(),rt=rd();
	for(int i=1; i<n; i++) {
		int u=rd(),v=rd();
		G[u].push_back(v), G[v].push_back(u);
	}
	dfs(rt,0);
	for(int i=1; i<=n; i++) d[i]=G2[i].size();
	for(int i=1; i<=n; i++) sort(G2[i].begin(), G2[i].end(), cmp);
	dfs2(rt);
	for(int i=1; i<=m; i++) {
		q[i].l=rd(),q[i].r=rd(),q[i].x=rd();
		Q[q[i].x].emplace_back(i);
	}
	ATRI1();
	ATRI2();
	for(int i=1; i<=m; i++) printf("%lld\n",q[i].ans);
	return 0;
}
```
