# powerful number 筛
## 整体思想
**定义**：powerful number 为一个数其质因子分解的所有质因子幂次都大于等于 2。形式化即：
$$n=\sum_{i=1}^kp_i^{k_i},k_i\ge 2$$
**性质**：小于等于 n 的 powerful number 只有 $O(\sqrt n)$ 个。
>**证明**：
>考虑一个 powerful number，一定可以表示为 $a^2b^3,a\in\N,b\in\N$ 的形式。因为它的质因子幂次 $k_i$ 都大于等于 $2$，利用 Frobenius 硬币问题的结论，$k_i$ 都可以表示成 $k_i=2x+3y$ 的形式。所以可以枚举 $a$ 求得数量为：
>$$O \left ( \sum_{a=1}^{\sqrt n}\left (\frac{n}{a^2}\right )^{\frac{1}{3}} \right )$$
>$$=O \left ( \int_{1}^{\sqrt n}\left (\frac{n}{x^2}\right )^{\frac{1}{3}} dx\right )$$
>$$=O\left(\sqrt n\right)$$
所以可以把积性函数向 powerful number 上靠，获得优秀的时间负责度。

## 题目分析
本题求积性函数 $f(x)$ 的前缀和。先考虑一个积性 $g(x)$ 满足 $g(p)=f(p)$，$p$ 为质数。即：
$$g(p)=p(p-1)$$
可以联想到
$$g(p)=p\varphi (p)$$
那么再考虑一个积性函数 $h(x)$，使得 $f=g*h$（迪利克雷卷积），所以
$$f(p)=g(1)h(p)+g(p)h(1)$$
积性函数 $g(1)=h(1)=1$。所以
$$f(p)=h(p)+g(p)$$
$$h(p)=0$$
所以 $h(x)$ 中只要有一个质因子是一次的，$h(x)$就等于 $0$ ，即 $h(x)$ 只在 powerful number 处有非零值。

接下来推一下要求的柿子：
$$\sum_{i=1}^nf(i)$$
$$=\sum_{i=1}^n(g*h)(i)$$
$$=\sum_{i=1}^n\sum_{d|n}h\left(d\right)g\left(\frac{n}{d}\right)$$
$$=\sum_{d=1}^nh(d)\sum_{i=1}^{ \left \lfloor \frac{n}{d} \right \rfloor }g(i)$$

$$=\sum_{d=1}^nh(d)sum_g\left(\left \lfloor \frac{n}{d} \right \rfloor \right)$$
后半部分所有 $sum_g\left(\left \lfloor \frac{n}{d} \right \rfloor \right)$ 的值刚好可以用杜教筛一次求出。

关注前半部分，因为只有在 powerful number 处有值，所以可以直接 dfs 每个 powerful number（记为 $x$），只要能快速求出 $h(x)$ 就好了。

因为 $h$ 是积性函数，所以直接考虑 $h(p^k)$。

开始推柿子：
$$f(p^k)=(g*h)(p^k)$$
$$f(p^k)=\sum_{i=0}^kg(p^i)h(p^{k-i})$$
$$g(p^i)=p^i\varphi(p^i)=p^i(p-1)p^{i-1}=p^{2i-1}(p-1),i\ge1$$
注意**该代换不能应用于 $i=0$ 的情况**。
$$p^k(p^k-1)=h(p^k)+\sum_{i=1}^kp^{2i-1}(p-1)h(p^{k-i})$$
其实这个时候 $h(p^k)$ 已经可以 $O(\log n)$ 递推求了，足够通过，不过可以继续推下去。
$$p^k(p^k-1)=h(p^k)+\sum_{i=1}^kp^{2i-1}(p-1)h(p^{k-i})$$
1. $$p^k(p^k-1)=h(p^k)+(p-1)\sum_{i=0}^{k-1}p^{2k-2i-1}h(p^{i})$$
$$p^{k-1}(p^{k-1}-1)=h(p^{k-1})+(p-1)\sum_{i=0}^{k-2}p^{2k-2i-3}h(p^{i})$$
2. $$p^{k+1}(p^{k-1}-1)=p^2h(p^{k-1})+(p-1)\sum_{i=0}^{k-2}p^{2k-2i-1}h(p^{i})$$
两柿相减：
$$p^{2k}-p^k-p^{2k}+p^{k+1}=h(p^k)-p^2h(p^{k-1})+(p-1)ph(p^{k-1})$$
$$p^{k+1}-p^k=h(p^k)-ph(p^{k-1})$$
$$p-1=\frac{h(p^k)}{p^k}-\frac{h(p^{k-1})}{p^{k-1}}$$
RHS 的两项同构了，可以直接求和累加，一共有 $k-1$ 个 $p-1$：
$$\frac{h(p^k)}{p^k}=(k-1)(p-1)$$
$$h(p^k)=(k-1)(p^{k+1}-p^k)$$
这样就可以直接计算 $h$ 了。
## code
```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e6+5,mod=1e9+7,_2=500000004,_6=166666668;
int get(int x){return (x%mod+mod)%mod;}
int p[N],tot,phi[N];
int sumg[N],ans,n;
unordered_map<int,int> mp;
bitset<N> vis; 
void init(int n){
	phi[1]=1;
	for(int i=2;i<=n;i++){
		if(!vis[i]) p[++tot]=i,phi[i]=i-1;
		for(int j=1;j<=tot&&i*p[j]<=n;j++){
			int x=i*p[j];vis[x]=1;
			if(i%p[j]) phi[x]=phi[i]*phi[p[j]];
			else{phi[x]=phi[i]*p[j];break;}
		}
	}
	for(int i=1;i<=n;i++) sumg[i]=(sumg[i-1]+phi[i]*i%mod)%mod;
}
int getsum(int n){
	if(n<=2e6) return sumg[n];
	if(mp.count(n)) return mp[n];
	int res=n%mod*((n+1)%mod)%mod*((2*n+1)%mod)%mod*_6%mod;
	for(int l=2,r;l<=n;l=r+1){
		r=n/(n/l);
		res=get(res-((r-l+1)%mod)%mod*((l+r)%mod)%mod*_2%mod*getsum(n/l)%mod);
	}
	return mp[n]=res;
}
void dfs(int x,int i,int h){
	if(i>tot||x*p[i]>n){
		ans=(ans+h*getsum(n/x)%mod)%mod;
		return;
	}
	dfs(x,i+1,h);
	for(int k=2,y=p[i]*p[i];x*y<=n;y*=p[i],k++)
		dfs(x*y,i+1,get(y%mod*(p[i]-1)%mod*(k-1)%mod*h));
}
signed main(){
	init(2e6),cin>>n;
	getsum(n),dfs(1,1,1);
	cout<<get(ans);
	return 0;
}
```
