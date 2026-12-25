一道较难的树剖题
~~为什么讨论区建议降蓝~~
### 一、转化问题
> 从 $x$ 节点运送到 $y$ 节点，每经过一条边，价值会减少 $T_i$ ，产生价值的 $D_i$ 倍的费用，且运送到时价值刚好为 $G$ 的费用.

题目中这个条件不好处理，将其转化为：
> 从 $y$ 节点运送到 $x$ 节点，每经过一条边，产生价值的 $D_i$ 倍的费用，价值会增加 $T_i$ ，且初始价值为 $G$ 的费用.

### 二、推式子

从 $x$ 节点运送到 $y$ 节点，且初始价值为 $v$，其产生的费用：
- $cost_v = cost_0 + v \times S_D$

其中 $cost_0$ 表示初始价值为 $0$ 时从 $x$ 节点运送到 $y$ 节点产生的费用，$S_D$ 表示从 $x$ 到 $y$ 的 $D_i$ 之和.

证明：在经过每个节点时，其价值都比初始是 $0$ 的情况下大 $v$ ，因此每个节点产生的费用都增加了 $D_i \times v$.

由此推出从 $x$ 节点经过 $y$ 节点再运送到 $z$ 节点总共产生的费用：

- $cost_{xz} = cost_{xy} + cost_{yz} + S_{T_{xy}} \times S_{D_{yz}}$

其中 $S_{T_{xy}}$ 从 $x$ 到 $y$ 的 $T_i$ 之和，$S_{D_{yz}}$ 表示从 $y$ 到 $z$ 的 $D_i$ 之和.

以上式子线段树加重链剖分可以直接维护.
### 三、实现
```cpp
#include<bits/stdc++.h>
#define int long long
#define N 100005
#define P 1000000007
using namespace std;

int n, g, q, D[N], T[N];

struct edge{int to, d, t, nex; } edge[2*N];
int head[N], tot;
void add(int x, int y, int d, int t) {
	edge[++tot]={y, d, t, head[x]};
	head[x]=tot;
}

int siz[N], par[N], dep[N], son[N];
void dfs1(int x, int f) {
	siz[x]=1, par[x]=f, dep[x]=dep[f]+1;
	for(int i=head[x]; i; i=edge[i].nex) {
		int y=edge[i].to, d=edge[i].d, t=edge[i].t;
		if(y==f) continue;
		D[y]=d, T[y]=t;
		dfs1(y, x);
		siz[x]+=siz[y];
		if(siz[y]>siz[son[x]]) son[x]=y;
	}
}
int dfn[N], top[N], inv[N], tim;
void dfs2(int x, int t) {
	dfn[x]=++tim, top[x]=t, inv[dfn[x]]=x;
	if(!son[x]) return;
	dfs2(son[x], t);
	for(int i=head[x]; i; i=edge[i].nex) {
		int y=edge[i].to;
		if(y==par[x] || y==son[x]) continue;
		dfs2(y, y);
	}
}

struct node{int lft, rgh, sumd, sumt; };
/*
lft表示从左向右走过区间，初始价值为0的费用
rgh表示从右向左走过区间，初始价值为0的费用
*/
void calc(node x, node y, node &z) {
	z.lft=((x.lft+y.lft)%P+x.sumt*y.sumd%P)%P;
	z.rgh=((x.rgh+y.rgh)%P+x.sumd*y.sumt)%P;
	z.sumd=(x.sumd+y.sumd)%P;
	z.sumt=(x.sumt+y.sumt)%P;
}

class segmentTree{
	private:
		node tr[N<<2];
		#define l(p) tr[p].lft
		#define r(p) tr[p].rgh
		#define d(p) tr[p].sumd
		#define t(p) tr[p].sumt
		#define mid ((s+t)>>1)
		int ls(int p) {return p<<1; }
		int rs(int p) {return p<<1|1; }
		void pushUp(int p) {
			calc(tr[ls(p)], tr[rs(p)], tr[p]);
		}
	public:
		void build(int p, int s, int t) {
			if(s==t) {
				d(p)=D[inv[s]], t(p)=T[inv[s]];
				return;
			}
			build(ls(p), s, mid);
			build(rs(p), mid+1, t);
			pushUp(p);
		}
		void modify(int p, int s, int t, int x, int d) {
			if(s==t) {t(p)=d; return; }
			if(x<=mid) modify(ls(p), s, mid, x, d);
			else modify(rs(p), mid+1, t, x, d);
			pushUp(p);
		}
		node query(int p, int s, int t, int l, int r) {
			if(l>r) return {0, 0, 0, 0};
			if(l<=s && t<=r) return tr[p];
			node x={0, 0, 0, 0}, y={0, 0, 0, 0}, z;
			if(l<=mid) x=query(ls(p), s, mid, l, r);
			if(r>mid) y=query(rs(p), mid+1, t, l, r);
			calc(x, y, z);
			return z;
		}
} seg;

void modify(int x, int y, int d) {
	seg.modify(1, 1, n, max(dfn[x], dfn[y]), d);
}

int query(int x, int y) {
	swap(x, y); //转化问题
	
	node ansx={0, 0, 0, 0}, ansy={0, 0, 0, 0};
	bool flag=0;
	while(top[x]!=top[y]) {
		if(dep[top[x]]<dep[top[y]])
			swap(x, y), swap(ansx, ansy), flag^=1;
		calc(seg.query(1, 1, n, dfn[top[x]], dfn[x]), ansx, ansx);
		x=par[top[x]];
	}
	if(dep[x]<dep[y])
		swap(x, y), swap(ansx, ansy), flag^=1;
	
	calc(seg.query(1, 1, n, dfn[y]+1, dfn[x]), ansx, ansx);
	if(flag) swap(x, y), swap(ansx, ansy);
	
	int ans=((((ansx.sumd+ansy.sumd)%P*g%P+ansx.rgh)%P+ansy.lft)%P+ansx.sumt*ansy.sumd%P)%P;
	//从y节点走到x节点，并且初始值为g的花费
	return ans;
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> g;
	int x, y, d, t;
	for(int i=1; i<n; ++i) {
		cin >> x >> y >> d >>t;
		add(x, y, d, t);
		add(y, x, d, t);
	}
	dfs1(1, 0);
	dfs2(1, 1);
	seg.build(1, 1, n);
	
	cin >> q;
	int opt;
	while(q--) {
		cin >> opt >> x >> y;
		if(opt) cout << query(x, y) << '\n';
		else {
			cin >> t;
			modify(x, y, t);
		}
	}
	return 0;
}
```
### 四、注意事项
- `query`函数中`calc(seg.query(1, 1, n, dfn[top[x]], dfn[x]), ansx, ansx);` 不要写反成 `calc(ansx, seg.query(1, 1, n, dfn[top[x]], dfn[x]), ansx);`.
- `node`节点记得初始化为`{0, 0, 0, 0}`.
