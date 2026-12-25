### 询问次数 $n^2$

只要把所以可能的问题都问一遍就好了。

### 查询区间 max

考虑到我们如果要求 $[l,r]$ 的 max ，可以先问出它的次小值（设位置是 nxmax ），然后在询问 $[l,nxmax]$ 和 $[nxmax,r]$ 的次小值，如果最大值在其中一个区间，那么问出来的答案和整个的答案相同，递归求解即可。

```c++
int Max(int l,int r)
{
	if(l==r) return l;
	int nxmax=query(l,r);
	if(nxmax==l) return Max(l+1,r);
	if(nxmax==r) return Max(l,r-1);
	int lmax=query(l,nxmax),rmax=query(nxmax,r);
	if(nxmax==lmax) return Max(l,nxmax-1);
	else return Max(nxmax+1,r);
}
```

### 正解

考虑上面的暴力有那些无效询问。

> 把区间 $[l,r]$ 抽象成矩形， $[l,r]$ 对应的答案在矩形的 $(l,r)$ ，我们考虑一个数什么时候会成为最大值，显然是她和最大值同时出现的时候，那么我们设 $pre_{j,i}$ 表示在 $i$ 之前第 $j$ 个比 $i$ 大的数（从后往前）， $nxt_{j,i}$ 表示在 $i$ 之后第 $j$ 个比 $i$ 大的数（从前往后），那么一个位置 $i$ 成为 $[l,r]$ 的答案当且仅当 $pre_{2,i} < l \le pre_{1,i} \land i \le r < nxt_{1,i}$ 或 $pre_{1,i} < l \le i \land nxt_{1,i} \le r < nxt_{2,i}$ 。

考虑如何填充矩形。

> 递归求解，设 `Fill(l,r,mx)` 表示要填所有在 $[l,r]$ 内的区间，而且这个区间的最大值是 mx，那么我们询问出这个区间的次小值位置，然后填充所有答案是这个次小值位置的区间，接着递归把不是这个次小值的区间答案填充即可（容易发现这个 mx 的可以不再查询这个区间的 max 就直接下传，因为子区间的 mx 只有可能是最小值或者次小值）。

```c++
void Fill(int l,int r,int maxx)
{
	if(vis[l][r]||l>=r) return ;
	vis[l][r]=1;
	int nxmax=query(l,r),x=min(maxx,nxmax),y=max(maxx,nxmax);
	for(int i=l;i<=x;i++)
	{
		for(int j=y;j<=r;j++)
		{
			ans[i][j]=nxmax;
		}
	}
	Fill(l,y-1,x);
	Fill(x+1,r,y);
}

```
