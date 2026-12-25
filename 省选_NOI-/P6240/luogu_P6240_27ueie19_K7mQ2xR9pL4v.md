如果直接对于每个询问做一遍 $O(nt)$ 的背包，那么复杂度是 $O(nmt)$ 的，会超时。

那有没有更强势的方法推荐一下呢？有的兄弟有的，发现询问显然可以离线，现在需要一些技巧巧妙地解决这种区间问题。

这个时候就需要引入猫树分治了，猫树分治的核心思想是，将区间 $[l,r]$ 分成 $[l,mid]$ 和 $[mid+1,r]$，直至 $l=r$。而将每个询问就会恰好变成一个跨越 $[l,r]$ 的 $mid$ 的询问 $L,R$。

那么我们以 $mid$ 开始往 $l$ 做背包，$mid+1$ 开始往 $r$ 做背包，那么跨过 $mid$ 的答案就可以是这两段拼接起来的答案。

处理好拼接就做完了。不难发现只有 $\log$ 层递归下去，那么复杂度就是 $O(nt \log n)$。

```cpp
const int N = 4e4 + 19, M = 2e5 + 19, L = 219;
int f[N][L], n, m, h[N], w[N], ans[M];
struct Query {
	int L, R, t, id;
} Q[M], tmp[M];
void solve(int l,int r,int pl,int pr) {
	if (pl>pr) return ;
	if (l==r) {
		for (int x=pl;x<=pr;++x) ans[Q[x].id]=Q[x].t<h[r]?0:w[r];
		return ;
	}
	int mid=(l+r)>>1;
	for (int i=mid;i>=l;--i) {
		for (int j=L-1;j>=0;--j) f[i][j]=(i==mid?0:f[i+1][j]);
		for (int j=L-1;j>=h[i];--j) smax(f[i][j],(i==mid?0:f[i+1][j-h[i]])+w[i]);
	}
	for (int i=mid+1;i<=r;++i) {
		for (int j=L-1;j>=0;--j) f[i][j]=(i==mid+1?0:f[i-1][j]);
		for (int j=L-1;j>=h[i];--j) smax(f[i][j],(i==mid+1?0:f[i-1][j-h[i]])+w[i]);
	}
	int ql=pl-1,qr=pr+1;
	for (int x=pl;x<=pr;++x) tmp[x]=Q[x];
	for (int x=pl;x<=pr;++x) {
		if (tmp[x].L>mid) Q[--qr]=tmp[x];
		else if (tmp[x].R<=mid) Q[++ql]=tmp[x];
		else {
			for (int j=0;j<=tmp[x].t;++j) smax(ans[tmp[x].id],f[tmp[x].L][j]+f[tmp[x].R][tmp[x].t-j]);
		}
	} solve(l,mid,pl,ql); solve(mid+1,r,qr,pr);
}
signed main() {
	read(n, m);
	for (int i=1;i<=n;++i) read(h[i]);
	for (int i=1;i<=n;++i) read(w[i]);
	for (int i=1;i<=m;++i) {
		read(Q[i].L,Q[i].R,Q[i].t); Q[i].id=i;
	} solve(1,n,1,m);
	for (int i=1;i<=m;++i) write(ans[i]);
	return 0;
}
```
