题目大意：给定 $T$，长度为 $n$ 的序列 $a$。$q$ 次询问 $l,r,s$，每次可选零至多个 $p$（$l\le p\le r$），令 $a_p\leftarrow a_p \oplus s$（$\oplus$ 为按位异或），最大化 $a[l..r]$ 的按位与（针对 $T=1$）、按位或（针对 $T=2$）。询问之间独立。

$1\le n,q\le 5\times 10^5$，$T\in\{1,2\}$，$1\le l\le r\le n$，$0\le a_i,s<2^{32}$，输入均为整数。

---

由异或性质，每个位置至多被异或一次，故操作方案即 $p$ 集合。

## T=1

稍微比较难实现。

能影响到的最高位即 $s$ 的最高位（下记为第 $up$ 位）。显然要把这个最高位置 $1$。

那么区间内所有 $a_i$ 的第 $up$ 位都要置 $1$，这就唯一对应一个 $p$ 集合。对于 $l\le p\le r$，若 $a_i$ 的第 $up$ 位为 $1$，则该 $p$ 在操作集合中，反之则不然。

操作集合固定了，每一位的答案就固定了。

对于 $j$ 这一位：

* 若 $s$ 的第 $j$ 位为 $1$，那么第 $j$ 位会跟着第 $up$ 位动。答案的第 $j$ 位为 $1$ 亦即操作后的第 $j$ 位和操作后的第 $up$ 位两两相等，都是全 $1$，当且仅当操作前的第 $j$ 位和操作前的第 $up$ 位两两相等。
* 若 $s$ 的第 $j$ 位为 $0$，那么第 $j$ 位不会跟着第 $up$ 位动。答案的第 $j$ 位为 $1$ 当且仅当操作前的第 $j$ 位为全 $1$。

然后一个不看空间限制的做法就呼之欲出了！预处理“某位是否为 $1$” 和“某位和某位是否相等”，做个前缀和，然后查询第 $up$ 位时判一下对应的地方是否为 $r-l+1$ 就行了！这样不仅会 MLE，还会触发 MinGW 的 bug（赛时被这个坑惨了，然后思路混乱）！

由于空间限制，因此任何形如 `int a[5e5][32]` 的数组都太奢侈，更不必说形如 `int a[5e5][32][32]` 的数组了。

考虑把“区间内是否存在某位置满足某条件”转成“扫右端点，递推计算最靠右的满足条件的位置，然后判断是否大于等于左端点”。把询问全部挂在右端点下，扫右端点，记 $lst0_i$ 表示目前最靠右的、第 $i$ 位为 $0$ 的位置，$lst2_{i,j}$ 表示目前最靠右的、第 $i$ 位和第 $j$ 位相异的位置。每次用 $a_r$ 动态更新此两者，然后对于每个询问的答案的每位，若 $s$ 的第 $j$ 位为 $1$，则答案为 $1$ 当且仅当 $lst2_{j,up}<l$，否则答案为 $1$ 当且仅当 $lst0_j<l$。这样就不需要预处理用的大数组了。

还有两个地方需注意：

* 由于出题人不仅卡空间，还卡时间。更新 $lst2$ 是 $T=1$ 部分的瓶颈，若用朴素的“双重循环扫每一位，遇到不同的就更新”会 TLE。运用与 [ABC471G](https://www.luogu.com.cn/problem/AT_abc471_g) 相同的卡常技巧，先记录哪些位是 $1$，哪些位是 $0$，然后直接两两配对更新即可，这样可以减少至少 $4$ 倍的常数（$cnt_0+cnt_1=32$，$cnt_0cnt_1\le256$，相较于朴素法的 $32^2=1024$）。
* 对于 $s=0$ 的询问，答案就是区间按位与（每一位的 $lst0$ 是否小于 $l$ 再乘上位权）。理论上 $up$ 不存在，`__lg(0)` 属于 UB，但是实际上不特判它也能过。严谨起见此处加了特判。

时间复杂度：$O(n+q)$ 乘上一些常数。

## T=2

稍微比较难想。

在答案上可能置 $1$ 的位亦即 $a_i,s$ 的所有为 $1$ 的位的并集。首先肯定会有这样一种感觉，区间长度一大，不就随便乱搞一下，理论都能变成实际。事实上确实如此。

首先，对于 $s$ 的每一个 $1$ 位，把该位成 $0$ 的唯一对应一个 $p$ 集合。（对于 $l\le p\le r$，若 $a_i$ 的该位为 $0$，则该 $p$ 在操作集合中，反之则不然。）又由于只有 $32$ 位，所以能把某一个理论能置 $1$ 的位“弄没”的 $p$ 集合至只有多 $32$ 个。

当区间长度 $\ge 6$ 时，$p$ 集合个数 $\ge 64$，亦即至少有一个 $p$ 集合能把所有理论变成实际。因此答案就是理论值，亦即 $a[l,r]$ 的按位或，再或上 $s$。

否则 $p\le 5$，$p$ 集合个数 $\le 32$，暴力枚举子集完全可接受。

然后还得注意，静态区间或很容易让人想到 ST 表，但和上面说的类似，开 `int[5e5][20]` 空间约 $40\text{MB}$，加上别的还是会 MLE。所以不得不用 $O(n+q\log n)$ 时间、$O(n)$ 空间的线段树。

时间复杂度：$O(n+q\log n)$。

---

完整代码：

```cpp
#include<bits/stdc++.h>
#define CSP2026 using
#define RP namespace
#define PLUSPLUS std
CSP2026 RP PLUSPLUS;
#define debug(x) cout<<"clock="<<clock()<<' '<<#x<<'='<<(x)<<'\n'
//#define getchar getchar_unlocked
#define int unsigned
using ull=unsigned long long;
inline int rd(){int x=0;char ch=getchar();for(;!isdigit(ch);ch=getchar());for(;isdigit(ch);ch=getchar())x=(x<<3)+(x<<1)+(ch^48);return x;}
constexpr int N=5e5+5;
struct edge{int l,i,s,nxt;}e[N];
int h[N],ecnt,a[N],lst0[35],lst2[35][35],ans[N],a1[35],a0[35];
struct sgt{
	int a[N<<2];
#define ls x<<1
#define rs x<<1|1
#define im int mid=(l+r)>>1
	void push_up(int x){a[x]=a[ls]|a[rs];}
	void build(int *b,int x,int l,int r){
		if(l==r)a[x]=b[l];
		else{
			im;
			build(b,ls,l,mid);
			build(b,rs,mid+1,r);
			push_up(x);
		}
	}int query(int x,int l,int r,int L,int R){
		if(L<=l&&r<=R)return a[x];
		else{
			im;int ret=0;
			if(L<=mid)ret|=query(ls,l,mid,L,R);
			if(R>mid) ret|=query(rs,mid+1,r,L,R);
			return ret;
		}
	}
}ds;
inline void addedge(int r,int l,int i,int x){
	e[++ecnt]={l,i,x,h[r]};
	h[r]=ecnt;
}void solve1(){
	int n=rd(),q=rd();
	for(int i=1;i<=n;++i)a[i]=rd();
	for(int i=1,l,r,s;i<=q;++i)l=rd(),r=rd(),s=rd(),addedge(r,l,i,s);
	for(int r=1;r<=n;++r){
		*a1=*a0=0;
		for(int i=0;i<32;++i)
			if((a[r]>>i)&1)a1[++*a1]=i;
			else lst0[i]=r,a0[++*a0]=i;
		for(int i=1;i<=*a1;++i)for(int j=1;j<=*a0;++j)
			lst2[a1[i]][a0[j]]=lst2[a0[j]][a1[i]]=r;
		for(int i=h[r];i;i=e[i].nxt){
			if(e[i].s==0){
				for(int j=0;j<32;++j)
					if(lst0[j]<e[i].l)
						ans[e[i].i]|=(1u<<j);
				continue;
			}int up=__lg(e[i].s);
			for(int j=0;j<32;++j){
				if((e[i].s>>j)&1){
					if(lst2[j][up]<e[i].l)
						ans[e[i].i]|=(1u<<j);
				}else{
					if(lst0[j]<e[i].l)
						ans[e[i].i]|=(1u<<j);
				}
			}
		}
	}ull o=0;
	for(int i=1;i<=q;++i)o+=1ull*i*ans[i];
	cout<<o<<'\n';
}void solve2(){
	int n=rd(),q=rd();
	ull o=0;
	for(int i=1;i<=n;++i)a[i]=rd();
	ds.build(a,1,1,n);
	for(int i=1;i<=q;++i){
		int l=rd(),r=rd(),x=rd();
		if(r-l+1>5)o+=1ull*i*(ds.query(1,1,n,l,r)|x);
		else{
			int mx=0;
			for(int j=0;j<(1u<<(r-l+1));++j){
				int nw=0;
				for(int k=l;k<=r;++k)
					if((j>>(k-l))&1)nw|=(a[k]^x);
					else nw|=a[k];
				mx=max(mx,nw);
			}o+=1ull*i*mx;
		}
	}cout<<o<<'\n';
}signed main(){
	int T=rd();
	if(T==1)solve1();
	else solve2();
}
```
