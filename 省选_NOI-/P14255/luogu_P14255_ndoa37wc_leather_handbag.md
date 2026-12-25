## 思路

### 暴力

设 $f_{i,j}$ 表示起点为 $i$，终点为 $j$ 的列车是否被停开，暴力维护即可，时间复杂度 $O(Tn^2m)$。

### 优化

发现一个性质，因为修改操作是直接修改一个区间的所有子区间，所以如果如果某个区间被停开了，则其所有子区间都停了，如果没有被停开，则包含其的所有区间都不停，那么对于所有终点为 $i$ 的列车，停开的一定是从 $i$ 往前的一个连续段。

那么我们就可以设 $f_i$ 表示终点为 $i$ 的列车，没有被停开的位置，以这个位置之前为起点的列车都没被停开，之后到终点 $i$ 的起点的列车都被停开了。

那么在修改的时候，我们可以在区间内枚举终点，更新 $f_i=\min(f_i,l-1)$。

在询问的时候，枚举所有在 $r$ 之后的终点，找到在 $l$ 之前，且离 $l$ 最近的没有停的起点，即 $ans=\max_{i=r}^n f_i[f_i\le l]$。

时间复杂度 $O(Tnm)$。

### 正解

发现 $f_i$ 必定是单调不降的，所以要考虑两类有效列车：

1. 列车 $[f[r],r]$ 中 $f[r]\le x$，此时 $l$ 取 $f[r]$，花费 $p[r]-p[f[r]]$。
2. 列车 $[f[r],r]$ 中 $f[r] > x$，此时 $l$ 取 $x$，花费 $p[r]-p[x]$。

考虑用线段树维护最大值，最小值和最小花费。修改的时候，如果 $x$ 比最小值小，则不用修改，如果 $x$ 比最大值大，则可以直接用 $x$ 更新整个区间，否则部分大，部分，下传区间即可。

对于查询，因为 $f_i$ 单调不降，于是考虑在线段树上二分，二分出两类的分界点，也就是最大的 $k$，使得 $f_k\le x$，可以得到两个答案，一个是 $k$ 的 $p_k-p_{f_k}$，一个是 $k+1$ 的 $p_k-p_l$。

```cpp
int n,m,f[N],a[N],op,l,r,ans;
struct tree{int l,r,mx,mi,v,add;}t[N<<2];
void push_up(int p){
	t[p].v=min(t[ls(p)].v,t[rs(p)].v);
	t[p].mi=min(t[ls(p)].mi,t[rs(p)].mi);
	t[p].mx=max(t[ls(p)].mx,t[rs(p)].mx);
}
void push_down(int p){
	if(t[p].add){
		t[ls(p)].add=t[rs(p)].add=t[p].add;
		t[ls(p)].mi=t[rs(p)].mi=t[p].add;
		t[ls(p)].mx=t[rs(p)].mx=t[p].add;
		t[ls(p)].v=a[t[ls(p)].l]-t[p].add;
		t[rs(p)].v=a[t[rs(p)].l]-t[p].add;
		t[p].add=0;
	}
}
void update(int p,int l,int r,int d){
	if(d>=t[p].mx) return;
	if(t[p].l>=l&&t[p].r<=r&&d<=t[p].mi){
		t[p].add=t[p].mi=t[p].mx=d;
		t[p].v=a[t[p].l]-d;return;
	}
	push_down(p);int mid=(t[p].l+t[p].r)>>1;
	if(l<=mid) update(ls(p),l,r,d);
	if(r>mid) update(rs(p),l,r,d);
	push_up(p);
}
int bound(int k,int n){
	if(t[1].mx<=k) return n;
	int p=1,l=1,r=n;
	while(l<r){
		push_down(p);
		int mid=(l+r)>>1;
		if(t[ls(p)].mx<=k) l=mid+1,p=rs(p);
		else r=mid,p=ls(p);
	}
	return l-1;
}
int query(int p,int l,int r){
	if(t[p].l>=l&&t[p].r<=r) return t[p].v;
	push_down(p);int mid=(t[p].l+t[p].r)>>1,res=INF;
	if(l<=mid) res=min(res,query(ls(p),l,r));
	if(r>mid) res=min(res,query(rs(p),l,r));
	return res;
}
void build(int p,int l,int r){
	t[p]={l,r,0,0,INF};
	if(l==r){t[p].v=0,t[p].mi=t[p].mx=a[l];return;}
	int mid=(l+r)>>1;
	build(ls(p),l,mid);
	build(rs(p),mid+1,r);
	push_up(p);
}
void slove(){
	read(n,m);a[0]=-INF;
	rep(i,1,n) read(a[i]);
	build(1,1,n);
	rep(i,1,m){
		read(op,l,r);
		if(op==1) update(1,l,r,a[l-1]);
		else{
			ans=INF;
			int k=bound(a[l]-1,n);
			if(k<r){put(a[r]-a[l]);continue;}
			ans=min(ans,query(1,r,k));
			if(k<n) ans=min(ans,a[k+1]-a[l]);
			if(ans<=a[n]-a[1]) put(ans);
			else put("-1");
		}
	}
}
signed main(){
	int T;read(T);
	while(T--) slove();
	return 0;
}
```
