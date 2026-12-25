## 题面解释：
有若干种合成方式，有次数限制，求出倒卖药水最多能赚多少钱，赚的钱不能再用来买。
## 思路分析：
各个维度都很小，考虑动态规划。（我们可以枚举很多QWQ！）

定义 $f_{i,j}$ 表示花了 $i$ 元用了 $j$ 次魔法可以回收多少钱。发现在转移时遇到困难，我们并不知道用 $j$ 次魔法获得 $i$ 药水的最小花费，所以我们设其为 $g_{i,j}$。

那么先维护 $g$，在转移时又遇到困难，对于每种原材料，魔法使用次数不同则消耗也不同。所以我们需要对于每个不同的魔法以及不同的总使用次数分别维护 $h_{i,j}$ 表示前 $i$ 种原材料用了 $j$ 次魔法的最小花费。

转移方程都是显然的，写不出来的其他题解写的很详细了。但是在循环顺序的确定方面我们需要遵循从大范围到小范围的原则，避免不必要的麻烦。比如在枚举魔法次数时，总次数优先于前缀次数优先于单个次数。
## AC Code:
背包 DP 好题，感觉不借鉴题解做出来的都是神人。不过思路理清楚代码并不难，注释详细，定义同上，应该能够理解。注意数组范围的对应，开错调很久才能发现。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=70,K=40,M=250,V=1010;
int n,m,v,k,a[N],b[N],c[M],t[M];
int g[N][K],h[N][K],f[V][K],ans;
vector<int>q[M];
signed main(){
  	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	memset(g,0x3f,sizeof(g));
	cin>>n>>m>>v>>k;
	//g[i][j]表示第i种药水使用j次魔法最小花费 
	for(int i=1;i<=n;i++)
		cin>>a[i]>>b[i],g[i][0]=a[i];//直接购买 
	for(int i=1;i<=m;i++){
		cin>>c[i]>>t[i];
		for(int j=1,x;j<=t[i];j++)
			cin>>x,q[i].push_back(x);
	}
	for(int i=1;i<=k;i++)//总共用了几次魔法 
		for(int j=1;j<=m;j++){//本次使用了哪个魔法 
			memset(h,0x3f,sizeof(h));
			//h[i][j]表示前i种原材料用了j次魔法最小花费 
			for(int r=0;r<i;r++)h[0][r]=0;
			for(int o=0;o<t[j];o++)//枚举原材料 
				for(int r=0;r<i;r++)//到当前原材料总共用了多少次魔法 
					for(int l=0;l<=r;l++)//当前原材料用了多少次魔法 
						h[o+1][r]=min(h[o+1][r],g[q[j][o]][l]+h[o][r-l]); 
		g[c[j]][i]=min(g[c[j]][i],h[t[j]][i-1]);
	}
	//f[i][j]表示花了i元用了j次魔法可以回收多少钱。
	for(int r=0;r<=k;r++)//一共用了多少次魔法 
		for(int l=0;l<=r;l++)//当前药水用了多少次魔法 
			for(int i=1;i<=n;i++)//枚举药水 
				for(int j=g[i][l];j<=v;j++)//花了多少钱 
					f[j][r]=max(f[j][r],f[j-g[i][l]][r-l]+b[i]),
					ans=max(ans,f[j][r]-j);
	cout<<ans;
	return 0;
}
```
