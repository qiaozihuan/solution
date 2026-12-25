题解摘自[做题记录](https://www.luogu.com.cn/article/8qahaaun)。

原来这叫整体 DP。

## 分析

考虑 DP。定义状态函数 $f_{i,j}$ 表示前 $i$ 个数，最后的 $j$ 个数大于 $b$ 的方案数。那么对于第 $i$ 个宿舍，有 $\max(0,r_i-\max(l_i-1,b))$ 种方案大于 $b$，$r_i-l_l+1-\max(0,r_i-\max(l_i-1,b))$ 种方案不超过 $b$。如果这个宿舍大于 $b$，有：$f_{i,j}=f_{i-1,j-1}\times \max(0,r_i-\max(l_i-1,b))$。如果不超过 $b$，显然连续大于 $b$ 的数量变成 $0$ 了，有：$f_{i,0}=\sum\limits_{j=0}^{a-1}f_{i-1,j}\times (r_i-l_i+1-\max(0,r_i-\max(l_i-1,b)))$。

不难发现，除了 $j=0$ 的情况，其它所有的转移方程都是整体往后移动 $1$ 然后乘上 $\max(0,r_i-\max(l_i-1,b))$。这里有个简单的做法，因为我们的 $j$ 是后 $j$ 个数的意思，所以可以视作距离 $i$ 为 $j$ 的一个位置。那么整体往后移动就可以看作是将 $[i-a+1,i-1]$ 的 DP 值整体乘上了 $\max(0,r_i-\max(l_i-1,b))$。然后 $i$ 这个位置的值为 $[i-a,i-1]$ 更新之前的值的和乘上 $r_i-l_i+1-\max(0,r_i-\max(l_i-1,b))$。

这个直接线段树维护可以做到 $O(n\log n)$。

## 代码

```cpp
il void up(int u){
	tr[u].s=(tr[ls(u)].s+tr[rs(u)].s)%p;
	return ;
}
il void down(int u){
	if(tr[u].tag==1) return ;
	tr[ls(u)].tag=tr[ls(u)].tag*tr[u].tag%p,
	tr[rs(u)].tag=tr[rs(u)].tag*tr[u].tag%p;
	tr[ls(u)].s=tr[ls(u)].s*tr[u].tag%p,
	tr[rs(u)].s=tr[rs(u)].s*tr[u].tag%p;
	return tr[u].tag=1,void(0); 
}
il void build(int u,int l,int r){
	tr[u].tag=1,tr[u].l=l,tr[u].r=r;
	if(l==r) return ;
	int mid=l+r>>1;
	build(ls(u),l,mid),build(rs(u),mid+1,r);
	return ;
}
il void modify1(int u,int x,int y){
	if(tr[u].l==tr[u].r) return tr[u].s=y,void(0);
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(x<=mid) modify1(ls(u),x,y);
	else modify1(rs(u),x,y);
	return up(u),void(0);
}
il void modify2(int u,int l,int r,int x){
	if(l>r) return ;
	if(tr[u].l>=l&&tr[u].r<=r){
		tr[u].tag=tr[u].tag*x%p,
		tr[u].s=tr[u].s*x%p;
		return ;
	}
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(l<=mid) modify2(ls(u),l,r,x);
	if(mid< r) modify2(rs(u),l,r,x);
	return up(u),void(0);
}
il int query(int u,int l,int r){
	if(tr[u].l>=l&&tr[u].r<=r) return tr[u].s;
	down(u);
	int mid=tr[u].l+tr[u].r>>1,sum=0;
	if(l<=mid) sum=(sum+query(ls(u),l,r))%p;
	if(mid< r) sum=(sum+query(rs(u),l,r))%p;
	return up(u),sum;
}

il void solve(){
	n=rd,a=rd,b=rd;
	build(1,0,n);
	modify1(1,0,1);
	for(re int i=1;i<=n;++i){
		int l=rd,r=rd;
		int x=max(0ll,r-max(l-1,b)),y=r-l+1-x;
		int sum=query(1,max(0ll,i-a),i-1);
		modify2(1,max(0ll,i-a+1),i-1,x);
		modify1(1,i,sum*y%p);
	}
	printf("%lld\n",query(1,max(0ll,n-a+1),n));
    return ;
}
```
