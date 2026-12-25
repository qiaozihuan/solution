首先我们的静态在线二维数点显然有一个预处理时空为 $O(\frac{nV}{w})$，查询 $O(1)$ 的 `bitset` 的方法：对 $[1,V]$ 中的每个数开个 `bitset`，这些 `bitset` 的第 $i$ 个位置存的是第 $i$ 个位置是否存在，处理完之后对于所有 `bitset` 做个前缀异或，第 $i$ 个 `bitset` 就存在 $[1,i]$ 所有数存在的位置，然后前缀和一遍就可以做到查询 $O(1)$ 了。

但这绝对是我见过的最劣的二维数点了。

总共就 $n$ 个数我们为什么得用这么多空间？发现对于每个数单独整空间确实浪费不少，我们不妨对值域进行分治：每次递归把 $\le mid$ 的数按顺序放左边，反之放右边，只会递归 $\log$ 层，每一层还是用 `bitset` 前缀和预处理时间复杂度为 $O(n\log V)$，空间复杂度为 $O(\frac{n\log V}{w})$。查询也是直接递归查，复杂度是 $O(\log V)$ 的。

递归也是慢得要死，令 $V=2^c$，稍微精细一下可以不用递归。区间第 $k$ 大换维即可。

放一下小波矩阵的代码（传数组的时候我的下标从 $0$ 开始的）：

```cpp
struct Bitset{
	ull b[(N>>6)+5];int p[(N>>6)+5];
	inline int ask(int k)noexcept{return p[k>>6]+pcnt(b[k>>6]&((1ull<<(k&63))-1));}
};
inline void work(Bitset&b,const ull*a,const int&siz){
	int n=(siz>>6)+1;
	for(int i=0;i<siz;++i)b.b[i>>6]|=a[i]<<(i&63);
	for(int i=1;i<n;++i)b.p[i]=b.p[i-1]+pcnt(b.b[i-1]);
}
int t[N];unsigned long long tmp[N],tmp2[N];
struct Wavelet{
	Bitset b[22];int p[22];
	#define build(i) x=y=0;for(int j=0;j<n;++j)tmp[j]=a[j]>>i&1;\
		for(int j=0;j<n;++j)a[j]>>i&1?(t[y++]=a[j]):(a[x++]=a[j]);\
		work(b[i],tmp,n),p[i]=x;__builtin_memcpy(a+x,t,sizeof(int)*y);
	inline Wavelet(int a[],int n){
		int x,y;
		for(int i=21;~i;--i){build(i);}
	}
	#define KTH(i) ql=b[i].ask(l),qr=b[i].ask(r),c=(r-qr)-(l-ql),\
		(c<k)?(res|=1u<<i,k-=c,l=p[i]+ql,r=p[i]+qr):(l-=ql,r-=qr);
	inline int kth(int l,int r,int k){
		int res=0,ql,qr,c;--l;
		for(int i=21;~i;--i)KTH(i);
		return res;
	}
	#define COUNT(i) ql=b[i].ask(l),qr=b[i].ask(r),\
		(v>>i&1)?(res+=(r-qr)-(l-ql),l=p[i]+ql,r=p[i]+qr):(l-=ql,r-=qr);
	inline int count(int l,int r,int v){
		int ql,qr,res=0;--l;
		for(int i=21;~i;--i)COUNT(i);
		return res;
	}
};
```

随便写一发不难发现会 $O(n\log V)$被卡，加上离散化之后再卡卡常应该能通过。
