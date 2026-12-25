NOIP 模拟赛教练把它放 T4，神 [mf](https://www.luogu.com.cn/user/1284088) [T2](https://www.luogu.com.cn/problem/P9478) 切太久，导致没来得及开出这道题，只拿到 20pts。因此难度在于有足够时间开出这道题（不像我这个蒟蒻，T2 捞了 95pts，跳过 T3，直接 1h 闪击 T4，然而神 [mf](https://www.luogu.com.cn/user/1284088) 还是 rk1，我还是太菜了）。\kk

看到这道题，先贪心骗走 5pts，然后想 $\mathcal O(n^2)$ 的 dp。

这个对区间操作太复杂了，我们考虑一个一个扩展。

$dp_{i,j}$ 表示打前 $i$ 个士兵，有 $j$ 个可扩展序列，最大值是多少
转移就是枚举这个士兵打不打死，如果不打死则新的可扩展序列数量为 $\min(j,a[i]-1)$；
如果打死则当前可扩展序列为 $\max(j,a[i])$，收益就是 $b[i]-a[i]\times m+\min(j,a[i])\times m$

我们发现这里面有很多 $\min,\max$，我们尝试进行分类讨论减少不必要的 $dp$ 转移。


首先对于转移1，我们可以发现如果 $j\le a[i]-1$，那么不变；$j>a[i]-1$ 的地方的 dp 值全部归到 $a[i]-1$ 的位置。

对于转移2，我们可以发现如果 $j\ge a[i]$，那么值额外增加一个 $b[i]$；如果 $j<a[i]$，其值全部归入 $a[i]$，但是还有一个额外系数 $j\times m$，这个也是唯一与j有关系的地方。

好的，我们惊奇地发现只有两个位置需要特殊维护，其他位置都只区间加即可。

一颗线段树维护 dp 值的最大值，一颗线段树维护 dp 值 $j\times m$ 的最大值，要求能够满足单点赋值区间增减 

好的，转化到这里就是送分题了，弄清楚初始值和转移顺序，维护好两颗线段树即可。


:::info[参考代码]
```cpp
struct Segment_Tree{
	#define mid ((l+r)>>1)
	int mx[N<<2],tag[N<<2];
	inline void pushdown(int x){
		if(tag[x]){
			mx[x<<1] += tag[x];
			tag[x<<1] += tag[x];
			mx[x<<1|1] += tag[x];
			tag[x<<1|1] += tag[x];
			tag[x] = 0;
		}
		return ;
	}
	void build(int x,int l,int r,bool id){
		tag[x] = 0;
		if(l==r){
			mx[x] = -deq[l]*m*(1ll-id);
			return ;
		}
		build(x<<1,l,mid,id);
		build(x<<1|1,mid+1,r,id);
		mx[x] = max(mx[x<<1],mx[x<<1|1]); 
		return ;
	}
	inline void build(bool id){
		build(1,0,vn,id);
		return ;
	}
	void add(int x,int l,int r,int ql,int qr,int val){
		if(l>qr||r<ql) return ;
		if(ql<=l&&r<=qr){
			tag[x] += val;
			mx[x] += val;
			return ;
		}
		pushdown(x);
		add(x<<1,l,mid,ql,qr,val);
		add(x<<1|1,mid+1,r,ql,qr,val);
		mx[x] = max(mx[x<<1],mx[x<<1|1]);
		return ;
	}
	inline void add(int ql,int qr,int val){
		add(1,0,vn,ql,qr,val);
		return ;
	}
	void modify(int x,int l,int r,int q,int v){
		if(l==r){
			mx[x] = v;
			return ;
		}
		pushdown(x);
		q<=mid?modify(x<<1,l,mid,q,v):modify(x<<1|1,mid+1,r,q,v);
		mx[x] = max(mx[x<<1],mx[x<<1|1]);
		return ;
	}
	inline void modify(int q,int v){
		modify(1,0,vn,q,v);
		return ;
	}
	int query(int x,int l,int r,int ql,int qr){
		if(l>qr||r<ql) return -inf;
		if(ql<=l&&r<=qr) return mx[x];
		pushdown(x);
		return max(query(x<<1,l,mid,ql,qr),query(x<<1|1,mid+1,r,ql,qr));
	}
	inline int query(int ql,int qr){
		return query(1,0,vn,ql,qr);
	}
	#undef mid
}t1,t2;
void work(){
	deq.clear();
	deq.emplace_back(0);
	for(int i=1;i<=n;++i){
		cin>>a[i]>>b[i];
		deq.emplace_back(a[i]);
		deq.emplace_back(a[i]-1);
	}
	sort(deq.begin(),deq.end());
	deq.erase(unique(deq.begin(),deq.end()),deq.end());
	vn = deq.size()-1;
	for(int i=1;i<=n;++i) a[i] = lower_bound(deq.begin(),deq.end(),a[i])-deq.begin();
	t1.build(0);
	t2.build(1);
	for(int i=1;i<=n;++i){
		int nw0 = t1.query(a[i]-1,a[i]-1),nw1 = t1.query(a[i],a[i]);//a[i]-1,a[i]
		nw0 = max(nw0,t1.query(a[i],vn));
		nw1 = max(nw1,t2.query(0,a[i]-1)-deq[a[i]]*m);
		t1.modify(a[i]-1,nw0);
		t1.modify(a[i],nw1);
		t2.modify(a[i]-1,nw0+deq[a[i]-1]*m);
		t2.modify(a[i],nw1+deq[a[i]]*m);
		t1.add(a[i],vn,b[i]);
		t2.add(a[i],vn,b[i]);
	}
	cout<<t1.mx[1]<<'\n';
	return ;
}
```
:::
