题解摘自[做题记录](https://www.luogu.com.cn/article/xbpjecpf)。

## 分析

性质见 AT_joisc2016_h。

有个很简单的性质，我们对于一个区间 $[l,r]$，$x$ 放进去跑，那么 $x$ 最后会变成区间最小值。然后改变的数每次是变成当前的队列里的最小值。证明简单，模拟即可。

那么对于一个询问 $\sum\limits_{i=l}^{r} a_i$，我们拆成两个前缀的查询。对于一个查询 $\sum\limits_{i=1}^{k} a_i$ 的问题，因为每次修改相当于是把 $x$ 放进去，然后和 $a_1\sim a_k$ 一起跑，得到一个最小值。那么前 $i$ 次操作，我们就相当于是将 $x_1,x_2,\dots,x_i$ 和 $a_1\sim a_k$ 放一起，然后删去了前 $i$ 小的数。

现在就只需要维护一个前缀和当前 $x$ 合起来的前 $i$ 小数的和了。首先想到二分，对于一个答案 $mid$，如果它们分别不大于 $mid$ 的数不小于 $i$，说明答案不超过 $mid$。反之同理。因为 $x$ 的范围和 $a_i$ 的范围相同，而它们相互独立。所以可以直接搞个形如树上二分的东西，只是两棵树同时二分。其中一棵是 $a_1 \sim a_k$ 的树，一棵是 $x$ 的树。这样能做到 $O(n\log n)$。

## 代码

```cpp
il void up(int s,int u){
	tr[s][u].siz=tr[s][ls(s,u)].siz+tr[s][rs(s,u)].siz;
	tr[s][u].sum=tr[s][ls(s,u)].sum+tr[s][rs(s,u)].sum;
	return ;
}
il void modify(int &u,int l,int r,int x,int s){
	if(s==0) tr[s][++idx]=tr[s][u],u=idx;
	else if(!u) u=++idx;
	if(l==r) return ++tr[s][u].siz,tr[s][u].sum+=l,void(0);
	int mid=l+r>>1;
	if(x<=mid) modify(ls(s,u),l,mid,x,s);
	else modify(rs(s,u),mid+1,r,x,s);
	return up(s,u),void(0);
}
il int query(int u,int u_,int l,int r,int k){
	if(!k) return 0;
	if(!u&&!u_) return debug(),0;
	if(l==r) return k*l;
	int mid=l+r>>1;
	if(tr[0][ls(0,u)].siz+tr[1][ls(1,u_)].siz>=k) return query(ls(0,u),ls(1,u_),l,mid,k);
	return tr[0][ls(0,u)].sum+tr[1][ls(1,u_)].sum+query(rs(0,u),rs(1,u_),mid+1,r,k-(tr[0][ls(0,u)].siz+tr[1][ls(1,u_)].siz));
}
il int work(int k,int x){
	return s[k]+s_-query(root[k],Root,1,n,x);
}

il void solve(){
	n=rd,m=rd;
	for(re int i=1;i<=n;++i){
		a[i]=rd,s[i]=a[i]+s[i-1];
		modify(root[i]=root[i-1],1,n,a[i],0);
	}
	for(re int i=1;i<=m;++i){
		int x=rd,l=rd,r=rd,sum=0;
		s_+=x,modify(Root,1,n,x,1);
		printf("%lld\n",work(r,i)-work(l-1,i));
	}
    return ;
}
```
