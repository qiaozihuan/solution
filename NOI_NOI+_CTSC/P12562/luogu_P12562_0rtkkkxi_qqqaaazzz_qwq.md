将操作序列分块的思路，来自于 @xz001。

设块长为 $B$，那么我们每次一下子解决 $B$ 个操作，这些操作里面涉及到的修改点可以暴力扫，没有涉及到的修改点可以在解决这些询问之前预处理出来。复杂度 $\Theta(qB+\dfrac{qn}{B})$。

注意求两个点之间的距离要用欧拉序做到单次 $\Theta(1)$，而且预处理每个点到最近的激活点的距离是非常慢的（bfs/dfs 都是），我的写法 $B=1500$ 左右比较优。

还有就是要做到 $\Theta(n)$ 预处理，可接受复杂度路径最小值查询，树剖+线段树再合适不过了。

最终复杂度 $\Theta(qB+\dfrac{qn}{B}+q\log^2 n)$。

```cpp
#include <bits/stdc++.h>
#define FAST ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
#define TIAO cout << fixed << setprecision(15)
using namespace std;
/*
by qqqaaazzz

把操作分块。

很有趣的东西。

每 B 个询问一起解决。 
*/
int n,q;
vector<int> v[500010];
const int B = 1500;
int Z[500010];

struct Node{
	int op,x,y;
};
Node t[500010];
int idx;
int kk[500010];
int st[500010][22];

bool del[500010];
int dis2[500010];
int FA[500010],dpt[500010],dfn[500010],top[500010],sz[500010],hv[500010],cnt;
int lg[500010];

int H[500010],E[500010],NE[500010],oo;

void add(int x,int y){
	E[++oo] = y;
	NE[oo] = H[x];
	H[x] = oo;
}

inline int dis(int x,int y){
	int l = kk[x],r = kk[y];
	if(l>r) swap(l,r);
	const int e = lg[r-l+1];
	return dpt[x]+dpt[y]-2*min(st[l][e],st[r-(1<<e)+1][e]);
}

void dfs1(int d,int fa){
	dpt[d] = dpt[fa]+1;
	st[++idx][0] = dpt[d];
	kk[d] = idx;
	
	FA[d] = fa;
	sz[d] = 1;
	
	for (int tt=H[d];tt;tt=NE[tt]){
		int i = E[tt];
		if(i!=fa){
			dfs1(i,d);
			st[++idx][0] = dpt[d];
			sz[d] += sz[i];
			if(sz[i]>sz[hv[d]]) hv[d] = i;
		}
	}
}
void dfs2(int d,int fa){
	dfn[d] = ++cnt;
	top[d] = fa;
	if(hv[d]) dfs2(hv[d],fa);
	for (int tt=H[d];tt;tt=NE[tt]){
		int i = E[tt];
		if(i!=FA[d]&&i!=hv[d]) dfs2(i,i);
	}
}
struct Data{
	int l,r;
	int mi;
};
int A[500010];
struct Seg{
	Data t[2000010];
	void pushup(int d){
		t[d].mi = min(t[d*2].mi,t[d*2+1].mi);
	}
	void build(int d,int l,int r){
		t[d].l = l;
		t[d].r = r;
		if(l==r){
			t[d].mi = A[l];
			return;
		}
		int mid = (l+r)/2;
		build(d*2,l,mid);
		build(d*2+1,mid+1,r);
		pushup(d);
	}
	int query(int d,int l,int r){
		if(t[d].l>r||t[d].r<l) return 1e9;
		if(t[d].l>=l&&t[d].r<=r) return t[d].mi;
		return min(query(d*2,l,r),query(d*2+1,l,r));
	}
};
Seg tree;

int query(int x,int y){
	int res = 1e9;
	while(top[x]!=top[y]){
		if(dpt[top[x]]<dpt[top[y]]) swap(x,y);
		res = min(res,tree.query(1,dfn[top[x]],dfn[x]));
		x = FA[top[x]];
	}
	if(dfn[x]>dfn[y]) swap(x,y);
	res = min(res,tree.query(1,dfn[x],dfn[y]));
	return res;
}
int Q[2000010];
pair<int,int> Y[2000010];
int seq[2000010];

signed main()
{
	FAST;
	cin >> n >> q;
	for (int i=1;i<=n-1;i++){
		int x,y;
		cin >> x >> y;
		add(x,y);
		add(y,x);
		v[x].push_back(y);
		v[y].push_back(x);
	}
	lg[1] = 0;
	for (int i=2;i<=2*n;i++) lg[i] = lg[i/2]+1;
		
	dfs1(1,0);
	dfs2(1,1);
	
	for (int j=1;(1<<j)<=idx;j++){
		for (int i=1;i+(1<<j)-1<=idx;i++){
			st[i][j] = min(st[i][j-1],st[i+(1<<(j-1))][j-1]);
		}
	}
	for (int i=1;i<=q;i++){
		cin >> t[i].op >> t[i].x;
		if(t[i].op==2) cin >> t[i].y;
	}
	int uu = 0;
	for (int i=1;i<=n;i++){
		Y[i].first = uu+1;
		for (auto j : v[i]) seq[++uu] = j;
		Y[i].second = uu;
	}
	
	for (int i=1;(i-1)*B+1<=q;i++){
		int l = (i-1)*B+1,r = min(i*B,q);
		
		for (int j=1;j<=n;j++){
			del[j] = 0;
			dis2[j] = A[j] = 1e9;
		}
		vector<int> have;
		
		for (int j=l;j<=r;j++){
			if(t[j].op==1&&del[t[j].x]==0){
				del[t[j].x] = 1;
				have.push_back(t[j].x);
			}
		}
		int tl = 1,tr = 0;
		for (int j=1;j<=n;j++){
			if(!del[j]&&Z[j]){
				Q[++tr] = j;
				dis2[j] = 0;
			}
		}
		while(tl<=tr){
			int f = Q[tl];
			A[dfn[f]] = dis2[f];
			++tl;
			for (int tt=Y[f].first;tt<=Y[f].second;tt++){
				int i = seq[tt];
				if(dis2[f]+1<dis2[i]){
					dis2[i] = dis2[f]+1;
					Q[++tr] = i;
				}
			}
		}
		tree.build(1,1,n);
		for (int j=l;j<=r;j++){
			if(t[j].op==1) Z[t[j].x] ^= 1;
			else{
				//dis2 路径 min 和
				int ans = dis(t[j].x,t[j].y)+2*query(t[j].x,t[j].y);
				for (auto u : have) if(Z[u]) ans = min(ans,dis(u,t[j].x)+dis(u,t[j].y));
				if(ans<1e9) cout << ans << "\n";
				else cout << -1 << "\n";
			}
		}
	}
	return 0;
}
```
