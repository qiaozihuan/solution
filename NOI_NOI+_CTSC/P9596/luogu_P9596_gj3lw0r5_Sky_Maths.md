# 正文

**首先，我们先要得到一个结论。**

$$ans=\max\limits_{i=1}^{n} (\sum\limits_{j=1}^{i-1}[a_j>a_i])$$

根据冒泡排序，每轮对于每个前面有 $a_j>a_i$ 的 $i$，它都会往前一位，需要往前次数的最大值就是答案。

**考虑如何求这个值。**

可以先将序列映射到一个二维平面上，坐标为 $(i,A_i)$。对于每个 $i,A_i$，往前次数就是它的左上角的点的个数。可以用树套树维护最大值和区间加法。

但是我们换一个做法。

**考虑哪些点可能会贡献答案。**

右下角没有点的点。我们称其为后缀 $\min$ 点，即右边的所有点的 $A_j>A_i$。

现在再考虑将所有的点值都映射到一个 $1\sim n$ 的排列 $p$ 上。

对于后缀 $\min$ 点，左上角的点的个数为 $(n-p_i)-(n-i)=i-p_i$ 即上方的点的个数减去右上方点的个数。

对于非后缀 $\min$ 点，因为其不会贡献答案，我们只需要它的贡献不大于实际贡献即可，而上方点的个数不会变，但右上方，因为右边并不全都在它的上方，所以会偏大，而总的应该偏小。

**再考虑如何维护这个值。**

先将所有出现过的 $A_i$（包括询问和原来）离线下来离散化。

先考虑维护序列中的，可以开一棵线段树，当一个点（从左往右）加入时，它的 $i$ 已知，而 $1\sim p_i-1$ 上存在的个数就是当前序列中小于 $i$ 点的个数，可以线段树查询区间和。

加入当前点就是在 $p_i$ 上插入 $i-p_i$ 的值。

接下来考虑“动态”维护 $i-p_i$，当新加入一个点的时候，它在线段树上所有右边的点 $p_i+=1$，即 $(i-p_i)-=1$，若原本在序列上在该点的左边，一定不是后缀 $\min$ 点，多减不用考虑。

但还有删点，因为改变点值等价于删原来的点并加入一个新点。删点即消去它的贡献，将后面的全部 $-1$ 即可。

我记得**还有一个正确性证明**的，~~容我先咕着~~，作为课后练习（有时间补上，也可私信提醒我）。

## 关于正确性
对于每个点都视为后缀 $\min$ 后，非该类型的点的答案只会偏小不会偏大，该类型的是不会偏大或偏小的，且是求 $\max$，故可以维护，然后贡献相当于每个点刚进入时被前面所有贡献 $-1$，贡献给后面 $-1$，离开时撤回贡献，故贡献是可维护的。

# 代码
借鉴 @IntrepidStrayer 的，但是学校 OJ 上的。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i(l),i##end(r);i<=i##end;++i)
#define per(i,r,l) for(int i(r),i##end(l);i>=i##end;--i)
using namespace std;
namespace IntrepidStrayer {

#define gc getchar
#define mp make_pair
#define fi first
#define se second
#define lb lower_bound
#define ub upper_bound
#define pb push_back
#define eb emplace_back
#define ci const int

using ll = long long;
using db = double;
using pii = pair<int,int>;

void read(int &res) {
	res=0; char ch=gc(); bool f=0;
	while((ch<'0'||ch>'9') && ch!='-') ch=gc();
	if(ch=='-') f=1,ch=gc();
	while(ch<='9'&&ch>='0') res=res*10+ch-'0',ch=gc();
	if(f) res=-res;
}

ci N = 1e6 + 9;
ci M = N << 2;
ci inf = 1e9;

struct SGT {
	#define lc u<<1
	#define rc u<<1|1
	int mx[M],cnt[M],tag[M];
	void add(int u,int x) {
		mx[u]+=x;
		tag[u]+=x;
	}
	void pushdown(int u) {
		if(tag[u]) {
			add(lc,tag[u]);
			add(rc,tag[u]);
			tag[u]=0;
		}
	}
	void upd(int u) {
		mx[u]=max(mx[lc],mx[rc]);
		cnt[u]=cnt[lc]+cnt[rc];
	}
	void modify(int u, int l, int r, int a, int b,int x) {
		if(a<=l && r<=b) {
			add(u,x);
			return;
		}
		int mid = l + r >> 1;
		pushdown(u);
		if(a<=mid) modify(lc,l,mid,a,b,x);
		if(mid<b) modify(rc,mid+1,r,a,b,x);
		upd(u);
	}
	int query(int u,int l,int r,int a,int b) {
		if(a>b) return 0;
		if(a<=l&&r<=b) {
			return cnt[u];
		}
		int mid=(l+r)>>1,res=0;
		pushdown(u);
		if(a<=mid) res+=query(lc,l,mid,a,b);
		if(mid<b) res+=query(rc,mid+1,r,a,b);
		return res;
	}
	void insert(int u,int l,int r,int i,int x,int y) {
		if(l==r) {
			mx[u] = x;
			cnt[u] = y;
			return;
		}
		pushdown(u);
		int mid = (l+r)>>1;
		if(i<=mid) insert(lc,l,mid,i,x,y);
		else insert(rc,mid+1,r,i,x,y);
		upd(u);
	}
} tree;

int n,q,m;
int a[N];
pii Q[N],b[N];

int rnk(pii p) {
	return lb(b+1,b+m+1,p) - b;
}

void ins(int i) {
	int t = rnk(mp(a[i],i));
	tree.insert(1,1,m,t,i-(tree.query(1,1,m,1,t-1)+1),1);
	if(t < m) tree.modify(1,1,m,t+1,m,-1);
}

void ers(int i) {
	int t = rnk(mp(a[i],i));
	tree.insert(1,1,m,t,-inf,0);
	if(t<m) tree.modify(1,1,m,t+1,m,1);
}

void solve() {
	read(n); read(q);
	rep(i,1,n) {
		read(a[i]);
		b[i]=mp(a[i],i);
	}
	m=n;
	rep(i,1,q) {
		read(Q[i].fi); ++Q[i].fi; read(Q[i].se);
		b[++m] = mp(Q[i].se,Q[i].fi);
	}
	sort(b+1,b+m+1);
	m=unique(b+1,b+m+1)-b-1;
	tree.modify(1,1,m,1,m,-1e9);
	rep(i,1,n) ins(i);
	rep(i,1,q) {
		ers(Q[i].fi);
		a[Q[i].fi] = Q[i].se;
		ins(Q[i].fi);
		printf("%d\n",tree.mx[1]);
	}
}

}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	IntrepidStrayer::solve();
	return 0;
}

```
