一个很经典的问题是一个子集连。见 P5933。

然后考虑期望的线性性，计算一个子集是极大连通块的概率。也就是子集内与子集外无边。这是容易计算的。

如果预处理出所有 $S,T$ 满足 $S\cap T=\emptyset$，$S,T$ 完全不连通的概率，复杂度是 $O(3^n)$ 的。本人这里写的是 $O(3^nn^2)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
double f[65536];
double g[20][20];
signed main(){
	int n; cin>>n;
	double ans=0;
	for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) cin>>g[i][j];
	for(int i=1;i<(1<<n);i++){
		int p=(i&(-i)),sta=i^p;
		f[i]=1;
		if(sta) for(int j=(sta-1)&sta;;j=(j-1)&sta){
			double mul=1;
			for(int k=1;k<=n;k++){
				if((i>>(k-1))&1){
					if(((j|p)>>(k-1))&1){
						for(int l=1;l<=n;l++){
							if((i>>(l-1))&1){
								if(!(((j|p)>>(l-1)&1))){
									mul*=(1-g[k][l]);
								}
							}
						}
					} 
				}
			}
			f[i]-=f[j|p]*mul;
			if(!j) break;
		}
		double mul=1;
		for(int k=1;k<=n;k++){
			if((i>>(k-1))&1){
				for(int l=1;l<=n;l++){
					if(!((i>>(l-1))&1)){
						mul*=(1-g[k][l]);
					}
				}
			}
		}
		ans+=f[i]*mul;
	}
	cout<<fixed<<setprecision(10)<<ans;
	return 0;
}

```
