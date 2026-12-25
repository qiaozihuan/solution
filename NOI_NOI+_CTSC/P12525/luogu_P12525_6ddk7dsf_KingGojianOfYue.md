`bitset` 只要数据范围 $10^5$ 真是什么都能创了，而且可以不到 70MB 空间加上做到单点修。

先考虑一个这样的问题：$q$ 次询问，给定 $l,r,v_1,v_2,...v_k$ 查询 $\sum_{i=l}^r\sum_{j=1}^k[a_i\le v_k]$（$q\le10^5$，$k$ 之和不超过 $5\times10^7$）。

考虑直接用 `bitset`：现将每个数离散化并对每个长度为 $S$ 的块开一个 `bitset` 记录这个块出现了哪些数，然后再进行前缀异或。因为异或具有差分性，整块直接一个异或搞定，散块再异或上去即可，就可以得到 $\left[l,r\right]$ 之间所有数的位集合。如果每次 $k=1$ 的话，随便手写个前缀 `count` 就搞定了。但你都 $O(\frac{n}{w})$ 了，你直接对于 `bitset` 中 $\frac{n}{64}$ 个 `unsigned long long` 分别求位数然后直接前缀和，这样就可以 $O(\frac{n}{w})$ 预处理 $O(1)$ 查了。而且还可以轻松做到单点修。

这样做虽然有一个 $O(\frac{n}{w})$，由于通常正常的分块做法空间是 $O(n\sqrt n)$ 的，基本只能开到 $10^5$，所以是正确的（很难卡的）。而这个做法的优势是空间复杂度是 $O(\frac{n\sqrt n}{w})$，非常优秀（就相当于你开了长度为 $5n$ 的 `unsigned long long` 数组）。

这么整的话 $p\ge w$ 的部分就已经完了。

对于 $p<w$ 的部分，继续考虑 `bitset`：处理模 $p$ 等于 $x$ 的位置集合；通过对值域进行分块，预处理 $[1,kB]$ 的所有的位置的集合，整块异或处理。将两个位置集合与起来求 `count(l,r)` 就是值域整块的答案。散块的话直接按 $p\ge w$ 的那部分处理即可。设 $n,q,V$ 同阶，空间复杂度是 $O(\frac{n\sqrt n}{w}+nw)$，时间复杂度是 $O(n\sqrt n+\frac{n^2}{w})$。

因为要求一定的速度并且还要求区间 $1$ 的个数，我们直接手写 `bitset`。

单点修的话，能复杂度正确的就修，不正确的部分直接每 $S$ 次重构，懒得再写代码了。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
//此处省略快读
struct bitst{/*此处省略手写bitset*/}
constexpr int N=1e5+5,V=2e5;
constexpr int block=300;
constexpr int blockV=420;
int n,m,type,a[N],ca[N],bl[N],L[N/block+5],R[N/block+5],blv[V+2],Lv[V/blockV+5],Rv[V/blockV+5];
bitst t1[N/block+4],tv[V/block+4],t2[65][65],bs;
int sfsadf[1610];int*ans=sfsadf+1;
inline void work(){
	for(int i=0,j=0,p=0;i<1600;i+=8,++j){
		ans[i]=pcnt(bs.a[j][0])+p,ans[i^1]=pcnt(bs.a[j][1]),
		ans[i^2]=pcnt(bs.a[j][2]),ans[i^3]=pcnt(bs.a[j][3]),
		ans[i^4]=pcnt(bs.a[j][4]),ans[i^5]=pcnt(bs.a[j][5]),
		ans[i^6]=pcnt(bs.a[j][6]),ans[i^7]=pcnt(bs.a[j][7]),
		ans[i^1]+=ans[i  ],ans[i^2]+=ans[i^1],ans[i^3]+=ans[i^2],
		ans[i^4]+=ans[i^3],ans[i^5]+=ans[i^4],ans[i^6]+=ans[i^5],
		ans[i^7]+=ans[i^6],p=ans[i^7];
	}
}
int lastans;
int cnt[V+6],sa[V+6];
inline int calc(int x)noexcept{return ans[(x>>6)-1]+pcnt(bs.a[x>>9][(x>>6)&7]<<(63^(x&63)));}
int l,r,p,x;
inline void solve2(int vl,int vr){
	int ml=vl/p*p+x;ml=ml<vl?ml+p:ml;
	for(int i=ml;i<=vr;i+=p)lastans+=calc(sa[i])-calc(sa[i-1]);
}
int vl,vr;
inline void solve1(){
	if(blv[vl]==blv[vr]||blv[vl]+1==blv[vr])return solve2(vl,vr);
	lastans=((tv[blv[vl]]^tv[blv[vr]-1])&t2[p][x]).count(l,r);
	solve2(vl,Rv[blv[vl]]),solve2(Lv[blv[vr]],vr);
}
signed main(){
	cin>>n>>type;
	for(int i=1;i<=block;++i)bl[i]=1;for(int i=block+1;i<=n;++i)bl[i]=bl[i-block]+1;
	for(int i=1;i<=blockV;++i)blv[i]=1;for(int i=blockV+1;i<=V;++i)blv[i]=blv[i-blockV]+1;
	for(int i=1;i<=bl[n];++i)L[i]=(i-1)*block+1,R[i]=min(i*block,n);
	for(int i=1;i<=blv[V];++i)Lv[i]=(i-1)*blockV+1,Rv[i]=min(i*blockV,V);
	for(int i=1;i<=n;++i)cin>>a[i];
	for(int i=1;i<=n;++i)++cnt[a[i]];for(int i=1;i<=V;++i)cnt[i]+=cnt[i-1];
	__builtin_memcpy(sa,cnt,sizeof(int)*(V+2));for(int i=n;i>=1;--i)ca[i]=cnt[a[i]]--;
	for(int i=1,k;i<=bl[n];++i)for(k=L[i],t1[i]=t1[i-1];k<=R[i];++k)t1[i].flip(ca[k]);
	for(int i=1;i<=n;tv[blv[a[i]]].set(i),++i)for(int j=1;j<=64;++j)t2[j][a[i]%j].set(i);
	for(int i=1;i<=blv[V];++i)tv[i]^=tv[i-1];
	cin>>m;
	while(m--){
		cin>>l>>r>>vl>>vr>>p>>x;
		if(type)l^=lastans,r^=lastans,vl^=lastans,vr^=lastans,p^=lastans,x^=lastans;
		if(bl[l]==bl[r]||bl[l]+1==bl[r]){bs.reset();for(int i=l;i<=r;++i)ca[i]?(bs.set(ca[i])):(void());}
		else{
			bs=t1[bl[l]]^t1[bl[r]-1];
			for(int i=L[bl[r]];i<=r;++i)ca[i]?(bs.set(ca[i])):(void());
			for(int i=R[bl[l]];i>=l;--i)ca[i]?(bs.set(ca[i])):(void());
		}work();
		lastans=0,(p<=64)?solve1():solve2(vl,vr);cout<<lastans<<'\n';
	}
	return 0;
}
```
