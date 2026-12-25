大家好由于我不会线段树合并，所以我写了启发式合并 + 平衡树。

首先对于每颗子树开平衡树维护排名、权值、原值、总和，那我们每插入一个点，首先按照点的原值 $a_i$ 分成小于和大于等于的两半 $A,B$，那么这个点的权值相当于 $a_i \times (size_A+1)$，这个点后面的 $size_B$ 个点每个点就要分别加上原值了。

考虑使用启发式合并优化每次暴力加入子树节点，每次都是小的子树加入大的子树的答案中，不难证明总共只会加入 $O(n \log n)$ 个节点。

于是总复杂度 $O(n \log^2 n)$。

```cpp
const int N = 5e5 + 19, mod = 1e9 + 7;
vector<int> G[N];
int a[N], dfn[N], out[N], rnk[N], cnt, n, rt[N], len, o[N];
int add(int x,int y) {
	if ((x += y) >= mod) x -= mod;
	return x;
}
struct FHQ_Treap {
	int t[N],son[N][2],val[N],sum[N],tag[N],stk[N],siz[N],top,ans[N],id,p[N];
	int newnode(int x,int y) {
		int u=top?stk[top--]:++id;
		t[u]=u;
		siz[u]=1; sum[u]=val[u]=x; ans[u]=p[u]=y;
		return u;
	}
	void clear(int x) {
		stk[++top]=x;
		son[x][0]=son[x][1]=val[x]=sum[x]=tag[x]=siz[x]=ans[x]=t[x]=p[x]=0;
	}
	void pushup(int x) {
		sum[x]=add(add(sum[son[x][0]],sum[son[x][1]]),val[x]);
		ans[x]=add(add(ans[son[x][0]],ans[son[x][1]]),p[x]);
		siz[x]=siz[son[x][0]]+siz[son[x][1]]+1;
	}
	void mktag(int x,int v) {
		if (!x) return ;
		tag[x]+=v;
		ans[x]=add(ans[x],1LL*v*sum[x]%mod); p[x]=add(p[x],1LL*v*val[x]%mod);
	}
	void pushdown(int x) {
		mktag(son[x][0],tag[x]);
		mktag(son[x][1],tag[x]);
		tag[x]=0;
	}
	void split(int u,int v,int &x,int &y) {
		if (!u) {
			x=y=0; return ;
		} pushdown(u);
		if (val[u]<=v) {
			x=u;
			split(son[u][1],v,son[u][1],y);
			pushup(x);
		} else {
			y=u;
			split(son[u][0],v,x,son[u][0]);
			pushup(y);
		}
	}
	int merge(int x,int y) {
		if (!x || !y) return x | y;
		pushdown(x); pushdown(y);
		if (t[x]<t[y]) {
			son[x][1]=merge(son[x][1],y);
			pushup(x);
			return x;
		} else {
			son[y][0]=merge(x,son[y][0]);
			pushup(y);
			return y;
		}
	}
	void go(int u) {
		o[++len]=val[u];
		if (son[u][0]) go(son[u][0]);
		if (son[u][1]) go(son[u][1]);
		clear(u);
	}
	void modify(int &rt,int v) {
		int A,B;
		split(rt,v-1,A,B);
		A=merge(A,newnode(v,1LL*v*(siz[A]+1)%mod));
		mktag(B,1);
		rt=merge(A,B);
	}
} t;
void dfs(int u,int fa) {
	rnk[dfn[u]=++cnt]=u; rt[u]=t.newnode(a[u],a[u]);
	for (const int v:G[u]) if (v^fa) {
		dfs(v,u);
	} out[u]=cnt;
} int ans=0;
void solve(int u,int fa) {
	for (const int v:G[u]) if (v^fa) solve(v,u);
	for (const int v:G[u]) if (v^fa) {
		if (t.siz[rt[u]]<t.siz[rt[v]]) swap(rt[u],rt[v]);
		t.go(rt[v]);
		for (int i=1;i<=len;++i) {
			t.modify(rt[u],o[i]);
		} len=rt[v]=0;
	}
	ans=add(ans,t.ans[rt[u]]);
}
signed main() {
	read(n);
	for (int i=1,u,v;i<n;++i) {
		read(u,v); G[u].eb(v); G[v].eb(u);
	} for (int i=1;i<=n;++i) read(a[i]);
	dfs(1,0); solve(1,0); write(ans);
	return 0;
}
```
