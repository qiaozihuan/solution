原题题解满了，[重投](https://www.luogu.com.cn/article/v16uda12) 至加强版。

这是一个线性做法，并附赠了一个易实现的 $O(n)-O(1)$ RMQ。

---

首先看到静态区间询问可以先考虑莫队。

考虑如何从 $[l,r]$ 推到 $[l,r + 1]$。

要增加的贡献其实就是以 $l,\cdots,r+1$ 为左端点，$r+1$ 为右端点的区间的答案之和。

我们记 $[l,r+1]$ 最小值为 $a_p$。然后对每个位置 $i$ 求出在它左边第一个小于它的位置 $pre_i$。

根据 $pre_i$ 的定义：

+ 设 $p_0=pre_i$，$(p_0,i]$ 的最小值是 $a_i$
+ 设 $p_1=pre_{p_0}$，$(p_1,p_0]$ 最小值是 $a_{p_0}$。
+ 以此类推 $\cdots$

如果把这个迭代的开始位置从 $i$ 改为 $r+1$，那么最后会迭代到 $p$ 而停止。原因是 $p$ 是 $[l,r+1]$ 最小值，$[l,p)$ 中没有比 $a_p$ 更小的。

我们把答案分成两部分，一部分是 $[l,p]$，这部分的答案都是 $a_p$，一部分是 $(p,r]$，这部分可以在刚刚的迭代中计算。

我们定义 $f_i$ 为从 $i$ 开始迭代到 $1$ 的答案。所以 $r+1$ 迭代到 $p$ 的答案，就会是 $f_{r+1}-f_p$（变成了一个 $\mathcal O(1)$ 的式子）。

然后思考 $f_i$ 怎么预处理。

+ 设 $p_0=pre_i$，$(p_0,i]$ 的最小值是 $a_i$（这段的答案是 $a_i\times(i-p_0)$）
+ 设 $p_1=pre_{p_0}$，$(p_1,p_0]$ 最小值是 $a_{p_0}$（这段的答案是 $a_{p_0}\times(p_0-p_1)$）
+ 以此类推 $\cdots$

推往左是相反的，比较类似。

---

但是这个题这样做是不够的，我们考虑做的更快。

对于一个询问 $[l,r]$，我们记录下其最小值 $a_p$。这时有

+ $\forall i\in[l,p)$，$pre_i\notin[l,r]$
+ $\forall i\in(p,r]$，$suf_i\notin[l,r]$

我们考虑 $(p,r]$ 部分计算。

+ $\displaystyle\sum_{i=p+1}^r\min(a_i,\cdots,a_r)=f_r-f_p$
+ $\displaystyle\sum_{i=p+1}^{r-1}\min(a_i,\cdots,a_{r-1})=f_{r-1}-f_p$
+ $\cdots$

答案就会等于 $\displaystyle\left(\sum_{i=p+1}^r f_i\right)-f_p\times(r-p)$

这个可以维护 $f_i$ 的前缀和然后 $O(1)$ 算。

$[l,p)$ 部分是相反的，也是类似。

---

现在整个问题的复杂度瓶颈就在于找出 $p$ 了。

这是一个 $\tt RMQ$ 问题，使用 [这个算法](https://www.luogu.com.cn/blog/368107/another-On-O1-RMQ-algorithm) 做到 $O(n)-O(1)$ 。

于是我们在线性时间内完成了这个问题。

```cpp
#include<bits/stdc++.h>
using namespace std;

#ifdef ONLINE_JUDGE
static char buf[1000000],*p1=buf,*p2=buf;
#define getchar() p1==p2&&(p2=(p1=buf)+fread(buf,1,1000000,stdin),p1==p2)?EOF:*p1++
#endif

inline int read(){
    register int x = 0,f = 1;
    register char c = getchar();
    for(;c < '0' || c > '9';c = getchar())
    	if(c == '-') f = -1;
    for(;c >= '0' && c <= '9';c = getchar())
        x = x * 10 + (c ^ '0');
    return x * f;
}

typedef long long ll;

const int N = 1e5 + 5;

int n,m,k,prv[N],nxt[N],stk[N],tp;
ll a[N],fl[N],fr[N],sl[N],sr[N];

namespace RMQ{
	const int Blk = 28,SIZ = N;
	
	int bl[N],bg[SIZ],ed[SIZ];
	int pre[N],suf[N];
	int st[17][SIZ];
	unsigned val[N];
	
	int cmp(int x,int y){ return a[x] < a[y] ? x : y; }
	
	void init(){
		for(int i = 1;i <= n;++i) pre[i] = suf[i] = i;
		int C = (n - 1) / Blk + 1;
		for(int i = 1;i <= C;++i){
			bg[i] = ed[i - 1] + 1;
			ed[i] = i != C ? bg[i] + Blk - 1 : n;
			for(int j = bg[i];j <= ed[i];++j)
				st[0][bl[j] = i] = cmp(st[0][i],j);
			for(int j = bg[i] + 1;j <= ed[i];++j)
				pre[j] = cmp(pre[j],pre[j - 1]);
			for(int j = ed[i] - 1;j >= bg[i];--j)
				suf[j] = cmp(suf[j],suf[j + 1]);
		}
		for(int j = 1;(1 << j) <= C;++j)
			for(int i = 1;i + (1 << j) - 1 <= C;++i)
				st[j][i] = cmp(st[j - 1][i],st[j - 1][i + (1 << (j - 1))]);
		for(int i = 1;i <= C;++i){
			for(int j = bg[i],tp = 0;j <= ed[i];++j){
				if(j != bg[i]) val[j] = val[j - 1];
				while(tp && a[j] <= a[stk[tp] + bg[i] - 1]) val[j] ^= 1u << stk[tp--];
				val[j] ^= 1u << (stk[++tp] = j - bg[i] + 1); 
			}
		}
	}
	
	int qry(int l,int r){
		if(bl[l] == bl[r]) return l + __builtin_ctz(val[r] >> (l - bg[bl[l]] + 1));
		if(bl[l] + 1 == bl[r]) return cmp(suf[l],pre[r]);
		int i = __lg(bl[r] - bl[l] - 1);
		return cmp(cmp(suf[l],pre[r]),cmp(st[i][bl[l] + 1],st[i][bl[r] - (1 << i)]));
	}
}

typedef unsigned long long ull;
ull s,A,B,C,lastans,ans;
ull rnd(){ return s ^= (A + B * lastans) % C;}

int main(){
	n = read(),m = read(),k = read();
	for(int i = 1;i <= n;++i) a[i] = read();
	if(k) s = read(),A = read(),B = read(),C = read();
	a[0] = a[n + 1] = 2e9;
	RMQ::init();
	for(int i = 1;i <= n + 1;++i){
		while(tp && a[stk[tp]] > a[i]) nxt[stk[tp--]] = i;
		prv[i] = stk[tp]; stk[++tp] = i;
	}
	for(int i = 1;i <= n;++i)
		sr[i] = sr[i - 1] + (fr[i] = a[i] * (i - prv[i]) + fr[prv[i]]);
	for(int i = n;i >= 1;--i)
		sl[i] = sl[i + 1] + (fl[i] = a[i] * (nxt[i] - i) + fl[nxt[i]]);
	for(int l,r,p;m--;){
		if(!k) l = read(),r = read();
		else {
			l = rnd() % n + 1,r = rnd() % n + 1;
			if(l > r) swap(l,r);
		}
		p = RMQ::qry(l,r);
		ll Vr = sr[r] - sr[p] - fr[p] * (r - p);
		ll Vl = sl[l] - sl[p] - fl[p] * (p - l);
		lastans = ((a[p] * (p - l + 1) * (r - p + 1) + Vr + Vl));
		ans ^= lastans;
	}
	return printf("%llu\n",ans),0;
}
```
