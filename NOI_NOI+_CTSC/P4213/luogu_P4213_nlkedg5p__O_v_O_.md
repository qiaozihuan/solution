### 算法简介

对于数论函数 $f$，杜教筛可以在低于线性时间的复杂度内计算 $S(n)=\sum\limits_{i=1}^nf(i)$。

我们找一个积性函数 $g$，考虑其与 $f$ 的狄利克雷卷积：

$\begin{aligned}\sum\limits_{i=1}^n(f\ast g)(i)&=\sum\limits_{i=1}^n\sum\limits_{d\mid i}g(d)f\left(\frac{i}{d}\right)\\&=\sum\limits_{d=1}^ng(d)\sum\limits_{i=1}^{\left\lfloor\frac{n}{d}\right\rfloor}f(i)\\&=\sum\limits_{d=1}^ng(d)S\left(\left\lfloor\frac{n}{d}\right\rfloor\right)\end{aligned}$

$S(n)=g(1)S(n)$ 可以写成：$\sum\limits_{i=1}^ng(i)S\left(\left\lfloor\frac{n}{i}\right\rfloor\right)-\sum\limits_{i=2}^ng(i)S\left(\left\lfloor\frac{n}{i}\right\rfloor\right)$，即：

$$\sum\limits_{i=1}^n(f\ast g)(i)-\sum\limits_{i=2}^ng(i)S\left(\left\lfloor\frac{n}{i}\right\rfloor\right)$$

令 $f\ast g=h$，则：

$$g(1)S(n)=\sum\limits_{i=1}^nh(i)-\sum\limits_{i=2}^ng(i)S\left(\left\lfloor\frac{n}{i}\right\rfloor\right)$$

如果 $h$ 的前缀和是好求的，$g$ 的前缀和也是好求的，那么使用数论分块就可以递归快速求出 $S(n)$。

### 时间复杂度

若计算 $h$ 和 $g$ 的前缀和的时间复杂度均为 $O(1)$，则杜教筛复杂度为 $O(n^{\frac{3}{4}})$。

还可以优化：我们预处理出一部分 $S(1)\sim S(m)$ 再计算。取 $m=n^{\frac{2}{3}}$ 时，复杂度为 $O(n^{\frac{2}{3}})$。

### 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mx=5000001;
int t,n,fl[mx],p[mx],pn,ph[mx],mu[mx];
unordered_map<int,int>mu1,ph1;
void sf(){
	ph[1]=1,mu[1]=1;
	for(int i=2;i<mx;i++){
		if(!fl[i])p[++pn]=i,ph[i]=i-1,mu[i]=-1;
		for(int j=1;j<=pn&&i*p[j]<mx;j++){
			fl[i*p[j]]=1;
			if(i%p[j]==0){
				mu[i*p[j]]=0;
				ph[i*p[j]]=ph[i]*p[j];
				break;
			}
            mu[i*p[j]]=-mu[i];
			ph[i*p[j]]=ph[i]*(p[j]-1);
		}
	}
    for(int i=2;i<mx;i++)
		mu[i]+=mu[i-1],ph[i]+=ph[i-1];

}int sm(int x){
	if(x<=mx)return mu[x];
	if(mu1[x])return mu1[x];int an=1;
	for(int l=2,r;l<=x;l=r+1)
		r=x/(x/l),an-=(r-l+1)*sm(x/l);
	return mu1[x]=an;
}
int sp(int x){
	if(x<=mx)return ph[x];
	if(ph1[x])return ph1[x];
	int an=x*(x+1)/2;
	for(int l=2,r;l<=x;l=r+1)
		r=x/(x/l),an-=(r-l+1)*sp(x/l);
	return ph1[x]=an;
}
signed main(){
	ios::sync_with_stdio(0),cin>>t,sf();
	for(int i=1;i<=t;i++)
		cin>>n,cout<<sp(n)<<' '<<sm(n)<<'\n';
	return 0;
}
```
