比较有思维含量的题。

这题主要是发现一个性质，就是一个颜色一个颜色地归纳，最后的局面也一定是可完成的。

这就启示我们对于每个颜色分开来做，于是我们枚举颜色 $c\in [1,n-1]$，表示这是我们的第 $c$ 个要归纳的颜色，那么和 $c$ 颜色不同的就没用了，不妨改为 $0$，和 $c$ 相同的就改为 $1$。

我们的任务现在就是如何把这 $m$ 个 $1$ 改到同一个位置，需要合理运用这个空列。

这个时候就需要很聪明的想到，在这 $m$ 个 $1$ 摆放好之前，先使得 $n$ 列最顶端都放置上 $1$，然后直接移是简单的。

换句话说呢，就是使每列下面的都填上 $0$，这个本来看上去也是困难的，那如果说我们本来就有一个全都是 $0$ 的列呢？

那么事情就变得简单许多了，我们随意挑一列未“排序”的列出来，记 $1$ 的个数为 $cnt$，先把全 $0$ 列的 $cnt$ 个数移走，然后再对这一列进行拆分，把 $1$ 的放到全是 $0$ 的列上，把 $0$ 放分出来的 $cnt$ 个上。

这样我们就发现，原本全是 $0$ 的上面变成了我们所想要的样子，而我们分成的另外一列就变成了全是 $0$ 的一列。

于是我们只需构造全是 $0$ 的一列了，我们先“故技重施”把其中一列的 $0$ 提到最上面，然后由于 $1$ 的个数只有 $m$ 个，也就是我只要找两列，就一定会凑出来至少一整列的 $0$。所以我们直接把已经筛选出来的 $n-cnt$ 个 $0$ 摆到空位上，再找另外的一列（不能找一开始分出 $cnt$ 个的那一列是因为 $cnt$ 个里面 $0$ 或 $1$ 不确定可能不够），里面分出 $cnt$ 个 $0$ 就构造出了全 $0$ 列。

然后我们就**基本**做完了。但是我们发现剩 $2$ 个的时候，全 $0$ 列构造不了啊！怎么办呢。

还是可以先把 $0$ 提到上面，然后把 $0$ 全都放到空位上，最后把满的那一列分成 $0$ 和 $1$。

操作次数是好算的，第 $i$ 次有 $n-i+1$ 种颜色，所以是 $\sum_i (i+5)m$ 次，完全足够通过。

```cpp
int n, m, e, tmp;
int a[500][500], d[500], v[500];
int p[500], siz;
vector<pii> sol;
void rem(int x,int y) {
	a[y][++d[y]]=a[x][d[x]--];
	sol.eb(x,y);
}
signed main() {
	read(n, m); e=n+1;
	for (int i=1;i<=n;++i) for (int j=1;j<=m;++j) read(a[i][j]);
	for (int i=1;i<=n;++i) d[i]=m;
	for (int c=n;c>2;--c) {
		siz=0;
		for (int i=1;i<=n+1;++i) {
			if (v[i]) continue;
			if (d[i]) p[++siz]=i;
		} int cnt=0;
		for (int i=m;i;--i) cnt+=a[p[1]][i]==c;
		for (int i=1;i<=cnt;++i) rem(p[siz],e);
		for (int i=m;i;--i) if (a[p[1]][i]!=c) rem(p[1],e); else rem(p[1],p[siz]);
		for (int i=1;i<=m-cnt;++i) rem(e,p[1]);
		for (int i=m;i;--i) if (a[p[2]][i]!=c&&d[p[1]]<m) rem(p[2],p[1]); else rem(p[2],e);
		swap(p[2],e);
		for (int i=2;i<=siz;++i) {
			int q=0;
			for (int j=m;j;--j) q+=a[p[i]][j]==c;
			for (int j=1;j<=q;++j) rem(p[1],e);
			for (int j=m;j;--j) if (a[p[i]][j]!=c) rem(p[i],e); else rem(p[i],p[1]);
			swap(p[1],p[i]); swap(p[1],e);
		}
		for (int i=1;i<=siz;++i) {
			int q=0;
			for (int j=m;j;--j) if (a[p[i]][j]==c) ++q;
			for (int j=1;j<=q;++j) rem(p[i],e);
			for (int j=1;j<=q;++j) rem(p[1],p[i]);
		}
		v[e]=1; e=p[1];
	}
	siz=0;
	for (int i=1;i<=n+1;++i) {
		if (v[i]) continue;
		if (d[i]) p[++siz]=i;
	} int cnt=0;
	for (int i=1;i<=m;++i) cnt+=a[p[1]][i]==2;
	for (int i=1;i<=cnt;++i) rem(p[2],e);
	for (int i=m;i;--i) if (a[p[1]][i]!=2) rem(p[1],e); else rem(p[1],p[2]);
	for (int i=1;i<=m-cnt;++i) rem(e,p[1]);
	for (int i=1;i<=cnt;++i) rem(p[2],p[1]);
	for (int i=1;i<=cnt;++i) rem(e,p[2]);
	for (int i=1;i<=cnt;++i) rem(p[1],e);
	for (int i=m;i;--i) if (a[p[2]][i]!=2) rem(p[2],p[1]); else rem(p[2],e);
	write(sol.size());
	for (pii x:sol) {
		write(x.F,' '); write(x.S,'\n');
	}
	return 0;
}
```
