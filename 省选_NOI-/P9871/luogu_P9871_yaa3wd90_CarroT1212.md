24-10-22 upd：补充了一些细节。

以下的 $[l,r]$ 都表示 $[x_i-y_i+1,x_i]$。

### 解 1

首先是 $36$ 分的 DP：$dp_{i,j}$ 表示到第 $i$ 天时已经连续跑了 $j$ 天的最大能量值。则有

$$dp_{i,j}=\begin{cases}\max\limits_{o\le i-2,1\le p\le k}dp_{o,p}-d,&j=1\\dp_{i,j}=dp_{i-1,j-1}-d,&2\le j \le k\end{cases}$$

分别表示休息若干天后重新开跑和接上上一天的进度。至于吃饭，在 $i$ 等于某个 $r$ 的时候将 $j\ge l$ 的所有 $dp_{i,j}$ 加上 $v$ 即可。

继续优化。注意到 $dp_{i,j}=dp_{i-1,j-1}-d$ 这个式子，似乎非常适合进行整体处理。这相当于是 $i$ 每次加一，整个 DP 数组都向右平移一位后全部减 $d$，然后扔掉最右边超过 $k$ 的数，在左边塞一个 $\max\limits_{o\le i-2,1\le p\le k}dp_{o,p}-d$。

发现这个东西也可以转化成 DP 数组不动，起始点左移，每次空出来的一位用 $\max\limits_{o\le i-2,1\le p\le k}dp_{o,p}-d$ 补上。于是可以使用线段树维护：补起始点需要单点改+整体 $\max$，整体减 $d$ 和吃饭需要区间加，还挺好写。于是你获得了 $56$ 分。

又发现从某个 $l$ 起跑，正好跑到某个 $r$，不做无用功是最优的，于是你完全可以只考虑 $i=l_i$ 时的 $dp_{i,1}$ 和 $i=r_i$ 时候的 $dp_{i,j}$ 值。启用动态开点线段树仅在 $l_i,r_i$ 位置上进行统一维护即可。$100$ 到手。

$O(Tn\log V)$，但这个做法常数挺大，在 $10$ 组数据的压迫下似乎比较难飞过去，所以我写的是下面一种。

### 解 2

还有一种 DP 设法：$dp_{i,0}$ 表示只跑到第 $i$ 天，后面不跑时的最大能量值，$dp_{i,1}$ 为第 $i-1$ 天不跑，从 $i$ 开始时的最大能量值（单独拎出来方便表示用），$\operatorname{calc}(l,r)$ 表示跑第 $[l,r]$ 天能吃几次饭。则有

$$dp_{i,p}=\begin{cases}\max\limits_{i-j+1\le k}\{dp_{j,1}-(i-j+1)d+\operatorname{calc}(j,i)\},&p=0\\\max\limits_{o\le i-2}dp_{o,0},&p=1\end{cases}$$

$O(n^2)$ 预处理 $\operatorname{calc}(l,r)$ 并 DP 有 $36$，发现瓶颈在于 $dp_{i,0}$ 那坨东西过于丑了，考虑在线维护转移值，打包到 $dp_{i,1}$ 上处理（注意后面 $dp_{i,1}$ 的定义和暴力稍微有点差别，因为要在线维护所以把从 $i$ 开始的能量值也算上了）。

遍历天数，设现在是第 $i$ 天，相当于初始是 $dp_{i,1}=\max\limits_{o\le i-2}dp_{o,0}$，然后每过一天就把所有 $dp_{j,1}$ 减 $d$。$\operatorname{calc}$ 的维护就是如果遇到 $r=i$，那就把 $j$ 不大于这个 $r$ 对应的 $l$ 的所有 $dp_{j,1}$ 加上 $v$。同时改了之后 $dp_{i,0}=\max\limits_{i-j+1\le k} dp_{j,1}$。可以线段树，区间加、单点改、区间 $\max$ 有 $56$。

推广。$n\le 10^9$ 的话就不需要动态开点了，同解 1，直接把 $l_i,r_i$ 离散化出来，只计算这些位置上的值即可。

$O(Tn\log n)$，比上面一种做法容易过一些，写的丑的话需要做一些常数优化，比如下面的代码就通过懒标记下传不开单独函数压进了 1.95s。

```cpp
struct tB { int x,y,z; } a[N];
int type;
int n,m,k,d;
ll t[N<<2],tg[N<<2],dp[N],mx[N];
vector<pii > ch[N];
int lsh[N],nn;
int upb(int x) { return lower_bound(lsh+1,lsh+nn+1,x)-lsh; }
int lwb(int x) { return upper_bound(lsh+1,lsh+nn+1,x)-1-lsh; } // 离散化用的
void add(int p,int l,int r,int x,int y,ll z) {
	if (x<=l&&r<=y) return t[p]+=z,tg[p]+=z,vo;
	int mid=l+r>>1;
	if (tg[p]) t[p<<1]+=tg[p],t[p<<1|1]+=tg[p],tg[p<<1]+=tg[p],tg[p<<1|1]+=tg[p],tg[p]=0;
	if (x<=mid) add(p<<1,l,mid,x,y,z);
	if (y>mid) add(p<<1|1,mid+1,r,x,y,z);
	t[p]=max(t[p<<1],t[p<<1|1]);
}
ll que(int p,int l,int r,int x,int y) {
	if (x<=l&&r<=y) return t[p];
	int mid=l+r>>1; ll ret=-I;
	if (tg[p]) t[p<<1]+=tg[p],t[p<<1|1]+=tg[p],tg[p<<1]+=tg[p],tg[p<<1|1]+=tg[p],tg[p]=0;
	if (x<=mid) ret=max(ret,que(p<<1,l,mid,x,y));
	if (y>mid) ret=max(ret,que(p<<1|1,mid+1,r,x,y));
	return ret;
}
void mian() {
	scanf("%d%d%d%d",&n,&m,&k,&d);
	for (int i=1;i<=nn;i++) ch[i].clear();
	nn=0;
	for (int i=1;i<=m;i++)
		scanf("%d%d%d",&a[i].x,&a[i].y,&a[i].z),
		lsh[++nn]=a[i].x,lsh[++nn]=a[i].x-a[i].y+1;
	sort(lsh+1,lsh+nn+1),nn=unique(lsh+1,lsh+nn+1)-1-lsh;
	for (int i=1;i<=m;i++) ch[upb(a[i].x)].pb({a[i].y,a[i].z});
	memset(t,0,sizeof(t)),memset(tg,0,sizeof(tg));
	for (int i=1;i<=nn;i++) {
		add(1,0,nn,i,i,mx[lwb(max(lsh[i]-2,0))]-d);
		add(1,0,nn,0,i-1,-d*(lsh[i]-lsh[i-1]));
		for (pll j:ch[i]) add(1,0,nn,0,lwb(lsh[i]-j.first+1),j.second);
		dp[i]=que(1,0,nn,upb(max(lsh[i]-k+1,0)),i),mx[i]=max(mx[i-1],dp[i]);
	}
	printf("%lld\n",mx[nn]);
}
```

其它几个部分分的代码看[这里](https://www.luogu.com.cn/paste/e7yi37gl)。

提一句，这题的 B 性质理论上也需要数据结构维护解 2 里面的 DP 才能过，但是似乎由于宇宙射线的力量，你只需要对于每个吃饭区间看吃饭的能量值是否大于消耗的，完全不管 $k$ 的问题也可以得到官方数据的 $8$ 分。别问我怎么知道的。
