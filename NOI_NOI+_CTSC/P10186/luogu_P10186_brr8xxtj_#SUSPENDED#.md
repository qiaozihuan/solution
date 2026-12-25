# 前文

前置知识：欧拉函数，杜教筛，整除分块。

# 题解

## 题目转化成式子
	
这个题目很难让人想到怎么做，所以可以用样例分析一下式子。

$ n=5 $ 时，

![](https://cdn.luogu.com.cn/upload/image_hosting/ctve2i19.png)

因为图中黑线将坐标轴分为了对称的两部分，所以，令 $s(k)$ 为 $y=kx$ 的直线对答案的贡献。

$ans=2\times\sum_{i=1}^{i \le n}\sum_{j=i+1}^{j \le n}[\gcd(i,j)=1]s(\frac{i}{j})+ n^2$

首先看一条 $\frac {a}{b}$ 的直线对答案的贡献。

其实就是：

$ s(\frac {a} {b}) = \lfloor \frac{n}{b} \rfloor^2$

## 式子推导
所以 

$ans=2\times\sum_{i=1}^{i \le n}\sum_{j=i+1}^{j \le n}[\gcd(i,j)=1]\lfloor \frac{n}{j} \rfloor^2+ n^2$

改编枚举顺序，

$ans=2\times\sum_{j=2}^{j \le n}\lfloor \frac{n}{j} \rfloor^2\sum_{i=1}^{i\lt j}[\gcd(i,j)=1]+ n^2$

后面那坨就是 $\varphi$。

$ans=2\times\sum_{j=2}^{j \le n}\lfloor \frac{n}{j} \rfloor^2\varphi(j-1)+ n^2$

所以说用整除分块枚举 $j$ 再用杜教筛求 $\varphi$ 函数的前缀和就行了。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
long long prim[900001],cnt,mu[10000001],phi[10000001];
bool vis[10000001];
void get_phi(long long n) {
    phi[1]=1;
    for(int i=2;i<=n;i++) {
        if(!vis[i]) prim[++cnt]=i,phi[i]=i-1;
        for(int j=1;j<=cnt&&prim[j]*i<=n;j++) {
            if(i*prim[j]>n) break;
            vis[i*prim[j]]=1;
            if(i%prim[j]==0) { 
				phi[i*prim[j]]=phi[i]*prim[j]; 
				break;
			} else phi[i*prim[j]]=phi[i]*phi[prim[j]];
        }
    }
    for(int i=1;i<=10000000;i++)
    	phi[i]+=phi[i-1];
}//线性筛预处理欧拉函数 
map<int,long long>sp;
long long gse(long long n) {
	if(n<=10000000)
			return phi[n];
	if(sp[n])
		return sp[n];
	long long ans=(n+1)*n/2;
	long long l=2;
	while(l<=n) {
		long long r=n/(n/l);
		ans-=((r-l+1)*(gse(n/l)));
		l=r+1;
	}
	sp[n]=ans;
	return ans;
}//杜教筛 
int main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	get_phi(10000000);
	long long n;
	cin>>n;
	long long l=2,ans=0;
	while(l<=n) {
		long long r=n/(n/l);
		ans=ans+(gse(r)-gse(l-1))%1000000007*((n/l)%1000000007*(n/l)%1000000007)%1000000007;
		l=r+1;
	}//丑陋的整除分块 
	cout<<(2*ans%1000000007+n*n%1000000007)%1000000007;
} 
```

# 后记

作者这道题想了两个小时如何化简：

$ans=2\times\sum_{j=2}^{j \le n}\lfloor \frac{n}{j} \rfloor^2\sum_{i=1}^{i\lt j}[\gcd(i,j)=1]+ n^2$

最后才发现后一个是欧拉函数，所以信竟中还是要点到为止。
