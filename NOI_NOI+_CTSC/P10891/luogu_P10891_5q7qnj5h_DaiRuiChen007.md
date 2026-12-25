[Problem Link](https://www.luogu.com.cn/problem/P10891)

**题目大意**

> 给定 $n$ 阶排列 $a_1\sim a_n$，定义 $S_i$ 表示 $a[i,n]$ 的前缀最大值对应的下标集合。
>
> $q$ 次询问给定 $l,r$，求 $\sum_{l\le x\le y\le r} |S_x\cup S_y|-\sum_{x<l\le r<y} |S_x\cup S_y|$。
>
> 数据范围：$n,q\le 10^7$。

**思路分析**

显然 $|S_x\cup S_y|$ 不好求，但可以用容斥原理转成 $|S_x\cap S_y|$。

考虑这个东西怎么刻画，不妨设 $x<y$，那么 $S_x\cap S_y$ 等于 $S_x$ 中 $\ge y$ 的元素构成的集合。

但这个刻画方式依然关系 $S_x$ 的具体结构，考虑另一种刻画方法，找到 $S_x$ 中 $<y$ 的最大元素 $z$，容易发现插入 $z$ 后 $S_z=S_x\cap S_y+\{z\}$。

又因为对于所有 $i\in [x,y),|S_x\cap S_y|<S_i$，因此 $|S_x\cap S_y|=\min_{i=x}^{y-1}|S_i|-1$。

这样我们就成功地将问原式转成和 $S$ 无关的结构了。

设 $f(L,R)=\sum_{x\in L,y\in R,x\le y}|S_x\cap S_y|$，那么我们要求的就是 $f([1,l),(r,n])-f([l,r],[l,r])$，不难发现这就等于 $f([1,n],[1,n])-f([1,r],[1,r])-f([l,n],[l,n])$。

那么我们只要预处理 $L_i=f([1,i],[1,i])$ 和 $R_i=f([i,n],[i,n])$ 即可，用单调栈维护 $i\to i-1/i+1$ 时的变化量（所有后缀 $\min$ 之和）即可，这是容易的。

时间复杂度 $\mathcal O(n+q)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=1e7+5,MOD=998244353;
int n,X,C,q,a[MAXN];
int stk[MAXN],tp,pre[MAXN],s[MAXN];
int fl[MAXN],fr[MAXN];
ll W(ll x) { return x*(x+1)>>1; }
signed main() {
	scanf("%d%d%d%d",&n,&X,&C,&q);
	iota(a+1,a+n+1,1);
	for(int i=1,l,r;i<=C;++i) {
		l=(1ll*X*(X^i))%n+1;
		r=(X^(1ll*i*i))%n+1;
		swap(a[l],a[r]);
	}
	for(int i=n;i>=1;--i) {
		while(tp&&a[stk[tp]]<a[i]) pre[stk[tp--]]=i+1;
		stk[++tp]=i,s[i]=tp;
	}
	for(int i=1;i<=tp;++i) pre[stk[i]]=1;
	stk[tp=0]=0;
	for(int i=1,sum=0;i<n;++i) {
		while(tp&&s[stk[tp]]>s[i]) {
			sum=(sum-1ll*(s[stk[tp]]-1)*(stk[tp]-stk[tp-1]))%MOD,--tp;
		}
		sum=(sum+1ll*(s[i]-1)*(i-stk[tp]))%MOD,stk[++tp]=i;
		if(sum<0) sum+=MOD;
		fl[i+1]=(fl[i]+sum)%MOD;
	}
	stk[tp=0]=n;
	for(int i=n-1,sum=0;i>=1;--i) {
		while(tp&&s[stk[tp]]>s[i]) {
			sum=(sum-1ll*(s[stk[tp]]-1)*(stk[tp-1]-stk[tp]))%MOD,--tp;
		}
		sum=(sum+1ll*(s[i]-1)*(stk[tp]-i))%MOD,stk[++tp]=i;
		if(sum<0) sum+=MOD;
		fr[i]=(fr[i+1]+sum)%MOD;
	}
	for(int i=1;i<=n;++i) s[i]=(s[i]+s[i-1])%MOD;
	int res=0;
	for(int o=1,l,r;o<=q;++o) {
		l=(1ll*X*o+(X^(1ll*X*o)))%n+1;
		r=(X-o+(X^(X+o)))%n+1;
		if(l>r) swap(l,r);
		int ans=(1ll*(r-l+1)*(s[r]-s[l-1])%MOD+fl[n]-fl[r]-fr[l])%MOD;
		ans=(ans-1ll*(l-1)*(s[n]-s[r])%MOD-1ll*(n-r)*s[l-1]%MOD)%MOD;
		if(ans<0) ans+=MOD;
		res^=ans;
	}
	printf("%d\n",res);
	return 0;
}
```
