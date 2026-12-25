## 分析

正着不好做。倒着来呢？首先 $res_n=\sum\limits_{i=1}^{n}w_i$。假设我们现在有一些点，如果能够删去第 $i$ 个点使得 $k \to k-1$，那么有：$\sum\limits_{i=1}^{k}w_i - w_x -\sum\limits_{i=1}^{x-1}w_i < w_x$。也就是 $\sum\limits_{i=x+1}^{k}w_i < w_x$。显然的，我们删掉之后一定能将背包填满。所以我们需要找到最大的 $w_x$，满足 $w_x > \sum\limits_{i=x+1}^{k}w_i$。注意到 $n \le 5\times 10^5$，给了 $4s$。还有很显然的一点，满足条件 $w_x > \sum\limits_{i=x+1}^{k}w_i$ 的 $x$ 一定会在某个时刻后就一直满足，直到被删掉。那么我们用线段树维护区间 $w_x -\sum\limits_{i=x+1}^{k}w_i$ 的最大值，只要这个最大值 $>0$，就说明区间内存在满足的数。我们将这一轮新出现的满足的数全拿出来，放到大根堆里面。然后每次取堆顶删掉。由于一个数最多会被从线段树上拿一次，从堆里面删一次，所以时间复杂度 $O(n\log n)$。线段树需要支持区间求最大值，区间加。

## 代码

```cpp
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)

const int N=5e5+10,inf=1e18;
int n;
int w[N],s[N];
struct Tree{
	int l,r,mx,tag;
}tr[N<<2];
priority_queue<pii> qu;
int res[N];

il void up(int u){tr[u].mx=max(tr[ls(u)].mx,tr[rs(u)].mx);}
il void down(int u){
	tr[ls(u)].tag+=tr[u].tag,tr[rs(u)].tag+=tr[u].tag;
	tr[ls(u)].mx+=tr[u].tag,tr[rs(u)].mx+=tr[u].tag;
	return tr[u].tag=0,void(0);
}
il void build(int u,int l,int r){
	tr[u].l=l,tr[u].r=r;
	if(l==r) return tr[u].mx=w[l]-s[l+1],void(0);
	int mid=l+r>>1;
	build(ls(u),l,mid),build(rs(u),mid+1,r);
	return up(u),void(0);
}
il void modify(int u,int l,int r,int x){
	if(l>r) return ;
	if(tr[u].l>=l&&tr[u].r<=r){
		tr[u].tag+=x,
		tr[u].mx+=x;
		return ;
	}
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(l<=mid) modify(ls(u),l,r,x);
	if(mid< r) modify(rs(u),l,r,x);
	return up(u),void(0);
}
il void work(int u){
	if(tr[u].l==tr[u].r){
		if(tr[u].mx>0){
			qu.push({w[tr[u].l],tr[u].l});
			tr[u].mx=-inf;
		}
		return ;
	}
	down(u);
	if(tr[ls(u)].mx>0) work(ls(u));
	if(tr[rs(u)].mx>0) work(rs(u));
	return up(u),void(0);
}

il void solve(){
	n=rd;
	for(re int i=1;i<=n;++i) w[i]=rd;
	for(re int i=n;i>=1;--i) s[i]=s[i+1]+w[i];
	build(1,1,n),res[n]=s[1];
	for(re int i=n-1;i>=1;--i){
		work(1);
		pii u=qu.top();qu.pop();
		res[i]=res[i+1]-u.x;
		modify(1,1,u.y-1,u.x);
	}
	for(re int i=1;i<=n;++i) cout<<res[i]<<" ";
    return ;
}
```
