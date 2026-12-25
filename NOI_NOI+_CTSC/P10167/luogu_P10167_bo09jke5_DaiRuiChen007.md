[Problem Link](https://www.luogu.com.cn/problem/P10167)

**题目大意**

> 给定长度为 $n$ 的表达式，由数字和 $\texttt ?$ 组成，定义 $f(x)$ 表示把 $\texttt ?$ 替换成乘号或者数字串 $x$，得到的每个表达式的值之和，给定 $L,R$，求 $\sum_{i=L}^Rf(i)$。
>
> 数据范围：$n\le 2000,L,R\le10^{18}$。

**思路分析**

考虑单个 $f(x)$ 如何求，dp 设 $f_i$ 表示第 $i$ 个问号之前的答案，枚举上一个乘号所在位置，$f_i\sum _{j<i} f_j\times D(j,i)$，其中 $D(j,i)$ 表示第 $j,i$ 个问号之间的 $\texttt{?}$ 全填 $x$ 的数字串权值。

注意到 $x$ 位数一定的时候，每个区间对应的值都是关于 $x$ 的一次函数，因此答案必然是关于 $x$ 的 $\mathcal O(n)$ 次函数，自然考虑拉格朗日插值。

我们可以对于每个位数 $d$，枚举 $\mathcal O(n)$ 个 $x$，并算出 $f(x)$，插值求出 $f$ 前缀和在 $L-1,R$ 处的点值，注意位数必须是 $d$。

此时 $D(j,i)$ 可以被写成关于 $i,j$ 的若干个项，维护前缀和即可 $\mathcal O(n)$ dp。

时间复杂度 $\mathcal O(n^2\log V)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=2005,MOD=1e9+7,i10=700000005;
ll ksm(ll a,int b=MOD-2) { ll s=1; for(;b;a=a*a%MOD,b>>=1) if(b&1) s=s*a%MOD; return s; }
char s[MAXN];
int n,m,a[MAXN];
ll L,R,f[MAXN],z[MAXN],dg[MAXN],pw[MAXN],ipw[MAXN],ans,cof[MAXN];
ll eval(int l,int r) { return (dg[r]-dg[l-1]*pw[r]%MOD*ipw[l-1]%MOD+MOD)%MOD; }
ll eval(ll x) {
	if(x<0) return 0;
	if(x<=n) return z[x];
	ll S=0,prd=1;
	for(int i=0;i<=n;++i) prd=(x-i)%MOD*prd%MOD;
	for(int i=0;i<=n;++i) {
		S=(S+prd*ksm((x-i)%MOD)%MOD*cof[i]%MOD*z[i])%MOD;
	}
	return S;
}
void solve(ll sz) {
	ll bas=pow(10,sz),len=ksm(10,sz+1),inv=ksm(len);
	for(int q=0;q<=n&&q<bas*9;++q) {
		ll o=(bas+q)%MOD;
		dg[0]=0,pw[0]=ipw[0]=1;
		for(int i=1;i<=n;++i) {
			ll d,v,iv;
			if(s[i]=='?') d=len,iv=inv,v=o;
			else d=10,iv=i10,v=s[i]-'0';
			dg[i]=(dg[i-1]*d+v)%MOD;
			pw[i]=pw[i-1]*d%MOD;
			ipw[i]=ipw[i-1]*iv%MOD;
		}
		memset(f,0,sizeof(f)),f[0]=1;
		ll s1=1,s2=0;
		for(int i=1;i<=m;++i) {
			f[i]=(s1*dg[a[i]-1]+(MOD-s2)*pw[a[i]-1])%MOD;
			s1=(s1+f[i])%MOD;
			s2=(s2+f[i]*dg[a[i]]%MOD*ipw[a[i]])%MOD;
		}
		z[q]=f[m];
	}
	for(int i=1;i<=n;++i) z[i]=(z[i]+z[i-1])%MOD;
	if(R>=bas) ans=(ans+eval(min(10*bas-1,R)-bas))%MOD;
	if(L-1>=bas) ans=(ans+MOD-eval(min(10*bas-1,L-1)-bas))%MOD;
}
signed main() {
	scanf("%s%lld%lld",s+1,&L,&R),n=strlen(s+1);
	for(int i=0;i<=n;++i) {
		cof[i]=1;
		for(int j=0;j<=n;++j) if(i!=j) cof[i]=cof[i]*(i+MOD-j)%MOD;
		cof[i]=ksm(cof[i])%MOD;
	}
	for(int i=1;i<=n;++i) if(s[i]=='?') a[++m]=i;
	a[++m]=n+1;
	for(int i=0;i<18;++i) solve(i);
	printf("%lld\n",ans);
	return 0;
}
```
