## 题面解释：
给定函数 $g$ 和整数 $k$，求函数 $f$ 使得 $g = f^k$（$f$ 的 $k$ 次狄利克雷卷积），且 $f_1=g_1=1$，对 $998244353$ 取模。

此处狄利克雷卷积要求对于每个 $n$，计算所有 $d\ |\ n$ 时函数值乘积之和。

## 思路分析：
由于 $k$ 很大，显然不能直接卷积。关键点在于利用生成函数，将问题转化为计算 $g$ 的自然对数，然后 $\div k$ 得到 $f$ 的自然对数，再指数还原。

级数展开计算卷积下的指对函数。即先计算 $\ln(g)$，在此基础上设 $h=\frac{\ln(g)}{k}$，再计算 $\exp(h)$。根据题目要求注意要先把 $g_1$ 设为 $0$。

两次卷积部分详见 $c$ 与 $\_c$ 转移的两个代码片段，这里不难实现。单次卷积时间复杂度为 $O(\sum \frac{n}{i})$ 即 $O(n\log n)$。

级数展开为 $O(\log n)$ 级别，总时间复杂度 $O(n\log^2 n)$，在十万级别的数据下可以轻松通过（我不认为这个做法你会有逆天大常数）。
## AC Code:
赛时代码，十分丑陋，不喜轻喷。

出去卷积部分的 $c$ 与 $\_c$ 以外，其他的 $\_$ 意义均为逆元。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+10,mod=998244353;
int n,k,m=30,g[N],p[N],_p[N],_[N],c[N],_c[N],h[N],f[N];
inline int qpow(int x,int y){
	int res=1;
	while(y){
		if(y&1)res=res*x%mod;
		y>>=1,x=x*x%mod;
	}return res;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
    cin>>n>>k;
    for(int i=1;i<=n;i++)cin>>g[i];
	if(g[1]^1){cout<<-1;return 0;}
	p[0]=1,g[1]=0;
	for(int i=1;i<=m;i++)
		_[i]=qpow(i,mod-2),
		p[i]=p[i-1]*i%mod,
		_p[i]=qpow(p[i],mod-2);
	for(int i=1;i<=n;i++)
		c[i]=g[i];
	for(int i=1;i<=m;i++){
		int v=_[i];
		if(!(i&1))v=mod-v;
		for(int j=1;j<=n;j++)
			h[j]=(h[j]+v*c[j])%mod;
        for(int l=1;l<=n;l++)if(c[l])
			for(int r=1;r<=n/l;r++){
				int x=l*r;if(x<=n)
				_c[x]=(_c[x]+c[l]*g[r])%mod;
			}
		for(int j=1;j<=n;j++)
			c[j]=_c[j],_c[j]=0;
	}
	int _k=qpow(k,mod-2);
	for(int i=1;i<=n;i++)
		h[i]=h[i]*_k%mod,c[i]=0;
	c[1]=f[1]=1;
	for(int i=1;i<=m;i++){
		for(int l=1;l<=n;l++)if(c[l])
			for(int r=1;r<=n/l;r++){
				int x=l*r;if(x<=n)
				_c[x]=(_c[x]+c[l]*h[r])%mod;
			}
		for(int j=1;j<=n;j++)
			c[j]=_c[j],_c[j]=0,
			f[j]=(f[j]+c[j]*_p[i])%mod;
	}
	for(int i=1;i<=n;i++)
		cout<<f[i]<<' ';
	return 0;
}

```
