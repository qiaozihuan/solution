~~本来只是想学一个牛顿迭代求高精度除法的，没想到捅了多项式的老窝~~

前置知识：[多项式乘法（NTT）](https://www.luogu.com.cn/article/sj904zsz)。

## 算法介绍：倍增法

首先我们需要知道多项式的一个性质（先乘后模等于先模后乘）：

$$F(x) \cdot G(x) \bmod x^n = (F(x) \bmod x^n)(G(x) \bmod x^n) \bmod x^n$$

原因是更高次项一定不会产生贡献。

所以我们就可以求出 $F^{-1}(x) \bmod x^m(m \ge n)$，然后输出 $x^0 \sim x^{n-1}$ 系数即可。

---

考虑倍增法，也就是说考虑如何在已经求出 $F^{-1}(x) \bmod x^m$ 时求出 $F^{-1}(x) \bmod x^{2m}$。

先考虑边界条件 $m=1$。显然一个只有常数项的多项式的逆就是常数项的逆元。

我们考虑如果求出了 $F^{-1}(x) \bmod x^{m}$，如何求出 $F^{-1}(x) \bmod x^{2m}$。

假设

$$F(x) \cdot G'(x) \equiv 1 \pmod {x^{m}}\\
F(x) \cdot G(x) \equiv 1\pmod {x^{2m}}$$

则我们已知 $F(x),G'(x)$，要求 $G(x)$。

也就是说

$$G(x)-G'(x)\equiv0 \pmod{x^{m}}$$

两边同时平方

$$G^2(x)-2G(x)G'(x)+G'^2(x) \equiv 0\pmod{x^{2m}}$$


同时乘上 $F(x)$，由于 $F(x) \cdot G(x) \equiv 1\pmod {x^{2m}}$ 可得

$$G(x)\equiv G'(x)(2-G'(x)F(x)) \pmod{x^{2m}}$$

于是我们每次倍增的时候套上 NTT 优化多项式乘法，就能做到 $O(n \log n)$。

## 正确性 & 时间复杂度分析

正确性显然。~~因为是推式子推的~~

时间复杂度 $T(n) = T(\frac n2) + O(n \log n)=O(n \log n)$。

## 代码实现

注意求 $G(x)\bmod x^{2m}$ 的时候每一步都要对 $x^{2m}$ 取模（包括 $F(x)$）。不取模不仅会让你的复杂度变成 $O(n\log^2 n)$，还可能让你的答案出错。

递归版本、需要额外空间的 NTT 有点卡常。预处理原根及逆元即可，或者你也可以使用循环版本的 NTT。

```cpp
#include<bits/stdc++.h>
using namespace std; 
typedef long long ll;
const int mod=998244353,N=(1<<20)+5,maxn=1<<21;

int W[maxn],invW[maxn];

inline ll fstp(ll a,ll b){
    ll ans=1,x=a;
    while(b){
        if(b&1)ans=ans*x%mod;
        x=x*x%mod,b>>=1;
    }
    return ans;
}

void Nearly_Totally_TLE(int n,ll* a,int type){
    if(n==1)return;
    ll*a1=new ll[n>>1],*a2=new ll[n>>1];
    for(int i=0;i<n;++i)if(i&1)a2[i/2]=a[i];else a1[i/2]=a[i];
    Nearly_Totally_TLE(n>>1,a1,type),Nearly_Totally_TLE(n>>1,a2,type);
    ll wmul=(type==1?W[n]:invW[n]),w=1;
    for(int i=0;i<(n>>1);++i)a[i]=(a1[i]+w*a2[i])%mod,a[i+(n>>1)]=((a1[i]-w*a2[i])%mod+mod)%mod,w=w*wmul%mod;
    delete[] a1;
    delete[] a2;
}

inline void mul(int n,ll*f,ll*g){
	Nearly_Totally_TLE(n,f,1);
	Nearly_Totally_TLE(n,g,1);
	for(int i=0;i<n;++i)f[i]=f[i]*g[i]%mod;
	Nearly_Totally_TLE(n,f,-1);
	for(int i=0;i<n;++i)f[i]=f[i]*fstp(n,mod-2)%mod;
}

int n,nn=1;
ll f[N],g[N],tmp[N],tmp2[N];

int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=0;i<n;++i)cin>>f[i];
	for(int i=1;i<maxn;i<<=1)W[i]=fstp(3,(mod-1)/i),invW[i]=fstp(fstp(3,mod-2),(mod-1)/i);
	g[0]=fstp(f[0],mod-2);
	int m=1;
	while((m>>1)<=n){
		m<<=1;
		memcpy(tmp,f,sizeof(ll)*m);
		memcpy(tmp2,g,sizeof(ll)*m);
		mul(m<<1,tmp,tmp2);
		for(int i=0;i<m;++i)tmp[i]=(mod-tmp[i])%mod;
		for(int i=m;i<(m<<1);++i)tmp[i]=0;
		tmp[0]=(tmp[0]+2)%mod;
		mul(m<<1,g,tmp);
		for(int i=m;i<(m<<1);++i)g[i]=0;
	}
	for(int i=0;i<n;++i)cout<<g[i]<<' ';
	return 0;
}
```
