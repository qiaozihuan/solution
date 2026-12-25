求极大多重背包的方案数。

首先都能放进去就一种方案，判掉；剩下的情况都没法把全部物品放进去。

如果一个方案是满足条件的，那么剩余体积最小的物品也放不进去。

那么可以考虑枚举还有剩余的体积最小的物品 $i$，体积小于 $d_i$ 的物品指定全选。

但指定不全选还是有点难度的，而且直接做复杂度会炸掉。

考虑把 $n$ 中物品按体积从小到大排序，然后从后往前指定不全选的那个物品 $i$，排在它前面的物品指定全选。

于是每次直接继承上一次做完的背包就可以了。

注意一下继承的时候这个物品可以全选。

多重背包的实现，插入体积为 $d$ 的物品的时候，$f_i$ 由 $f_{i-pd}$ 转移而来。可以按照体积模 $d$ 开桶来做，超出数量限制的直接从桶里面扣掉。

复杂度是 $O(nm)$ 的。


```cpp
#include<bits/stdc++.h>
#define int long long
#define MX 505
#define MW 100005
#define GP pair<int,int>
#define MP make_pair
#define CKE if(CHECK)
#define FRE if(FIL)
using namespace std;
const int mod=19260817;
const int CHECK=0,FIL=0;int read();
int mx,n,m,f[MW],g[MW],h[MX],o[MX],res;GP a[MX];
signed main(){
	//ios::sync_with_stdio(false);
	//cin.tie(0);cout.tie(0);
	FRE freopen(".in","r",stdin);
	FRE freopen(".out","w",stdout);
	n=read();m=read();
	for(int i=1;i<=n;i++){
		int k=read();int d=read();
		mx+=k*d;a[i]=MP(d,k);
	}sort(a+1,a+1+n);
	if(mx<=m){//全都能放
		printf("1\n");return 0;}
	f[0]=1;
	for(int i=1;i<=n;i++)
		h[i]=h[i-1]+a[i].first*a[i].second;
	for(int i=n;i>=1;i--){//指定第i个物品不全放
		int k=a[i].second,d=a[i].first;
		if(h[i-1]<=m){
			for(int j=0;j<d;j++) o[j]=0;
			for(int j=0;j<=m;j++){
				int jo=j%d; o[jo]=(o[jo]+f[j])%mod;
                //由于最多放k-1个 j-k*d放k个超了要扣掉
				if(j-(k)*d>=0) o[jo]=(o[jo]+mod-f[j-(k)*d])%mod;
				g[j]=o[jo];
			}
            //h[i-1]是前i-1种物品全放的体积 然后要保证这个物品放不进去
			for(int j=max(0ll,m-h[i-1]-d+1);j<=m-h[i-1];j++)
				res=(res+g[j])%mod;
		}
        //同上但是上限是k个
		for(int j=0;j<d;j++) o[j]=0;
		for(int j=0;j<=m;j++){
			int jo=j%d; o[jo]=(o[jo]+f[j])%mod;
			if(j-(k+1)*d>=0) o[jo]=(o[jo]+mod-g[j-(k+1)*d])%mod;
			g[j]=f[j];f[j]=o[jo];
		}
	}
	printf("%lld\n",res);
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```
