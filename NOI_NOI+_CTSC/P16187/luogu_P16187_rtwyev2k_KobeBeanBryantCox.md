# P16187 [LBA-OI R1 D] 单挑风云 题解

验题人题解。

[题目传送门](https://www.luogu.com.cn/problem/P16187)。

## 题意

多次询问，对一个区间算其所有子区间满足答案 $\le d$ 的个数，一个区间的答案定义为 $\min\limits_{i=l}^r\max\limits_{j=l}^r\{a_i \oplus a_j\}$，具体见题目描述。

## 思路

::::info[一]

我们定义命题 $P(i,j,d)$ 为“$a_i\oplus a_j$ 比 $d$ 为高的位置全部为 $1$”。

对于每组询问，考虑 $[l,r]$ 是否能对其产生贡献。

发现产生贡献的充要条件就是 $\forall i\in[l,r],\exists j\in[l,r]$ 满足 $P(i,j,d)$ 为真。

~~这个玩意可以用 01-trie 做，但是对本题帮助不大，在此不再赘述。~~

考虑固定这个 $d$，发现对于每个 $a_i$ 只有两个东西是有用的：

1. 它前面离它最近的满足 $P(i,j,d)$ 为真的 $a_j$。
2. 它后面离它最近的满足 $P(i,k,d)$ 为真的 $a_k$。

考虑直接对于每个 $d\in[0,W-1]$ 预处理处理出 $L_{i,d}$ 和 $R_{i,d}$ 分别表示上面两个有用的东西**的下标**。这一个可以用 01-trie 做到 $O(nW)$ 预处理，当然也可以使用一些 $O(nW\log n)$ 的奇技淫巧。

::::

::::info[二]

**最重要的部分！**

:::info[2.1]

对每个 $d\in[0,W-1]$ 单独做以下内容（因此接下来的表述，所有有下标为 $d$ 的数组均省略 $d$ 这一维）：

对询问离线，对右端点扫描线，**暂且不考虑怎么判断一个区间是否合法**。

考虑线段树历史和的技巧，假设我们扫到 $i$，我们在某数据结构 $S$ 的第 $k$ 个位置维护：合法区间 $[k,j]$ 的个数，其中 $k\le j\le i$。

考虑 $i$ 从 $i-1$ 变成 $i$ 时，整个 $S$ 产生什么变化。显然是那些 $[k,i]$ 合法的 $k$ 那个位置要 $+1$。

不考虑复杂度，我们对于每次 $i$ 从 $i-1$ 变成 $i$，都直接枚举每个位置 $k$，判断 $[k,i]$ 这个位置是否合法，合法就加一。

询问 $[l,r]$ 的时候，因为我们是扫描线，所以此时 $r=i$，显然对 $S$ 的 $[l,r]$ 区间求和就能得到答案。

由此我们可以知道 $S$ 可以用树状数组维护。**现在考虑怎么知道一个区间是否合法**。

:::

::::info[2.2]

扫到 $i$ 时，考虑对树状数组 $T$ 做如下事情：

1. 我们对 $T$ 的 $[L_i+1,i]$ 区间加 $1$，记做“加入”。
2. 对于 $R_k=i$ 的 $k$，我们把 $[L_k+1,k]$ 区间减 $1$，记做“删除”。

判断一个区间 $[a,i]$（右端点一定为 $i$，上文解释过）是否合法只需要判断 $T$ 中 $a$ 这个位置是否为 $0$。

  下面来解释**这么做为什么是对的**。

我们先前预处理出来 $L_i,R_i$，则一个**区间合法的充要条件**为 $\forall i\in[l,r]$，有 $l\le L_i$ 或者 $R_i \le r$。

考虑扫描线的过程，扫到 $i$，我们需要判断的区间形如 $[l,r]$，这里 $r=i$，原因上文解释了。

我们加入 $[L_i+1,i]$ 时，我们记 $j$ 为现在的 $i$。扫描线的过程中，对于所有 $i<R_j$，某个询问 $[l,i]$ 满足 $l\in[L_j+1,j]$ 时这个询问（或者说这个左端点）是不合法的，因为 $j$ 这个位置是**不满足充要条件**的。

但当 $i$ 往后移动到 $R_j$ 的时候，先前不满足充要条件的位置 $j$ 满足了 $R_j\le r$，所以要删除。

对于一个询问 $[l,i]$，若 $T$ 中 $l$ 这个位置不为 $0$，则说明这个左端点是不合法的，反之则合法。

这也解释了为什么判断一个区间 $[a,i]$ 是否合法只需要判断 $T$ 中 $a$ 这个位置是否为 $0$。

直接这样做复杂度是 $O(n^2W\log n)$（$n$ 和 $q$ 同阶）。

::::

::::info[三]

发现这个玩意类似矩形面积并（从左往右扫描线）：

我们发现在 $i$ 处加入 $[L_i+1,i]$，在 $R_i$ 处删除，这等价于在 $x\in[i,R_i-1],y\in[L_i+1,i]$ 的矩形。

思考我们做矩形面积并的时候是怎么做的。对于每一个 $x$ 算当前线段树内有多少个位置不为 $0$，然后答案加上这个值。

  现在是类似的，考虑先前的数据结构 $S$。**对于每个 $x$ 算当前线段树内有多少个位置为 $0$，对 $S$ 上这些位置 $+1$，区间查询 $S$**。

不难发现这个扫描线的线段树和 $S$ 要**同步维护**，否则并不能做到对每个线段树上为 $0$ 的位置在 $S$ 上 $+1$。

所以这个 $S$ 相当于就是扫描线的线段树的一个 tag，发现这个 tag 是可以维护的。

::::

做完了，时间复杂度 $O(nW\log n)$。

## AC 代码

说这么多实际上代码实现并不复杂。

::::success[code]

```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
int in()
{
	int k=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
	return k*f;
}
typedef long long ll;
void out(ll x)
{
	if(x<0)putchar('-'),x=-x;
	if(x<10)putchar(x+'0');
	else out(x/10),putchar(x%10+'0');
}
const int N=1e5+5,V=31;
int n,m,w;
struct Seg
{
	struct node{int tag,cnt,len;ll sum;}tr[N<<2];
	#define lc (x<<1)
	#define rc (x<<1|1)
	void set(int x,int v){if(!tr[x].cnt)tr[x].tag+=v,tr[x].sum+=1ll*v*tr[x].len;}
	void pushup_seg(int x,int l,int r)
	{
		if(!tr[x].cnt)
			if(l==r)tr[x].len=1;
			else tr[x].len=tr[lc].len+tr[rc].len;
		else tr[x].len=0;
	}
	void pushup_ans(int x){tr[x].sum=tr[lc].sum+tr[rc].sum;}
	void pushdown(int x){set(lc,tr[x].tag),set(rc,tr[x].tag),tr[x].tag=0;}
	void build(int x,int l,int r)
	{
		if(l==r)return tr[x].len=1,void();
		int mid=(l+r)>>1;
		build(lc,l,mid),build(rc,mid+1,r),pushup_seg(x,l,r);
	}
	void modify_seg(int x,int l,int r,int v,int ll=1,int rr=n)
	{
		if(l<=ll&&rr<=r)return tr[x].cnt+=v,pushup_seg(x,ll,rr),void();
		int mid=(ll+rr)>>1;pushdown(x);
		if(l<=mid)modify_seg(lc,l,r,v,ll,mid);
		if(r>mid)modify_seg(rc,l,r,v,mid+1,rr);
		pushup_seg(x,ll,rr);
	}
	void modify_ans(int x,int l,int r,int v,int ll=1,int rr=n)
	{
		if(l<=ll&&rr<=r)return set(x,v);
		int mid=(ll+rr)>>1;pushdown(x);
		if(l<=mid)modify_ans(lc,l,r,v,ll,mid);
		if(r>mid)modify_ans(rc,l,r,v,mid+1,rr);
		pushup_ans(x);
	}
	ll query(int x,int l,int r,int ll=1,int rr=n)
	{
		if(l<=ll&&rr<=r)return tr[x].sum;
		int mid=(ll+rr)>>1;long long ans=0;pushdown(x);
		if(l<=mid)ans+=query(lc,l,r,ll,mid);
		if(r>mid)ans+=query(rc,l,r,mid+1,rr);
		return ans;
	}
}T[V];
struct trie
{
	int e[N*V][2],las[N*V],tot=0;
	void insert(int x,int a[],int id)
	{
		for(int i=w,f=0,p=0,q=0;i>=0;i--)
		{
			int d=(x>>i)&1;
			if(!e[p][d])e[p][d]=++tot;
			p=e[p][d];
			if(!e[q][d^1])f=1;
			if(!f)q=e[q][d^1],a[i]=las[q];
			las[p]=id;
		}
	}
	void clear(){for(int i=0;i<=tot;i++)e[i][0]=e[i][1]=las[i]=0;tot=0;}
}Y;
int l[N][V],r[N][V],a[N];ll ans[N];
struct edge{int l,r,v;};vector<edge>scan[V][N];
struct que{int l,d,id;};vector<que>q[N];
int main()
{
	n=in(),m=in(),w=in()-1;
	for(int i=1;i<=n;i++)a[i]=in();
	for(int i=0;i<=w;i++)T[i].build(1,1,n);
	Y.clear();for(int i=1;i<=n;i++)Y.insert(a[i],l[i],i);
	Y.clear();for(int i=n;i>=1;i--)Y.insert(a[i],r[i],i);
	for(int i=1;i<=n;i++)
		for(int j=0;j<=w;j++)
		{
			scan[j][i].push_back({l[i][j]+1,i,1});
			scan[j][r[i][j]].push_back({l[i][j]+1,i,-1});
		}
	for(int i=1;i<=m;i++)
	{
		int l=in(),r=in(),d=in();
		if(d==w)ans[i]=1ll*(r-l+1)*(r-l+2)/2;
		else q[r].push_back({l,d+1,i});
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<=w;j++)
			for(auto f:scan[j][i])T[j].modify_seg(1,f.l,f.r,f.v);
		for(int j=0;j<=w;j++)T[j].modify_ans(1,1,i,1);
		for(auto f:q[i])ans[f.id]=T[f.d].query(1,f.l,i);
	}
	for(int i=1;i<=m;i++)out(ans[i]),putchar('\n');
	return 0;
}
```

::::
