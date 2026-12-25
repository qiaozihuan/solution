# 基本原理
令数论函数 $f$，所求为 $S(x)=\sum\limits_{i=1}^{n}f(i)$。\
先设一个数论函数为 $g$。\
求 $f$ 与 $g$ 的 Dirichlet 卷积的前缀和：
$$\sum_{i=1}^{n}(f\ast g)(i)=\sum_{i=1}^{n}\sum_{k|i}f(\frac{i}{k})g(k)$$
考虑对于每个 $g(k)$，在 $i$ 不变时，当且仅当 $k|i$ 时对上式有贡献 $f(\frac{i}{k})g(k)$。\
也就是：
$$\sum_{k=1}^{n}g(k)\sum_{k|i,i\le n}f(\frac{i}{k})$$
后一个 $\sum$ 中，符合条件的 $i=kp,p\in\Z$，得 $p \le \lfloor\frac{n}{k}\rfloor$，因此：
$$\sum\limits_{k|i}f(\frac{i}{k})=\sum\limits_{p}f(p)=\sum\limits_{p=1}^{\lfloor\frac{n}{k}\rfloor}f(p)=S(\lfloor\frac{n}{k}\rfloor)$$
得出：
$$\sum_{i=1}^{n}(f\ast g)(i)=\sum_{k=1}^{n}g(k)S(\lfloor\frac{n}{k}\rfloor)$$
把有 $g(1)$ 的部分拆出来：
$$\sum_{k=1}^{n}g(k)S(\lfloor\frac{n}{k}\rfloor)=g(1)S(n)+\sum_{k=2}^{n}g(k)S(\lfloor\frac{n}{k}\rfloor)$$
从而：
$$\sum_{i=1}^{n}(f\ast g)(i)=g(1)S(n)+\sum_{k=2}^{n}g(k)S(\lfloor\frac{n}{k}\rfloor)$$
得到经典的式子：
$$g(1)S(n)=\sum_{i=1}^{n}(f\ast g)(i)-\sum_{k=2}^{n}g(k)S(\lfloor\frac{n}{k}\rfloor)$$
当函数 $f\ast g$ 和 $g$ 可以快速计算前缀和时，一般可以用杜教筛。
# 莫比乌斯函数
因为 $\varepsilon=\mu\ast \mathbf{1}$，有：
$$
\begin{aligned}
\mathbf{1}(1)S(n)&=\sum_{i=1}^{n}\varepsilon(i)-\sum_{k=2}^{n}\mathbf{1}(k)S(\lfloor\frac{n}{k}\rfloor)\\
S(n)&=1-\sum_{k=2}^{n}S(\lfloor\frac{n}{k}\rfloor)
\end{aligned}
$$
这里略去时间复杂度分析（~~太难了我不会~~），由 [OI-wiki](https://oi-wiki.org/math/number-theory/du/#%E6%97%B6%E9%97%B4%E5%A4%8D%E6%9D%82%E5%BA%A6) 可知，先处理前 $m$ 项时，时间复杂度为 $O(T_0(m)+\frac{n}{\sqrt m})$，这里为 $T_0(m)=O(m)$，取 $m=n^\frac{2}{3}$ 时最优。\
最后递归求解即可，注意将求得的所有 $S$ 的值记忆化，不然复杂度会假掉。
# 欧拉函数
$\varphi*\mathbf{1}=\text{id}$，由小学数学可知：
$$S(n)=\frac{1}{2}n(n+1)-\sum_{k=2}^{n}S(\lfloor\frac{n}{k}\rfloor)$$
# Code
```cpp
#include<iostream>
#include<map> 
#define int long long
using namespace std;
const int N=2e6;
int mo[N],summo[N];
int phi[N],sumphi[N];
map<int,int>mpmo;
map<int,int>mpphi; 
int findmo(int x){
	if(x<N)return summo[x];
	if(mpmo[x])return mpmo[x];
	int res=1;
	for(int i=2,j;i<=x;i=j+1){
		j=x/(x/i);
		res-=findmo(x/i)*(j-i+1);
	}
	return mpmo[x]=res;
}
int findphi(int x){
	if(x<N)return sumphi[x];
	if(mpphi[x])return mpphi[x];
	int res=x*(x+1)/2; 
	for(int i=2,j;i<=x;i=j+1){
		j=x/(x/i);
		res-=(findphi(x/i))*(j-i+1);
	}
	return mpphi[x]=res;
}
int prime[N],cnt;bool no[N];
void Euler(){
	mo[1]=1,phi[1]=1;
	for(int i=2;i<N;i++){
		if(!no[i])prime[++cnt]=i,mo[i]=-1,phi[i]=i-1;
		for(int j=1;i*prime[j]<N&&j<=cnt;j++){
			no[i*prime[j]]=true;
			if(i%prime[j]==0){
				phi[i*prime[j]]=prime[j]*phi[i];
				break;
			}
			mo[i*prime[j]]=-mo[i];
			phi[i*prime[j]]=(prime[j]-1)*phi[i];
		}
	}
	for(int i=1;i<N;i++){
		summo[i]=summo[i-1]+mo[i];
		sumphi[i]=sumphi[i-1]+phi[i];
	}
}
int T,n;
signed main(){
	scanf("%lld",&T);
	Euler();
	while(T--){
		scanf("%lld",&n);
		printf("%lld %lld\n",findphi(n),findmo(n));
	}
	return 0;
}
```
# Notice
- 注意数论分块起点为 $2$，否则可能 MLE
- 一定要有记忆化
- 开 `long long`
