
# 题解 

## 思路
将每个板块当作一个点，得到了联通图，把能量加起来。接着处理联通图，判断每个板块可以对这个联通图有最大的贡献 $sn$，然后用需要的总能量减掉当前贡献即可,即 $\max(c_u,c_v)$。

但是，直接选择联通块会导致有些能量不能适当的运用，那么应该做出调整。当不能做贡献时并且接受的能量还大于所需要的能量，应该加上多减去的能量 $a_i- d_i$。

## AC代码
```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,sn,u,v;
long long d[100010],c[100010],a[100010];
long long max(long long x ,long long y){
	if(x>y)return x;
	return y;
}
int main(){
	scanf("%lld",&n);
	for(long long i=1;i<=n;++i){
		scanf("%lld",&d[i]);
		sn+=d[i];//总能量
	}
	
	for(long long i=1;i<=n;++i)
		scanf("%lld",&c[i]);
	for(long long i=1;i<n;++i){
		scanf("%lld%lld",&u,&v);
		sn-=max(c[u],c[v]);//求出最大的贡献并减去
		if(c[u]>c[v]) ++a[v];
		if(c[u]<=c[v]&&c[v]) ++a[u];
	}
	for(int i=1;i<=n;++i)
		if(!c[i]&&a[i]>d[i]) sn+=a[i]-d[i];//应该加上多减去的能量
	printf("%lld",sn);
}
```
