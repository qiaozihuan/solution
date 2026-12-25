# Catalan 数 & 题解 P5014 水の三角(修改版)

## 前置知识：Catalan 数：

### 引入

来看这张图：

![](https://cdn.luogu.com.cn/upload/image_hosting/a3bt2tk8.png)

问：只能走灰色方格的左和下的边线，也就是说不能越过对角线，的从左上到右下的路径条数是多少？

枚举可以发现，随着上图边长的增加，路径数量是：

```
H[0]=1
H[1]=1
H[2]=2
H[3]=5
H[4]=14
H[5]=42
H[6]=132
```

我们称它为卡特兰数（Catalan）。

卡特兰数通项公式：

$$H_i=C_{2n}^{n}-C_{2n}^{n-1}$$

原理嘛，详见 bilibili 董晓算法的视频。

## 本题思路

把本题的右下向边去掉后发现就是一个 Catalan 数的三角形格子，因为每走一条斜边，Catalan 数就少一层，于是只需要枚举走的斜边的数量，然后用卡特兰数算。

长方形卡特兰数可以看其他大佬的题解。

最后就是具体要知道当前点在哪一行那一列，这个可以用等差数列求和去二分一下，就知道在哪一行了。

### code
``` cpp
#include <iostream>
using namespace std;
typedef long long ll;
const ll mod=998244353;
const int N=2e6+7;
ll jc[N], inv[N];
ll C(ll x, ll y){
	if(y==0)
		return 1;
	else
		return (jc[x]*inv[y]%mod)*inv[x-y]%mod;
}
ll ksm(ll x, ll y){
	x%=mod;
	ll ans=1;
	while(y){
		if(y&1)
			ans=ans*x%mod;
		x=x*x%mod;
		y>>=1;
	}
	return ans;
}
ll H(ll x, ll y){
	return (C(x+y, x)-C(x+y, x+1)+mod)%mod;
}
ll BS(ll x){
	ll l=1, r=2000000, min1=r+1;
	while(l<=r){
		ll mid=(l+r)>>1;
		if((mid*(mid+1)>>1)>=x){
			min1=min(min1, mid);
			r=mid-1;
		}else{
			l=mid+1;
		}
	}
	return min1;
}
int main(){
	ios::sync_with_stdio(0);
	jc[0]=1;
	for(ll i=1;i<=2000000;i++)
		jc[i]=jc[i-1]*i%mod;
	for(ll i=0;i<=2000000;i++)
		inv[i]=ksm(jc[i], mod-2);
	int T;
	cin>>T;
	while(T--){
		ll u;
		cin>>u;
		ll n=BS(u), m=n-n*(n+1)/2+u;
		ll ans=0;
		for(ll i=0;i<m;i++){//n>=m 所以i<m
			ans+=C(n-i-1+m-i-1+i, i)*H(n-i-1, m-i-1)%mod;
			if(ans>=mod)
				ans-=mod;
		}
		cout<<ans<<endl;
	}
	return 0;
}
```
