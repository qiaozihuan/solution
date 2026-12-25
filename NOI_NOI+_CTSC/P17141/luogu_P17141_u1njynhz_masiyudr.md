VP 做了 3h，尽力了。

提供一个好写的做法，一共 70 行。

对于给定的终点 $y$，设 $E_v$ 为从城市 $v$ 出发到达 $y$ 的期望耗时。

显然有 

$$E_v = \min\left(\min_{u \in N(v)} \{E_u\} + 1, 1 + \frac{1}{n} \sum_{w=0}^{n-1} E_w\right)$$

设 $P = 1 + \frac{1}{n} \sum_{w=0}^{n-1} E_w$。

由于移动是沿着最短路径进行的，走几步再随机显然不优，因此有：$$E_v = \min(dist(v, y), P)$$。

将 $P$ 中的 $E_w$ 替换，有 

$$P = 1 + \frac{1}{n} \sum_{w=0}^{n-1} \min(dist(w, y), P) $$

移项并整理


$$n P - \sum_{w=0}^{n-1} \min(dist(w, y), P) = n$$

我们只需要解出 $P$ 然后和 $dist(x,y)$ 取较小值即可得到答案。

设 $P$ 的整数部分为 $d$，即 $d \le P < d+1$。


方程就可以改写为
$$n P - \sum_{dist(w, y) \le d} dist(w, y) - \sum_{dist(w, y) > d} P  = n$$

设 $S_y(d)$ 表示到终点 $y$ 的距离 $\le d$ 的节点总数。

则
$$n P - \sum_{dist(w, y) \le d} dist(w, y) - (n - S_y(d)) P = n$$

可以解出
$$P = \frac{n + \sum_{dist(w, y) \le d} dist(w, y)}{S_y(d)}$$

定义 $V_j$ 表示到 $y$ 的距离**恰好**等于 $j$ 的节点数。

显然，距离 $\le d$ 的节点总数 $S_y(d) = \sum_{j=0}^{d} V_j$。

而距离之和可以写成

$$\sum_{dist(w, y) \le d} dist(w, y) = \sum_{j=0}^{d} (j \cdot V_j)=d \cdot S_y(d) - \sum_{j=0}^{d-1} S_y(j) $$。

定义 $SS_y(d) = \sum_{j=0}^{d-1} S_y(j)$。

则 
$$P = \frac{n + d \cdot S_y(d) - SS_y(d)}{S_y(d)}=d + \frac{n - SS_y(d)}{S_y(d)}$$

因为 $d$ 为 $P$ 整数部分，所以

$$d \le d + \frac{n - SS_y(d)}{S_y(d)} < d+1$$

化简

$$0 \le \frac{n - SS_y(d)}{S_y(d)} < 1$$

即

$$0 \le n - SS_y(d) < S_y(d)$$

左半边：$0 \le n - SS_y(d) \implies {SS_y(d) \le n}$

右半边：$n - SS_y(d) < S_y(d) \implies n < SS_y(d) + S_y(d)=SS_y(d+1)$。

因为 $SS_y(d)$ 随 $d$ 单调递增，所以满足条件的 $d$，必然是所有使得 $SS_y(d) \le n$ 成立的 $d$ 中的最大值。

显然 $SS_y(d)\ge \frac{d(d+1)}{2}$，所以我们发现 $d$ 为 $\sqrt{n}$ 级别。

那么我们枚举时间，从上一个时刻更新 $V$，$S$，与 $SS$，进而对于每个 $y$ 算出 $P$ 即可。

$V$ 的更新需要容斥一下。

时间复杂度 $O(n \sqrt{n}+q \log n)$，这个 log 是求 LCA。

可能需要一定的卡常。

~其实你但凡写一个欧拉序求 LCA 都不会被卡常，但是我不会写，如何呢？？？~

:::success[code]
[是 QOJ 目前的最短解。](https://qoj.ac/submission/2678930)
```
vector<int>ve,vc;
for(int i=0;i<m;i++) vis[y[i]]=1;
for(int i=0;i<n;i++)
{
	if(vis[i]) ve.push_back(i);
	F[i]=G[i]=ls[i]=1;
}
int tim=1;
while(ve.size())
{
	if(tim==1) for(int i=0;i<n;i++) nw[i]=deg[i];
	else
	{
		memset(nw,0,sizeof(int)*n); 
		for(int i=0;i<n-1;i++) nw[u[i]]+=ls[v[i]],nw[v[i]]+=ls[u[i]];
		for(int i=0;i<n;i++) nw[i]-=lt[i]*(deg[i]-(tim!=2));
	}
	for(int x:ve)
	{
		long long nf=F[x]+nw[x],ng=G[x]+nf;
		if(ng>n) ti[x]=tim,fz[x]=n+tim*nf-G[x],fm[x]=nf;
		else F[x]=nf,G[x]=ng,vc.push_back(x);
	}
	ve.swap(vc),vc.clear();
	memcpy(lt,ls,sizeof(int)*n),memcpy(ls,nw,sizeof(int)*n);
	tim++;
}
```
其中 $nw$ 为 $V$ 数组，$F$ 为 $S$ 数组，$G$ 为 $SS$ 数组，$ti$ 为 $d$ 数组。
:::
