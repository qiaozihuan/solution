别人单 $\log$ 随便过，我 $\log\log$ 还要卡常，先天大常数圣体属于是了。

考虑多项式。

我们考虑单词询问。

注意本篇题解的 $f$ 与题面 $f$ 定义不同。

计算 $f(d)$ 表示最大公因数是 $d$ 的序列的个数。

直接算不好算，考虑设 $g(d)$ 表示最大公因数是 $d$ 倍数的数个数，我们显然有 $g(d)=\lfloor \frac{m}{d}\rfloor^n$。然后对 $g$ 从后往前每个人减去它倍数的 $f$ 的值。

具体的，$f(x)=g(x)-\sum_{d=2}^{dx\le m}f(dx)$。

这样就是 $O(m^2(\log m+\log n))$。

太劣了，考虑刻画。

首先这个从后往前扫十分妨碍刻画，考虑强制要求用 $g$ 表示 $f$。

容易看出，$f(x)$ 仅由 $g(y)$ 满足 $y$ 是 $x$ 倍数的 $g(y)$ 贡献。

$g(ax)$ 对 $f(x)$ 贡献只和 $a$ 有关。

也就是 $f(x)=\sum_{d=1}^{dx\le m}u(d)g(dx)$。

我们考虑怎么解出来 $u$ 函数。

考虑 $g$ 由 $f$ Dirichlet 后缀和得到。

$g(x)=\sum_{d=1}^{dx\le m}f(dx)$。

套一起，考虑 $g(ax)$ 对 $g(x)$ 贡献是 $[a=1]$ 次。

我们需要满足 $\sum_{d|a}u(d)=[a=1]$。

这不是莫反么？

于是解出来 $u(x)=\mu(x)$。

那么就是 $f(x)=\sum_{d=1}^{dx\le m}\mu(d)g(dx)$。

答案是 $\sum_{i=1}^m i^2f(i)$。

$\sum_{i=1}^m i^2f(i)=\sum_{i=1}^m i^2\sum_{d=1}^{di\le m}\mu(d)g(di)=\sum_{c=1}^mg(c)\sum_{d|c}\mu(d)(\frac{c}{d})^2$。

我们设 $r(i)=i^2$，设 $p(i)$ 是 $\mu$ 和 $r$ 的 Dirichlet 卷积，由于二者都是积性函数，因此 $p$ 也是积的，可以线性预处理。

于是改成计算 $\sum_{c=1}^mg(c)p(c)$。

因为 $a^n$ 是积性函数，$n,m$ 同阶，所以可以预处理，做到 $O(\frac{m}{\log m}\log n)=O(m)$。

然后 $g(x)$ 可以直接调用算，然后单次算复杂度降到了 $O(m)$，总复杂度 $O(m^2)$，~~经过这么复杂的推导，我们去掉了整整一只 $\log$ 并且多拿了 $0$ 分！！！~~。

不过这个东西看着有前途多了。

我们不能一起算的一个原因是 $g$ 在 $m$ 不同时不同。

我们考虑重新化开。

$\sum_{c=1}^mg(c)p(c)=\sum_{c=1}^m\lfloor \frac{m}{c}\rfloor^np(c)$。

似乎可以前缀和数论分块算单次，做到单次询问是根号的，多了 $5$ 分。

不过说到整数分块，我们想到我们或许可以调和级数。

对于每个 $1\le c\le m$，分别考虑对整体的贡献。

根据 $\lfloor \frac{m}{c}\rfloor$ 贡献不同，每段分别区间加 $p(c)$ 乘上这一段 $\lfloor \frac{m}{c}\rfloor^n$ 的值。

树状数组又多 $5$ 分，差分跑很快，能过 $10^7$，拿到了 $60$ 分。

这个东西似乎已经瓶颈了，但是如果我们考虑对差分数组的贡献呢？

设答案函数是 $ans(x)$，差分后是 $s(x)$。

$c$ 对 $s(x)$ 贡献是所有 $x$ 是 $c$ 的倍数，不妨写为 $ac$，使得 $s(ac)$ 增加 $(a^n-(a-1)^n)p(c)$。

于是我们设 $a^n$ 差分数组为 $t(a)$，注意 $t$ 不是积性函数。

$s(x)=\sum_{d|x}t(d)p(\frac{x}{d})$。

这不又是 Dirichlet 卷积。

$p$ 是积性函数，所以卷积做到 $O(m\log\log m)$，最后前缀和得到 $ans$ 即可。

积性卷非积性可以看 [Dirichlet 前缀和](https://www.luogu.com.cn/problem/P5495) 这道题。

关于卡常，记住取模和除法比你想象的还慢，所以取模次数常数优化力度很大。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353;
int ksm(int a,int b){
	int ans;
	ans=1;
	while(b){
		if(b&1){
			ans*=a;
			ans%=mod;
		}
		a*=a;
		a%=mod;
		b>>=1;
	}
	return ans;
}
int an[20000009];
int p[20000009];
int c[20000009];
int q[2000009];
bool vis[20000009];
int inn;
int jj(int a,int k){
	int cc;
	cc=1;
	for(int i=1;i<=k;i++){
		cc*=a;
	}
	int ans;
	ans=0;
	for(int i=1;i<=cc;i*=a){
		ans+=c[i]*p[cc/i];
		ans%=mod;
	}
	return ans;
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,m;
	cin>>n>>m;
	vis[1]=1;
	p[1]=1;
	c[1]=1;
	for(int i=2;i<=m;i++){
		if(!vis[i]){
			c[i]=ksm(i,n);
			p[i]=(i*i-1)%mod;
			q[++inn]=i;
		}
		for(int j=1;j<=inn&&q[j]*i<=m;j++){
			c[q[j]*i]=c[i]*c[q[j]]%mod;
			p[q[j]*i]=p[i]*(q[j]*q[j]-1)%mod;
			vis[q[j]*i]=1;
			if(i%q[j]==0){
				p[q[j]*i]=p[i]*(q[j]*q[j])%mod;
				break;
			}
		}
	}
	for(int t=m;t>=1;t--){
		c[t]=(c[t]-c[t-1]+mod)%mod;
		an[t]=c[t];
	}
	for(int i=1;i<=inn;i++){
		int v;
		v=q[i];
		for(int i=m/v*v;i>=v;i-=v){
			int c,cc;
			c=i;
			cc=1;
			c/=v;
			cc*=v;
			an[i]+=an[c]*p[cc];
            an[i]%=mod;
			while(c%v==0){
				c/=v;
				cc*=v;
				an[i]+=an[c]*p[cc];
				an[i]%=mod;
			}
		}
	}
	for(int i=1;i<=m;i++){
		an[i]%=mod;
		an[i]+=an[i-1];
		an[i]%=mod;
	}
	int ans;
	ans=0;
	for(int i=1;i<=m;i++){
		ans=ans*mod+an[i];
		ans%=1000000007;
	}
	cout<<ans;
	return 0;
}
```
