太菜没资格去 APIO。不过这题挺水的。

按照我做出来的顺序来写。下面的 $d$ 就是题目里的 $d_i$。

# Subtask 1&4
根据数据范围容易知道每次需要将答案的可能缩到三分之一左右，根据这题的询问方式知道应该是分成三个大小差不多的区间。

于是尝试在 $d \in [l,r]$ 时得到 $x$ 与 $\frac{2l+r}{3}+O(1),\frac{l+2r}{3}+O(1)$ 的大小关系。

考虑令 $u=\lfloor\frac{2l+r+1}{3}\rfloor,v=\lfloor\frac{l+2r}{3}\rfloor$，则 $l \le u \le v<r$。这个 $+1$ 是写完后面的程序后枚举出来的（

为了将 $[l,r]$ 分为 $[l,u-1],[u,v],[v+1,r]$ 三段，考虑将 $1 \sim W$ 均塞进初始数组并判断原本填有 $u,v+1$ 的地方在加入 $d$ 的数组中是否改变。

容易发现：
- 若 $u,v+1$ 均改变，则 $d<u$；
- 否则若 $u$ 不变且 $v+1$ 改变，则 $u \le d<v+1$；
- 否则 $u,v+1$ 均不变，则 $d \ge v+1$。

这里我一开始认为要用 $v-u,u,v+1$ 来判定然后炸了，原因是无法区分 $u,v+1$ 均改变和均不变的情况。

考虑使用 $\{u,v+1\},\{u+v\}$ 进行判定。注意到 $u+v \ge l+r-1 \ge r \ge x$，也就是我们能确定 $u+v$ 的位置。

则以上三种情况分别对应：
- 若 $u,v+1$ 均改变，则对应位置分别为 $u-1,v$，于是 $u-1+v<u+v$，返回 $-1$；
- 否则若 $u$ 不变且 $v+1$ 改变，则对应位置分别为 $u,v$，于是 $u+v=u+v$，返回 $0$；
- 否则 $u,v+1$ 均不变，则 $u+v+1>u+v$，返回 $1$。

所以这样就可以将 $[l,r]$ 分成 $[l,u-1],[u,v],[v+1,r]$ 三段了，满足 $7$ 次的限制。

不过如果 $u+v \ge W+201$（代码里为了减少分讨写的 $W$），不能直接把它扔进数组里。我们知道 $[W,W+200]$ 的数可以知道位置，所以考虑用这些数来凑。

记 $X=\{u',(v+1)'\},Y=\{W\},s=u+v-W,\alpha=\lfloor\frac{s}{200}\rfloor$，其中 $x'$ 表示原数组中为 $x$ 的值。

注意到往 $X$ 里扔 $a$ 等价于让 $\sum Y-\sum X$ 减小 $a$，于是往 $X$ 里扔 $W$ 的同时往 $Y$ 里扔 $W+b$ 就可以让 $\sum Y-\sum X$ 增加 $b$。

首先，在 $X$ 中加入 $\alpha$ 个 $W$，在 $Y$ 中加入 $\alpha$ 个 $W+200$，然后令 $s \gets s \bmod 200$。

然后若 $0<s<200$，则在 $X$ 中再加入 $1$ 个 $W$，在 $Y$ 中再加入 $1$ 个 $W+s$。

于是我们凑出了 $u+v$。

该构造可以做到 $N=2241$。可以再精细很多但~~我懒了（~~

# Subtask 2
随便试试就出来了，给出 $\{1,2,3\}$ 然后询问 $\{1,2\},\{0,3\}$，则：
- 若 $d=1$，则新数组为 $\{1,1,2,3\}$，得到 $1+2<1+3$；
- 若 $d=2$，则新数组为 $\{1,2,2,3\}$，得到 $2+2=1+3$；
- 若 $d=3$，则新数组为 $\{1,2,3,3\}$，得到 $2+3>1+3$。

做到 $N=3$。

# Subtask 3
显然是二分。考虑数组为 $\{2^0,2^1,\cdots,2^{28},2^{29},2^{29}\}$。

首先考虑找到 $h$，使得 $2^{h-1}<d \le 2^h$：
- 询问 $\{a_{30},a_{31}\}$，则可确定是否 $d \le 2^{29}$；
- 若确定了 $d \le 2^k(1 \le k \le 29)$，则询问 $\{a_0,a_1,\cdots,a_{k-2},a_k\},\{a_{k+1}\}$，根据 $2^k \ge d \Rightarrow a_{k+1}=2^k$，且 $\sum\limits_{i=0}^{k-2} a_i \le \sum\limits_{i=0}^{k-2} 2^i=2^{k-1}-1$，则若 $d>2^{k-1}$ 必有 $a_k+2^{k-1}-1 \ge 2^k$，否则左边不超过 $2^{k-1}-1+2^{k-1}=2^k-1<2^k$，直接判断是否返回了 $-1$ 即可。

如果 $h \le 1$，可以直接确定答案为 $2^h$。下面设 $2 \le h \le 30$。

此时我们可以确定 $d$ 的位置与其他位置的所有数。

考虑令 $X$ 初始为 $2^{h-1}$，从 $h-2$ 到 $0$ 依次确定是否有 $d \ge X+2^i$：

询问 $\{2^j|X+2^i-d\ 按位包含\ 2^j\},\{d\}$，如果返回非 $1$，直接令 $X \gets X+2^i$。

如果最后 $i=0$ 时返回 $-1$，说明 $d=X+1$，否则 $d=X$。

询问次数恰好为 $30$，因为每次确定了 $d$ 二进制中的一位。

$N=31$。

# 总结
建议评蓝。

这样做细节不多写清楚边界就行了。

Sub 4 我想了 15min，但是 Sub 3 我想了 20min 才想清楚边界条件（

:::info[[AC 记录](https://www.luogu.com.cn/record/277241006)]
AC Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
int compare_tastiness(vector<int> S1,vector<int> S2);
#define chk(S1,S2) compare_tastiness(S1,S2)
int n,a[2209],z[2209];
vector<int> V,x,y;
vector<int> bake_cakes(int N,int W,int K){
	n=N;
	if(n==3000){
		V.clear();
		for(int i=1;i<W+200;++i) V.push_back(i);
		int _=W*2/200;
		for(int i=0;i<_;++i) V.push_back(W),V.push_back(W+200);
		V.push_back(W),V.push_back(W);
		return V;
	}
	else if(n==3){V.clear();for(int i=1;i<=3;++i) V.push_back(i);return V;}
	else{
		V.clear();
		for(int i=0;i<30;++i) V.push_back(1<<i);
		V.push_back(1<<29);
		return V;
	}
}
int find_tastiness(int m,int W,int K){
	if(n==3000){
		memset(a,0,sizeof(a)),z[1]=0;
		for(int i=1;i<W+200;++i) ++a[i];
		int _=W*2/200;
		a[W]+=_+2,a[W+200]+=_;
		for(int i=1;i<=W+200;++i) z[i+1]=z[i]+a[i];
		int l=1,r=W,u,v;
		while(l<r){
			u=(l*2+r+1)/3,v=(l+r*2)/3;
			x.clear(),y.clear();
			int s=z[W],t=z[W+200],o=u+v;
			x.push_back(z[u]);
			if(v==W) x.push_back(s+1),++s;
			else x.push_back(z[v+1]);
			if(o<W) y.push_back(z[o+1]);
			else{
				y.push_back(s+1),++s,o-=W;
				while(o>=200) x.push_back(s+1),y.push_back(t+1),++s,++t,o-=200;
				if(o) x.push_back(s+1),y.push_back(z[W+o]+1);
			}
			int res=chk(x,y);
			if(res==-1) r=u-1;
			else if(res==0) l=u,r=v;
			else l=v+1;
		}
		return l;
	}
	else if(n==3){x.clear(),y.clear();x.push_back(1),x.push_back(2),y.push_back(0),y.push_back(3);int res=chk(x,y);if(res==-1) return 1;else if(res==0) return 2;else return 3;}
	else{
		int e=(1<<30),h=30,t=31;
		x.clear(),y.clear(),x.push_back(30),y.push_back(31);
		if(chk(x,y)==0){
			e>>=1,--h;
			while(e>=2){
				x.clear(),y.clear();
				for(int i=0;i+2<=h;++i) x.push_back(i);
				x.push_back(h),y.push_back(h+1);
				int res=chk(x,y);
				if(res==-1) e>>=1,--h;
				else break;
			}
			if(e<=2) return e;
			t=h;
		}
		int o=e>>1;
		x.clear(),y.clear(),x.push_back(h-1),y.push_back(t);
		for(int i=h-2;~i;--i){
			x.push_back(i);
			int res=chk(x,y);
			if(res==-1){o+=(1<<i);if(i==0) ++o;}
			else if(res==0){o+=(1<<i);break;}
			else x.pop_back();
		}
		return o;
	}
}
```
:::
