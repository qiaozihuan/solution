为什么我们被 @[Hope5365](luogu://user/1004336) 打败了，他把这题当橙来做，几分钟就打完了，但是我们半小时只看出了第一步。

我们确实发现这个式子就是一坨。我们发现减去下取整的本质是取模，式子第一步转化为 $\frac{a\bmod k^i}{k^i}>\frac{a}{k^n}$。然后我们有左右两边同乘 $k^i$，得出 $a\bmod k^i>\frac{a}{k^{n-i}}$。转为为 $k$ 进制，我们发现这个东西的本质是这个 $n$ 位 $k$ 进制数前 $i$ 位要小于后 $i$ 位。我们把这个条件扔到后缀数组上，就是 $rk_1=1$。

然后我们考虑后缀数组的性质，可以知道这个数是不存在完整周期的，如果有的话就会出现 $a\bmod k^i=\frac{a}{k^{n-i}}$，就直接错误。并且它还得有一个循环位移串满足有整周期，要不然就不是最大的。所以我们可以在这两个条件下数数，也就是全部的方案 $k^i$ 减去整周期 $\sum_{j|i,j\neq i}f_j$，转移就是 $f_i=k^i-\sum_{j|1,j\neq i}f_j$。由于循环位移串只能算一个，所以最后答案要除去 $n$。代码容易得出。

![](https://cdn.luogu.com.cn/upload/image_hosting/93jxiovi.png)

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=1e5+10,P=1e9+7;
int n,k;
vector<int>d;
map<int,ll>f;
ll qp(ll a,ll b){
	ll res=1;
	for(;b;b>>=1,a=(a*a)%P) 
		if(b&1) res=(res*a)%P;
	return res;
}
int main(){
	cin>>n>>k;
	for(int i=1;i*i<=n;i++)if(!(n%i)){
		d.push_back(i);
		if(i*i!=n) d.push_back(n/i);
	}
	sort(d.begin(),d.end());
	for(auto i:d){
		f[i]=qp(k,i);
		for(auto j:d)if(!(i%j)&&i!=j)
			f[i]=(f[i]-f[j]+P)%P;
	}
	cout<<qp(n,P-2)*f[n]%P;
	return 0;
}
```
