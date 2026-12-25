之前学二分图最大匹配的时候做到了这道题，最近回顾的时候发现这道题还可以交题解，遂写之。

首先直接求答案不好求解，而且发现答案具有单调性，考虑二分答案。设当前二分到时间为 $mid$ 分钟。若第 $i$ 个防御塔发射第 $k$ 次能够击中第 $j$ 个入侵者，则必须有 $\dfrac{T_1}{60}+(k-1)\times(\dfrac{T_1}{60}+T_2)+\dfrac{dis(a_i,b_j)}{V}\leq mid$，其中 $\dfrac{T_1}{60}+(k-1)\times(\dfrac{T_1}{60}+T_2)$ 为等待发射时间，$\dfrac{dis(a_i,b_j)}{V}$ 为导弹飞行时间。考虑将一个炮台拆成多枚导弹先后发射，若一枚导弹可以集中某个入侵者，则将该入侵者与该导弹连边。这样形成了一个二分图，入侵者为左部点，导弹为右部点。如果所有入侵者都匹配到了导弹，即二分图最大匹配数为 $m$ 时，则当前二分的时间内可以消灭所有入侵者。

这个思路不难，但是代码小细节有点多，比如：

- $T_1$ 输入的时候是秒，需要统一成分，这个在上文有体现，即 $T_1$ 需要除以 $60$。
- 先输入 $m$ 个入侵者，在输入 $n$ 个炮台。
- 注意每次二分图最大匹配的时候要清空数组等。

code:

```cpp
#include<bits/stdc++.h>
#define int long long
#define eps 1e-6 
using namespace std;
const int N=55;
int n,m,match[N*N],vis[N*N];
double T1,T2,V;
struct node{double x,y;}a[N],b[N];
vector<int>v[N];
double Euc(node X,node Y){double res=sqrt((X.x-Y.x)*(X.x-Y.x)+(X.y-Y.y)*(X.y-Y.y));return res;}//欧几里得距离 
bool DFS(int x){//二分图最大匹配 
	for(int i=0;i<v[x].size();i++){
		int to=v[x][i];
		if(!vis[to]){
			vis[to]=1;
			if(!match[to]||DFS(match[to])){
				match[to]=x;
				return 1;
			}
		}
	}
	return 0;
}
bool check(double mid){
	int P=(mid-T1)/(T1+T2)+1;P=min(P,m);//每个炮台可以发射的导弹上线 
	for(int j=1;j<=m;j++){
		v[j].clear();//注意清空 
		for(int i=1;i<=n;i++){
			for(int k=1;k<=P;k++){
				double tim=T1+(k-1)*1.0*(T1+T2)+Euc(a[i],b[j])/V;//所需时间 
				if(tim>mid)continue;
				v[j].push_back((i-1)*P+k);//(i-1)*P+k即拆点操作 
			}
		}
	}
	memset(match,0,sizeof(match));
	for(int i=1;i<=m;i++){
		memset(vis,0,sizeof(vis));
		if(!DFS(i))return 0;//可以直接返回 
	}
	return 1;
}
signed main(){
	cin>>n>>m>>T1>>T2>>V;T1/=60.0;
	for(int i=1;i<=m;i++)cin>>b[i].x>>b[i].y;
	for(int i=1;i<=n;i++)cin>>a[i].x>>a[i].y;
	double lt=0,rt=1e8;
	while(lt+eps<rt){//二分答案 
		double mid=(lt+rt)/2.0;
		if(check(mid))rt=mid;
		else lt=mid;
	}
	printf("%.6lf",rt);
	return 0;
}
```
