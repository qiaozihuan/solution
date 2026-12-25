题解摘自 [CSP2024 前做题情况](https://www.luogu.com.cn/article/3yyu431w)。

## 分析

考虑势能线段树。

不难发现，当 $V=5\times 10^5$ 时，小Y 喜欢的数只有 $5$ 个。这里使用两种势能，第一种表示 $x$ 这个数可能成为小Y 喜欢的数的势能，第二种表示 $x$ 这个数达到 $V$ 的势能。

对于区间加法操作。我们令 $nxt_i$ 表示 $i$ 与第一个比 $i$ 大且是小Y 喜欢的数的差。对于每个节点，维护 $mit$ 表示该节点维护的区间中 $nxt_x$ 最小的值。进行分类讨论：

1. $mit > x$。此时势能无影响，且对答案无影响。直接做区间加法即可。
2. $mit \le x$。此时区间总势能至少减 $len$。下传继续维护区间加法。

对于区间乘法操作。每个数的初始势能不大于 $\log V$，一个区间的总势能至少减 $len$。下传继续维护区间乘法。

对于区间覆盖操作。该操作将会使一个区间的两种势能统一，且恢复原来的势能需要 $O(n)$ 的代价。直接进行区间覆盖即可。在这里，对于一个区间所有数都相同的时候，加法操作和乘法操作均能够将该区间视做单点，所以无需下传维护。

对于区间询问。我们因为 $mit \ge 0$，我们记录每个点维护的区间中 $nxt_x=mit$ 的数量，记为 $cnt$。当该点的 $mit=0$ 时，答案即为 $cnt$。否则为 $0$。

根据势能分析，该算法的时间复杂度为 $O(n\log V)$。

## 代码

```cpp
il void up(int u){
	tr[u].mx=max(tr[ls(u)].mx,tr[rs(u)].mx);
	tr[u].mi=min(tr[ls(u)].mi,tr[rs(u)].mi);
	tr[u].mit=min(tr[ls(u)].mit,tr[rs(u)].mit);
	tr[u].cnt=(tr[u].mit==tr[ls(u)].mit)*tr[ls(u)].cnt+(tr[u].mit==tr[rs(u)].mit)*tr[rs(u)].cnt;
	return ;
}
il void down(int u){
	if(tr[u].tag_cov){
		tr[ls(u)].mx=tr[ls(u)].mi=tr[u].tag_cov;
		tr[ls(u)].mit=nxt[tr[u].tag_cov];
		tr[ls(u)].cnt=(tr[ls(u)].r-tr[ls(u)].l+1);
		tr[ls(u)].tag_cov=tr[u].tag_cov;
		tr[ls(u)].tag_add=0;
		
		tr[rs(u)].mx=tr[rs(u)].mi=tr[u].tag_cov;
		tr[rs(u)].mit=nxt[tr[u].tag_cov];
		tr[rs(u)].cnt=(tr[rs(u)].r-tr[rs(u)].l+1);
		tr[rs(u)].tag_cov=tr[u].tag_cov;
		tr[rs(u)].tag_add=0;		
		tr[u].tag_cov=0;
	}
	if(tr[u].tag_add){
		tr[ls(u)].mx+=tr[u].tag_add,tr[ls(u)].mi+=tr[u].tag_add;
		tr[ls(u)].mit-=tr[u].tag_add;
		tr[ls(u)].tag_add+=tr[u].tag_add;
		
		tr[rs(u)].mx+=tr[u].tag_add,tr[rs(u)].mi+=tr[u].tag_add;
		tr[rs(u)].mit-=tr[u].tag_add;
		tr[rs(u)].tag_add+=tr[u].tag_add;	
		tr[u].tag_add=0;	
	}
	return ;
}
il void build(int u,int l,int r){
	tr[u].l=l,tr[u].r=r;
	if(l==r){
		tr[u].mx=tr[u].mi=a[l];
		tr[u].mit=nxt[a[l]];
		tr[u].cnt=1;
		tr[u].tag_cov=tr[u].tag_add=0;
		return ;
	}
	int mid=l+r>>1;
	build(ls(u),l,mid),build(rs(u),mid+1,r);
	up(u);
	return ;
}
il void modify_add(int u,int l,int r,int x){
	if(tr[u].l>=l&&tr[u].r<=r){
		if(tr[u].mit>x){
			tr[u].mit-=x;
			tr[u].tag_add+=x;
			tr[u].mi+=x,tr[u].mx+=x;
			return ;
		}
		if(tr[u].mi==tr[u].mx){
			tr[u].mi+=x,tr[u].mx+=x;
			tr[u].tag_cov=tr[u].mi;
			tr[u].tag_add=0;
			tr[u].mit=nxt[tr[u].tag_cov];
			tr[u].cnt=(tr[u].r-tr[u].l+1);
			return ;
		}
	}
	if(tr[u].l==tr[u].r){
		if(tr[u].mit>x){
			tr[u].mit-=x,
			tr[u].tag_add+=x;
			tr[u].mi+=x,tr[u].mx+=x;
			return ;
		}
		tr[u].mi+=x,tr[u].mx+=x;
		tr[u].tag_cov=tr[u].mi;
		tr[u].tag_add=0;
		tr[u].mit=nxt[tr[u].tag_cov];
		tr[u].cnt=(tr[u].r-tr[u].l+1);	
		return ;	
	}
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(l<=mid) modify_add(ls(u),l,r,x);
	if(mid< r) modify_add(rs(u),l,r,x);
	up(u);
	return ;
}
il void modify_mul(int u,int l,int r,int x){
	if(x==1) return ;
	if(tr[u].l>=l&&tr[u].r<=r){
		if(tr[u].mi==tr[u].mx){
			tr[u].mi*=x,tr[u].mx*=x;
			tr[u].tag_cov=tr[u].mi;
			tr[u].tag_add=0;
			tr[u].mit=nxt[tr[u].tag_cov];
			tr[u].cnt=(tr[u].r-tr[u].l+1);
			return ;			
		}
	}
	if(tr[u].l==tr[u].r){
		tr[u].mi*=x,tr[u].mx*=x;
		tr[u].tag_cov=tr[u].mi;
		tr[u].tag_add=0;
		tr[u].mit=nxt[tr[u].tag_cov];
		tr[u].cnt=(tr[u].r-tr[u].l+1);
		return ;			
	}
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(l<=mid) modify_mul(ls(u),l,r,x);
	if(mid< r) modify_mul(rs(u),l,r,x);
	up(u);
	return ;
}
il void modify_cov(int u,int l,int r,int x){
	if(tr[u].l>=l&&tr[u].r<=r){
		tr[u].tag_cov=x;
		tr[u].tag_add=0;
		tr[u].mi=tr[u].mx=x;
		tr[u].mit=nxt[x];
		tr[u].cnt=(tr[u].r-tr[u].l+1);
		return ;
	}
	down(u);
	int mid=tr[u].l+tr[u].r>>1;
	if(l<=mid) modify_cov(ls(u),l,r,x);
	if(mid< r) modify_cov(rs(u),l,r,x);
	up(u);
	return ;
}
il int query(int u,int l,int r){
	if(tr[u].l>=l&&tr[u].r<=r) return tr[u].cnt*(tr[u].mit==0);
	down(u);
	int mid=tr[u].l+tr[u].r>>1,sum=0;
	if(l<=mid) sum+=query(ls(u),l,r);
	if(mid< r) sum+=query(rs(u),l,r);
	up(u);
	return sum;
}
```
