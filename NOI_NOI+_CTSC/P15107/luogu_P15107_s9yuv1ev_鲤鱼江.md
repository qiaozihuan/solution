~~我也来跟个风~~炒个冷饭。

## 算法介绍

省流就是用分散层叠优化归并树，再按 $w$ 分块优化分散层叠的空间。

小波矩阵（Wavelet Matrix）可以支持 $O(\log n)$ 时间，几乎线性空间地查询静态区间 $k$ 小和查排名，常数还很小。

首先离散化，以下默认值域和 $n,m$ 同阶且认为 $a$ 是排列。

区间 $k$ 小值一个平凡的想法是归并树，使用在树套树中碰到的优化方法，外层存值内层归并下标。

查询 $k$ 小值可以线段树二分，来到一个节点的时候查询其左儿子里下标在 $[l,r]$ 之间的数的个数，并跟 $k$ 比较，以此来知道该向左走还是向右走。

瓶颈在于每次线段树二分时我们都需要在节点内二分从而多出一个 $O(\log n)$。

发现每层只有 $n$ 个元素，有一个大胆的想法是我们希望将每一层压成一个序列，这简单，直接把这层的节点内的数顺次串起来就好了。明显可以在 $O(n\log n)$ 时空内处理出来，后面会讲怎么优化空间。

思考这样搞了之后有什么性质：

1. 属于同个节点的数构成连续的区间。
2. 同个节点内的数在序列上的下标是递增的。

这说明我们每次查询的一定是一个连续的区间。

假设我们现在在第 $i$ 层，思考一下去左节点里二分意味着什么？我们只需要关心区间中第 $i$ 位为 $0$ 的数。

换到 Ri 的描述说就是我们把第 $i$ 位为 $0$ 的数当成红色，为 $1$ 的数当成蓝色。

查询区间中蓝色的个数可以直接预处理前缀和，得到查询的是哪个区间也是平凡的。

问题在 $O(n\log n)$ 时空内解决了，发现我们只需要查询区间 $1$ 的个数，使用手写 `bitset` 优化即可。

个人感觉按 $w$ 分块可能比 `bitset` 更直观。

## 算法实现

感觉是 Wavelet Matrix 的精髓之一了。

方便起见使用了 `std::stable_partition`，感兴趣可以去查看 cppreference 上的介绍，实际上会增大常数。

自认为写得比较清晰的核心代码：

```cpp
struct DS{
	int sum[(N>>6)+5];ull w[(N>>6)+5];
	inline void init(){sum[0]=__builtin_popcountll(w[0]);for(int i=1;i<=(n>>6);++i) sum[i]=sum[i-1]+__builtin_popcountll(w[i]);}
	inline int operator ()(int k){return sum[(k>>6)]-__builtin_popcountll((w[k>>6]>>(k&63))>>1);}
}b[23];

inline void init(){
	for(int i=g;~i;--i){
		for(int j=1;j<=n;++j) if((a[j]>>i)&1) b[i].w[j>>6]|=1ull<<(j&63);
		b[i].init();pos[i]=stable_partition(a+1,a+1+n,[&](int x){return !((x>>i)&1);})-a;
	}
}
inline uint ask(int l,int r,int k){
	int res=0;
	for(int i=g;~i;--i){
		int vr=b[i](r),vl=b[i](l-1),ct=vr-vl;
		if(r-l+1-ct>=k){l-=vl;r-=vr;}
		else {k-=r-l+1-ct;l=pos[i]+vl;r=pos[i]+vr-1;res|=1<<i;}
	}
	return ys[res];
}
inline int Rank(int l,int r,uint k){
	int res=0;k=lower_bound(ys+1,ys+1+tot,k)-ys;
	for(int i=g;~i;--i){
		int x=(k>>i)&1,vr=b[i](r),vl=b[i](l-1);
		if(x){res+=r-l+1-vr+vl;l=pos[i]+vl;r=pos[i]+vr-1;}
		else l-=vl,r-=vr;
	}
	return res;
}
```

提交记录：[link](https://www.luogu.com.cn/record/263375459)。

正在研究卡常技巧……
