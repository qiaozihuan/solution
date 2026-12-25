[题目传送门](https://www.luogu.com.cn/problem/P10186)。

不妨设这条直线和点阵的横坐标最小的交点为 $(a,b)$，显然 $\gcd(a,b)=1$，则该直线与点阵的交点数为 $\min(\lfloor\dfrac{n}{a}\rfloor,\lfloor\dfrac{n}{b}\rfloor)$。

那么，答案可以转化为 $\sum_{i=1}^n\sum_{j=1}^n\min(\lfloor\dfrac{n}{i}\rfloor,\lfloor\dfrac{n}{j}\rfloor)^2[\gcd(i,j)=1]$。

考虑分别计算 $\lfloor\dfrac{n}{i}\rfloor$ 和 $\lfloor\dfrac{n}{j}\rfloor$ 的贡献。

设 $f(n)=\sum_{i=1}^n\sum_{j=1}^{i}\lfloor\dfrac{n}{i}\rfloor^2[\gcd(i,j)=1]$，则答案为 $2f(n)-n^2$。

$$\begin{aligned} f(n)&=\sum_{i=1}^n\sum_{j=1}^{i}\lfloor\dfrac{n}{i}\rfloor^2[\gcd(i,j)=1]\\&=\sum_{i=1}^n\lfloor\dfrac{n}{i}\rfloor^2\varphi(i)\end{aligned}$$

使用整除分块和杜教筛维护即可，时间复杂度为 $O(n^\frac{2}{3})$。
```cpp
#include <bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define uint unsigned int
#define pii pair<int,int>
using namespace std;
inline int read(){
	int x=0;bool f=1;char c=getchar();
	while(c>'9'||c<'0'){if(c=='-')f=0;c=getchar();}
	while(c>='0'&&c<='9'){x=(x<<3)+(x<<1)+(c^48);c=getchar();}
	return f?x:-x;
}
const int mod=1e9+7;
int n,phi[1000005],cnt,prime[100005],ans;
bitset<1000005> vis;
unordered_map<int,int> mp;
int s(int x){
	if(x<=1000000) return phi[x];
	if(mp[x]) return mp[x];
	int res=(1ll*(x+1)*x>>1)%mod,l=2,r;
	while(l<=x)
		r=x/(x/l),res=(res-1ll*(r-l+1)*s(x/l)%mod+mod)%mod,l=r+1;
	return mp[x]=res;
}
int main(){
	n=read(),phi[1]=1;
	for(int i=2;i<=min(n,1000000);i++){
		if(!vis[i]) prime[++cnt]=i,phi[i]=i-1;
		for(int j=1;j<=cnt&&prime[j]<=min(n,1000000)/i;j++){
			vis[i*prime[j]]=1;
			if(i%prime[j]) phi[i*prime[j]]=phi[i]*phi[prime[j]];
			else{
				phi[i*prime[j]]=phi[i]*prime[j];
				break;
			}
		}
	}
	for(int i=2;i<=min(n,1000000);i++){
		phi[i]+=phi[i-1];
		if(phi[i]>=mod) phi[i]-=mod;
	}
	for(int l=1,r;l<=n;){
		r=n/(n/l),ans=(ans+1ll*(n/l)*(n/l)%mod*(s(r)-s(l-1)+mod)%mod)%mod;
		if(r==INT_MAX) break;
		l=r+1;
	}
	printf("%d\n",(ans*2%mod-1ll*n*n%mod+mod)%mod);
    return 0;
}
```
