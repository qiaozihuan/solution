不妨考虑一个产生 HILO 的数对 $(l,r)$（其中 $l \le x < r$）。（题目的 $0.5$ 限制转化为询问小于等于 $x$ 都会得到 LO。）

则使 $(l,r)$ 产生一个 HILO 的排列需要满足这样几个条件：

- $r$ 在 $l$ 前。
- $r$ 和 $l$ 都是有效的询问。
- $r$ 和 $l$ 之间没有有效的询问。

设 $l$ 之前最后一个有效的 LO 询问是 $k$（没有则记为 $0$），那么上面那几个限制就变成了 $(k,r)$ 之间的数（除 $l$）必须出现在 $l$ 后。容易发现对于任意 $r,k$，每一个 $k<l\le x$ 的 $l$ 的答案是相同的。

当 $k=0$ 时，固定 $r,l$ 以及 $(0,r)$ 之间的数的位置，并把这 $r$ 个数放在排列里，剩下的随便排，方案数总共是 $\dfrac{n!(r-2)!}{r!}$ 的，此时 $l$ 有 $x$ 种可能。

当 $k \ne 0$ 时，类似地固定 $k,r,l$ 以及 $(k,r)$ 之间的数，方案数是 $\dfrac{n!(r-2)!}{(r+1)!}$ 的，$l$ 有 $x-k$ 种选法。方案数的式子是因为你在 $r+1$（或 $r$）个数的排列里固定了 $2$ 或 $3$ 个。

把所有 $0 \le k \le x,x < r \le n$ 的答案加起来就是最后的答案了。现在已经 $O(n^2)$。

完了吗？没有。记 $s_n=\sum_{i=2}^{n} \dfrac{(i-2)!}{(i+1)!}$，$p_n=\sum_{i=2}^{n} \dfrac{(i-2)!}{i!}$，$d_n=\sum_{i=1}^{n} s_i$，$f_n=\sum_{i=1}^{n} is_i$，你发现你可以把整个和式表示成关于 $s,p,d,f$ 的不带求和符号的式子（答案即为 $n!((p_n-p_x)x+f_{n-1}-f_{n-x}-f_{x-1}-(n-x)(d_{n-1}-d_{n-x}))$），于是你可以 $O(n)$ 预处理、$O(1)$ 回答了。可能需要线性处理逆元。

那个答案式子是怎么推出来的，留作习题。化简和式的一个方法是找和式里相同的部分，提取成前缀和。

注意特判 $x=0$。

:::info[Code Time]
```
#include <bits/stdc++.h>
using namespace std;
const int N=5007,mod=1000000007;
int fa[N],fi[N],s[N],p[N],d[N],f[N];
int inv(int a){
	int b=mod-2;
	int ans=1;
	for(;b;b>>=1,a=1ll*a*a%mod) if(b&1) ans=1ll*ans*a%mod;
	return ans;
}
int main(){ 
	cin.tie(0)->sync_with_stdio(0);
	fa[0]=1;
	for(int i=1;i<N;i++) fa[i]=1ll*i*fa[i-1]%mod;
	fi[N-1]=inv(fa[N-1]);
	for(int i=N-1;i;i--) fi[i-1]=1ll*i*fi[i]%mod;
	for(int i=2;i+1<N;i++) s[i]=(s[i-1]+1ll*fa[i-2]*fi[i+1])%mod;
	for(int i=2;i<N;i++) p[i]=(p[i-1]+1ll*fa[i-2]*fi[i])%mod;
	for(int i=1;i<N;i++) d[i]=(d[i-1]+s[i])%mod;
	for(int i=1;i<N;i++) f[i]=(f[i-1]+1ll*i*s[i])%mod;
	int n,x;
	cin>>n>>x;
	if(!x) cout<<"0\n";
	else cout<<1ll*((1ll*(p[n]-p[x])*x+f[n-1]-f[n-x]-f[x-1]-1ll*(n-x)*(d[n-1]-d[n-x]))%mod+mod)*fa[n]%mod<<'\n'; //取模不规范，爆零两行泪。
	return 0;
}
```
:::
