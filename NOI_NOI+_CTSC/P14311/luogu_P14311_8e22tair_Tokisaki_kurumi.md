# [P14311](https://www.luogu.com.cn/problem/P14311)

思路：好题，有思维不难调。首先对于一个固定的 $y$ 来说，我们的 $x,z$ 一定是前缀最大值和后缀最大值，这可以得到一个 $\mathcal{O}(nq)$ 的做法。

我们发现 $x,y,z$ 一定会有一个取到区间最大值，所以我们考虑求出这个最大值，我们考虑求出来这个点，相当于固定了一个端点。以固定 $x$ 举例，不难发现对 $z$ 有贡献的点一定是前缀最大值所在的点，而 $x,z$ 之间的点 $y$ 可以任取。但只有这样并不全面，因为 $y$ 也可以取到最大值那个点，并且当 $y$ 取最大值时，看 $(y,r]$ 的最大值是否合法，如何合法则停止，不合法则继续向右边查询，可以感性理解一下，我们已经取到了三个区间的最大值，再往右答案只会变小，这个可以用递归求解。而我们递归的层数是 $\log V$ 级别的，因为不合法时 $a_{z}<2\times a_{y}-a_{x}$，到下一层 $a_{p}<2\times a_{z}-a_{x}<4\times (a_{y}-a_{x})+a_{x}$ 这显然只会递归 $\log V$ 次。所以这题有一个线段树维护区间最值，区间加就做完了。时间复杂度 $\mathcal{O}(n+q\log n \log V)$。

### code

```cpp
int n,q;
int a[N];
struct segtree{
	struct tree{
		int l,r;
		int maxx;
		int pos;
		int add;
	}t[N<<2];
	#define ls (p<<1)
	#define rs (p<<1|1)
	inline void pushup(int p){
		t[p].maxx=max(t[ls].maxx,t[rs].maxx);
		t[p].pos=t[p].maxx==t[ls].maxx?t[ls].pos:t[rs].pos;
	}
	inline void update(int p,int v){
		t[p].maxx+=v;
		t[p].add+=v;
	}
	inline void pushdown(int p){
		if(t[p].add){
			update(ls,t[p].add);
			update(rs,t[p].add);
			t[p].add=0;
		}
	}
	inline void build(int p,int l,int r){
		t[p].l=l,t[p].r=r;
		t[p].add=t[p].pos=0;
		t[p].maxx=-inf;
		if(l==r){
			t[p].maxx=a[l];
			t[p].pos=l;
			return;
		}
		int mid=t[p].l+t[p].r>>1;
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(p);
	}
	void change(int p,int l,int r,int v){
		if(l<=t[p].l&&r>=t[p].r){
			update(p,v);
			return;
		}
		pushdown(p);
		int mid=t[p].l+t[p].r>>1;
		if(l<=mid) change(ls,l,r,v);
		if(r >mid) change(rs,l,r,v);
		pushup(p);
	}
	pii query(int p,int l,int r){
		if(l<=t[p].l&&r>=t[p].r){
			return mp(t[p].maxx,t[p].pos);
		}
		pushdown(p);
		int mid=t[p].l+t[p].r>>1;
		if(r<=mid) return query(ls,l,r);
		if(l>mid) return query(rs,l,r);
		pii L=query(ls,l,r),R=query(rs,l,r);
		return  L.fi>=R.fi?L:R;
	}
}BIT;
ll ans=0;
void solver(int l,int r,int Maxx){
	if(l>=r) return;
	pii now=BIT.query(1,l,r);
	if(now.se!=l) ans=max(ans,(ll)Maxx+now.fi+BIT.query(1,l,now.se-1).fi);
	if(now.se==r) return ;
	if(now.fi*2<=Maxx+BIT.query(1,now.se+1,r).fi) ans=max(ans,(ll)now.fi+Maxx+BIT.query(1,now.se+1,r).fi);
	else solver(now.se+1,r,Maxx);
}
void solvel(int l,int r,int Maxx){
	if(l>=r) return;
	pii now=BIT.query(1,l,r);
	if(now.se!=r) ans=max(ans,(ll)Maxx+now.fi+BIT.query(1,now.se+1,r).fi);
	if(now.se==l) return;
	if(now.fi*2<=Maxx+BIT.query(1,l,now.se-1).fi) ans=max(ans,(ll)now.fi+Maxx+BIT.query(1,l,now.se-1).fi);
	else solvel(l,now.se-1,Maxx);
}
inline void solve(){
	read(n,q);
	for(int i=1;i<=n;++i){
		read(a[i]);
	}
	BIT.build(1,1,n);
	while(q--){
		ans=-inf;
		int opt,l,r,v;
		read(opt,l,r);
		if(opt==2){
			read(v);
			BIT.change(1,l,r,v);
		}else{
			pii pos=BIT.query(1,l,r);
			solver(pos.se+1,r,pos.fi);
			solvel(l,pos.se-1,pos.fi);
			if(ans==-inf){
				write("No");
			}else write(ans);
			putchar('\n');
		}
	}
}

```
