[题目链接](https://www.luogu.com.cn/problem/P10208)

某些题解写的太阴间了，而且 Hall 定理不用是可以的，我们进行一部分的题目建模即可平替 Hall 定理（其实本质是使用了 Hall 定理，但是不需要理解甚至知道它）。

我们看看这道题为什么可以扔掉 Hall 定理。这道题存在一个特殊的条件限制 $b_i<a_i$，这个是本题的核心突破口。我们由于需要每个人都有礼物送，所以我们可以搞出一个括号序列，这个括号序列的顺序按照值的大小排。其中 $b_i$ 是左括号，负责收礼物；$a_i$ 是右括号，负责送礼物。

那么我们就可以形成一个一定合法的括号序列，因为在任何情况下，都不存在右括号数量大于左括号数量的前缀。当然这并不代表有解，因为我们有一个特殊限制：括号不能和自己匹配。

我们考虑形如这样的例子（颜色相同代表是同一组括号）：$\color{red}{(}\color{orange}{(}\color{orange}{)}\color{red}{)}\color{blue}{(}\color{green}{(}\color{blue}{)}\color{green}{)}\color{cyan}{(}\color{cyan}{)}\color{pink}{(}\color{pink}{)}$，这里刻画了两两之间的括号形态：包含、相交、不交。显然前面两种情况是一定有解的，后面这种情况一定无解。

我们现在只考虑了两个括号的情况，我们考虑能否在两个括号匹配的基础上，加入第三个括号，进行一个数学归纳法的证明。假设前面的括号已经匹配完了，如果新增的一个括号与原来某个括号有交，那么它一定与前面匹配完的括号也有交，然后我们将这个匹配完的括号和当前括号的左括号互换，那么就能够构造出的合法括号。

归纳出来的结果就是：存在与所有的括号都没有交的括号就是不合法方案。

讲一下扫描线如何实现。

我们首先要处理出来与当前位置有交的位置左右最近的位置，分别记为 $L_i,R_i$。然后我们需要将询问离线下来处理。

我们考虑什么时候 $i$ 可能成为不合法的位置，就是扫到 $L_i$ 以后，那么 $i$ 只能依赖于 $R_i$ 了，所以我们在 $i$ 处加一，$R_i$ 处减一，那么我们在询问的 $r$ 扫到 $R_i$ 及以后就是没有贡献的，如果扫到 $i$ 到 $R_i$ 就是有 $1$ 的贡献，契合我们的需求。只要在 $i$ 位置被排除到当前的 $l$ 以外之后再把关于 $i$ 的修改删除即可。这样只需要扫描线和树状数组就能处理询问了，是一个基于分析贡献存在位置的问题解决思想。

:::info[核心代码]
```cpp
#define N 500005
int n,q,a[N],b[N],L[N],R[N],ot[N];
struct Semgent_Tree{
	#define mid ((l+r)>>1)
	int mx[N<<3],tag[N<<3];
	inline void update(int x,int val){
		mx[x] = max(mx[x],val);
		tag[x] = max(tag[x],val);
		return ;
	}
	inline void pushdown(int x){
		if(tag[x]){
			update(x<<1,tag[x]);
			update(x<<1|1,tag[x]);
			tag[x] = 0;
		}
		return ;
	}
	void build(int x,int l,int r){
		tag[x] = mx[x] = 0;
		if(l==r) return ;
		build(x<<1,l,mid);
		build(x<<1|1,mid+1,r);
		return ;
	}
	void modify(int x,int l,int r,int ql,int qr,int val){
		if(l>qr||r<ql) return ;
		if(ql<=l&&r<=qr) return update(x,val);
		pushdown(x);
		modify(x<<1,l,mid,ql,qr,val);
		modify(x<<1|1,mid+1,r,ql,qr,val);
		mx[x] = max(mx[x<<1],mx[x<<1|1]);
		return ;
	}
	int query(int x,int l,int r,int ql,int qr){
		if(l>qr||r<ql) return 0;
		if(ql<=l&&r<=qr) return mx[x];
		pushdown(x);
		return max(query(x<<1,l,mid,ql,qr),query(x<<1|1,mid+1,r,ql,qr));
	}
}seg;
int c[N];
void add(int x,int v){
	for(;x<=n;x+=x&-x) c[x] += v;
	return ;
}
int sum(int x){
	int res = 0;
	for(;x;x-=x&-x) res += c[x];
	return res;
}
vector<pair<int,int>> deq[N],req[N];
signed main(){
	read(n);
	for(int i=1;i<=n;++i) read(a[i]);
	for(int i=1;i<=n;++i) read(b[i]);
	seg.build(1,1,n<<1);
	for(int i=1;i<=n;++i){
		L[i] = seg.query(1,1,n<<1,b[i],a[i]);
		seg.modify(1,1,n<<1,b[i],a[i],i);
	}
	seg.build(1,1,n<<1);
	for(int i=n;i;--i){
		R[i] = n-seg.query(1,1,n<<1,b[i],a[i])+1;
		seg.modify(1,1,n<<1,b[i],a[i],n-i+1);
	}
	for(int i=1;i<=n;++i){
		deq[L[i]+1].emplace_back(i,1);
		deq[L[i]+1].emplace_back(R[i],-1);
		deq[i+1].emplace_back(i,-1);
		deq[i+1].emplace_back(R[i],1);
	}
	read(q);
	for(int i=1,l,r;i<=q;++i){
		read(l,r);
		req[l].emplace_back(r,i);
	}
	for(int i=1;i<=n;++i){
		for(auto v:deq[i]) add(v.first,v.second);
		for(auto v:req[i]) ot[v.second] = !sum(v.first);
	}
	for(int i=1;i<=q;++i) write(ot[i]?"Yes\n":"No\n");
	return 0;
}
```
:::
