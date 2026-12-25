## 闲话

第一次自己想到一道黑题的题解，有点兴奋。~~而且似乎做法跟题解区的不太一样。~~

似乎并没有用到平面图的性质？

## 思路

我们先考虑假设我们求出了每条边会在什么时候断裂，这道题该怎么做，发现可以使用可撤销并查集然后整体二分做，那么现在的问题就是如何求出每条边什么时候断开。

注意到断开当且仅当一条边的两个点 $\Delta x^2+\Delta y^2+\Delta z^2 > l^2$，注意到无人机只会改变 $z$ 于是把原式改写成 $(z_1-z_2)^2 > t$，根据初中数学，如果已知 $z_2$ 那么 $(z_1-z_2)^2$ 会在 $z_1$ 最小或最大时取到最大，于是我们只要枚举两点中的一点的高度然后就可以用线段树树上二分来算出这条边的断裂时间。

可问题在于题目显然可以构造一个菊花图并且中间点动了 $k$ 次，此时如果随便选一个点会导致一直选到中间点导致一直枚举中间点以至于超时。

考虑一个非常启发式的想法，对于一条边枚举其被移动次数少的那个点，此时为了把时间卡满只能均匀移动，这样时间复杂度也是 $O(k \log k)$ 的，不妨假设有贡献的点有 $T$ 个，为了能够选到这些点，他们在边上的对点也至少需要跟它一样大，这些对点和有贡献的点中至少有 $T$ 个点不一样那么每个有贡献的点它的移动次数也是 $\frac{k}{T}$ 的，那么时间复杂度就是 $O(\frac{k}{T}\cdot T \log k)=O(k \log k)$。

那么这道题就做完了，时间复杂度为 $O(k\log^2 k)$ 瓶颈在整体二分。

## Code

注意线段树不要写错了，我因为写出了形如`minn=max(minn1,minn2)`的代码调了一个上午。

```cpp
#include <bits/stdc++.h>
#define int long long
#define maxn 500005
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
struct edge{int x,y,l,tim;}e[maxn*3];
struct delnode{int x,y,ysiz;}del[maxn];
struct ask{int x,y,tim;}e2[maxn];
struct height{int h,st,en;};
struct node1{
	int maxx,minn,tim;
}*tree1[maxn],allnode[5000005],*nowp;
int T,n,m,k,q,x,y,ans[maxn],now[maxn],fa[maxn],siz[maxn],dcnt;
pii p[maxn];
vector<height> v[maxn];
vector<pii> ed[maxn<<2];
int sqr(int x){return x*x;}
bool cmp(height a,height b){return (a.st < b.st);}
int find(int x){return (fa[x] == x ? x : find(fa[x]));}
void merge(int x,int y){
	x = find(x),y = find(y);
	if (x == y) return;
	if (siz[x] > siz[y]) swap(x,y);
	del[++dcnt] = {x,y,siz[y]},fa[x] = y,siz[y] += siz[x];
}
void init(int l,int r,int id,const vector<height> & v,node1 * e){
	if (l == r) e[id] = {v[l-1].h,v[l-1].h,v[l-1].st};
	else{
		int mid = l + (r - l >> 1);
		init(l,mid,id<<1,v,e),init(mid+1,r,id<<1|1,v,e);
		e[id].maxx = max(e[id<<1].maxx,e[id<<1|1].maxx);
		e[id].minn = min(e[id<<1].minn,e[id<<1|1].minn);
	}
}
int check(int x,int y,int l,node1 * e){
	return (max(sqr(y-e[x].minn),sqr(y-e[x].maxx)) > l);
}
int find(int l,int r,int ql,int qr,int x,int y,int id,node1 * e){
	if (l == r) return (check(id,x,y,e) ? e[id].tim : -1);
	int mid = l + (r - l >> 1),now = -1;
	if (ql <= l && r <= qr){
		if (check(id<<1,x,y,e)) return find(l,mid,ql,qr,x,y,id<<1,e);
		else return find(mid+1,r,ql,qr,x,y,id<<1|1,e);
	}else{
		if (ql <= mid && now==-1) now = find(l,mid,ql,qr,x,y,id<<1,e);
		if (qr > mid && now==-1) now = find(mid+1,r,ql,qr,x,y,id<<1|1,e);
		return now;
	}
}
void solve(int l,int r,int ql,int qr,int el,int er){
	if (ql > qr) return;
	if (l == r){
		for (int i = ql;i <= qr;i++) ans[e2[i].tim] = l;
		return;
	}
	int mid = l + (r - l >> 1),lstt = dcnt,emid = el-1,emid2 = ql-1;
	for (int i = el;i <= er;i++){
		if (mid <= e[i].tim) merge(e[i].x,e[i].y);
		else swap(e[++emid],e[i]);
	}
	for (int i = ql;i <= qr;i++)
		if (find(e2[i].x) != find(e2[i].y)) swap(e2[++emid2],e2[i]);
	solve(l,mid,ql,emid2,el,emid);
	while (dcnt > lstt){
		delnode tmp = del[dcnt--];
		fa[tmp.x] = tmp.x,siz[tmp.y] = tmp.ysiz;
	}
	solve(mid+1,r,emid2+1,qr,emid+1,er);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> T;
	while (T--){
		cin >> n;
		for (int i = 1;i <= n;i++) now[i] = 0,v[i].clear(),v[i].push_back({0,0,0}),fa[i] = i,siz[i] = 1;
		for (int i = 1;i <= n;i++) cin >> p[i].fi >> p[i].se;
		cin >> m;
		for (int i = 1;i <= m;i++){
			cin >> e[i].x >> e[i].y >> e[i].l;
			e[i].l = sqr(e[i].l)-sqr(p[e[i].x].fi-p[e[i].y].fi)-sqr(p[e[i].x].se-p[e[i].y].se);
		}
		cin >> k;
		for (int i = 1;i <= k;i++){
			cin >> x >> y;
			now[x] += y;
			v[x].back().en = i-1;
			v[x].push_back({now[x],i,0});
		}
		nowp = allnode;
		for (int i = 1;i <= n;i++){
			tree1[i] = nowp,nowp += (v[i].size()<<2)+2;
			init(1,v[i].size(),1,v[i],tree1[i]),v[i].back().en = k;
		}
		for (int i = 1;i <= m;i++){
			int l,r,t;e[i].tim = k;
			if (v[e[i].x].size() > v[e[i].y].size()) swap(e[i].x,e[i].y);
			for (height j : v[e[i].x]){
				l = upper_bound(v[e[i].y].begin(),v[e[i].y].end(),j,cmp)-v[e[i].y].begin();
				r = upper_bound(v[e[i].y].begin(),v[e[i].y].end(),(height){0,j.en,0},cmp)-v[e[i].y].begin();
				t = find(1,v[e[i].y].size(),l,r,j.h,e[i].l,1,tree1[e[i].y]);
				if (t != -1) e[i].tim = min(e[i].tim,max(t,j.st)-1);
			}
		}
		cin >> q;
		for (int i = 1;i <= q;i++) cin >> e2[i].x >> e2[i].y,e2[i].tim = i;
		solve(1,k+1,1,q,1,m);
		for (int i = 1;i <= q;i++) cout << (ans[i] == k+1 ? -1 : ans[i]) << "\n";
	}
	return 0;
}
```
