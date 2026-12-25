暴力：对于两两对应位置，在并查集中合并，答案为总集合数。

考虑优化。用倍增把一个区间拆分为不超过 $\log_2 n$ 个部分（基础 ST 表），那么我们将并查集定义为 $fa_{i,k}$。最基础的并查集定义为 $fa_{i}$，表示元素 $i$ 所属集合的根元素编号，这里我们只是将“元素 $i$”换成了“区间 $[i,i+2^{k}-1]$”。我们给 $fa_{i,k}$ 赋的初值为 $i$。

原先的一个一个合并变成了大段大段合并，但计算答案变复杂了：我们最终需要知道的是单个元素所属的集合，而不是大段大段的关系。怎么办？

当我们发现 $\{i,k\}$ 与 $fa_{i,k}$ 所属同一个集合，令 $p=fa_{i,k}$, 这个限制可以转化为：$i,k-1$ 与 $p,k-1$ 属于同一个集合，$i+2^{k-1}$ 与 $p+2^{k-1}$ 属于同一个集合。其实就是将一个区间长度为 $2^{k}$ 的区间拆分为了左右两个长度为 $2^{k-1}$ 的区间。

有一道同样思想的题目：P3295 \[SCOI2016] 萌萌哒。

第一次写题解，有问题敬请指出。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=5e5;
ll n,m;
ll fa[N+5][20];
ll find(ll x,ll k){
	return fa[x][k]==x?x:fa[x][k]=find(fa[x][k],k);
}
void merge(ll x,ll y,ll k){
	if(x+(1ll<<k)-1>n || y+(1ll<<k)-1>n) return;
	ll fx=find(x,k),fy=find(y,k);
	if(fx!=fy) fa[fx][k]=fy;
	return;
}
int main(){
	scanf("%lld%lld",&n,&m);
	for(ll i=1;i<=n;i++){
		for(ll j=0;j<=19;j++) fa[i][j]=i;
	}
	for(ll i=1;i<=m;i++){
		ll x,y,z;
		scanf("%lld%lld%lld",&x,&y,&z);
		ll l1,r1,l2,r2;
		l1=x,l2=y,r1=l1+z-1,r2=l2+z-1;
		for(ll j=19;j>=0;j--){
			if(l1+(1ll<<j)-1<=r1){
				merge(l1,l2,j);
				l1+=(1ll<<j),l2+=(1ll<<j);
			}
		}//对应文中“用倍增法拆分区间”部分
	}
	for(ll k=19;k>=1;k--){
		for(ll i=1;i<=n;i++){
            ll p=find(i,k);
            //越界情况在merge函数中进行判断
			merge(i,p,k-1),merge(i+(1ll<<(k-1)),p+(1ll<<(k-1)),k-1);
		}//对应文中限制转化部分
	}
	ll ans=0;
	for(ll i=1;i<=n;i++){
		if(fa[i][0]==i) ans++;
	}//统计集合个数
	printf("%lld",ans);
	return 0;
}
```
