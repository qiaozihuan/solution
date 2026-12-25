[点击此处食用更佳。](https://www.luogu.com.cn/article/z995qb53)

## 一些废话：

这道题在做的时候感觉很难啊。

## 思路：

我们将问题转化一下，函数 $f$ 可以看做一张每个点出度都为 $1$ 的有向图。每个点最终会进入一个环。

对于点 $x$，$f^k(x)=x$ 当且仅当 $x$ 位于一个长度 $L$ 整除 $k$ 的环上。因此，$k$ 阶迭代不动点就是所有位于长度整除 $k$ 的环上的点。我们称这些点为好点，其余的点为坏点。要求恰好有 $p$ 个好点。

将图分解为环和挂在环上的树。好点只能出现在好环上（长度整除 $k$），且好环上全是好点。坏点可以出现在坏环上（长度不整除 $k$）上，也可以出现在任何树上。

我们可以利用指数生成函数（EGF）：

- 设 $T(x)$ 为树的 EGF（树上的点都是坏点，根指向环），则结果为：$T(x)$ 满足 $T=xe^T$。
- 所有映射的 EGF 为 $\frac{1}{1-T(x)}$。
- 好环长度属于一个所有能将 $k$ 整除的长度 $d$ 的集合 $D$，每个好环的贡献 $d$ 个好点，用 $y$ 标记。
- 坏环的长度属于正整数除去 $D$。

于是整个映射的 EGF 为：
$$F(x,y)=\exp\left(\sum\limits_{d \in D} y^d \frac{T(x)^d}{d}+\sum\limits_{d \not\in D} \frac{T(x)^d}{d}\right)$$
化简得：
$$F(x,y)=(1-T)^{-1} \exp\left(\sum\limits_{d \in D}(y^d-1) \frac{T^d}{d}\right)$$
我们要求的是 $[x^ny^p]F \cdot n!$。

提取 $y^p$ 的系数：

令 $U=yT$，则：
$$\exp\left(\sum\limits_{d \in D} y^d \frac{T^d}{d}\right)=\exp\left(\sum\limits_{d \in D} \frac{U^d}{d}\right)=\sum\limits_{p \ge 0} b_pU^p$$
其中：
$$b_p=[x^p] \exp\left(\sum\limits_{d \in D} \frac{x^d}{d}\right)$$
于是：
$$[y^p]F=b_n \cdot T^p \cdot (1-T)^{-1} \exp\left(-\sum\limits_{d \in D} \frac{T^d}{d}\right)$$
记：
$$A(T)=\sum\limits_{d \in D} \frac{T^d}{d}$$
则：
$$[x^ny^p]F=b_p \cdot [x^n]T^p(1-T)^{-1}e^{-A(T)}$$
利用 $T-xe^T$，有：
$$T^p=x^pe^{pT}$$
所以：
$$[x^n]T^p(1-T)^{-1}e^{-A(T)}=[x^{n-p}]e^{pT}(1-T)^{-1}e^{-A(T)}$$
再令 $m=n-p$。通过拉格朗日反演可以证明：
$$[x^m]e^{pT}(1-T)^{-1}e^{-A(T)}=[t^m]e^{-A(t)}e^{nt}$$
在这里，$t$ 是形式变量：
$$e^{-A(t)}=\exp\left(-\sum\limits_{d|k} \frac{t^d}{d}\right)$$
因此最终答案为：
$$ans=n! \cdot b_p \cdot [t^{n-p}]\left(\exp\left(-\sum\limits_{d|k} \frac{t_d}{d}\right) \cdot e^{nt}\right) \bmod (10^9+7)$$
其中：
$$b_i=[t^p]\exp\left(\sum\limits_{d|k} \frac{t^d}{d}\right)$$

## 复杂度分析：

总时间复杂度：$O(\sum n \cdot \tau(k))$。

## Code:
```cpp
#include<bits/stdc++.h>
#define int long long
#define I_love_ch ios::sync_with_stdio(0)
#define China cin.tie(0)
#define France cout.tie(0)
#define ch_France return 0
using namespace std;
const int mod=1e9+7;
int a[1000010],inv[1000010],fact[1000010];
vector<int> prime;
void pre(){
	for(int i=2;i<1000005;i++){
		if(!a[i]){
			a[i]=i;
			prime.push_back(i);
		}
		for(auto p:prime){
			if(p>a[i]||i*p>=1000005) break;
			a[i*p]=p;
		}
	}
	a[1]=1;
	inv[1]=1;
	for(int i=2;i<1000005;i++){
		inv[i]=mod-(mod/i)*inv[mod%i]%mod;
	}
	fact[0]=1;
	for(int i=1;i<1000005;i++){
		fact[i]=fact[i-1]*i%mod;
	}
}
vector<int> get(int k){
	vector<pair<int,int> > f;
	int x=k;
	while(x>1){
		int p=a[x];
		int ans=0;
		while(x%p==0){
			x/=p;
			ans++;
		}
		f.push_back({p,ans});
	}
	vector<int> d{1};
	for(auto it:f){
		int p=it.first;
		int ans=it.second;
		int size=d.size();
		int cnt=1;
		for(int i=1;i<=ans;i++){
			cnt*=p;
			for(int j=0;j<size;j++){
				d.push_back(d[j]*cnt);
			}
		}
	}
	sort(d.begin(),d.end());
	return d;
}
signed main(){
	I_love_ch;
	China;
	France;
	pre();
	int t;
	cin>>t;
	while(t--){
		int n,k,p;
		cin>>n>>k>>p;
		if(p>n){
			cout<<"0\n";
			continue;
		}
		int m=n-p;
		vector<int> d=get(k);
		vector<int> c(m+1);
		c[0]=1;
		for(int i=1;i<=m;i++){
			int ans=0;
			for(auto v:d){
				if(v>i) break;
				ans+=c[i-v];
				ans%=mod;
			}
			c[i]=(mod-ans)*inv[i]%mod;
		}
		vector<int> b(p+1);
		b[0]=1;
		for(int i=1;i<=p;i++){
			int ans=0;
			for(auto v:d){
				if(v>i) break;
				ans+=b[i-v];
				ans%=mod;
			}
			b[i]=ans*inv[i]%mod;
		}
		vector<int> dd(m+1);
		dd[0]=1;
		for(int i=1;i<=m;i++){
			dd[i]=n*dd[i-1]%mod*inv[i]%mod;
		}
		int ans=0;
		for(int i=0;i<=m;i++){
			ans=(ans+c[i]*dd[m-i]%mod)%mod;
		}
		cout<<fact[n]*b[p]%mod*ans%mod<<"\n";
	}
	ch_France;
}
```
