斜率优化 dp 好题。

首先观察题目，切割丝线最优化问题。

联系生活实际，发现两根交叉的线可以一次割掉，然后读题发现满足以下情况的线可以视为一根线，蓝色的为切割。

![丝之割1](https://cdn.luogu.com.cn/upload/image_hosting/kaa4ls96.png)

显然有黄色的线割掉时一定割掉边上交叉的线，如图。

![丝之割2](https://cdn.luogu.com.cn/upload/image_hosting/jem89chp.png)

那么我们把这些一定会被别的顺带割掉的线先去掉，具体实现将在后面介绍。

然后一定得到一个这样的互不相交的局面了，如图。

![丝之割3](https://cdn.luogu.com.cn/upload/image_hosting/ub3tt1r1.png)

不妨设 $dp_i$ 表示前 $i$ 个线被割掉的最小开销，有 $dp_i=min_{j=0}^{i-1}{(dp_j+res)}$。其中 $res$ 表示割掉 $j+1$ 到 $i$ 的最小开销。

如何求最小开销？

对于上面，求前缀最小值即可。

对于下面，求后缀最小值即可。

转移可以通过斜率优化实现线性复杂度。

最终问题：如可去掉交叉边？

把丝线按照以下规则排序：

优先按照上面的位置升序排，若上面位置相同，按照下面的降序排，然后从左到右扫一遍，更新最右边的下面的点，若一个点下面的坐标大于等于前者最大下面坐标，则它一定可以舍去，正确性显然。

最后就是实现了。代码如下。


```cpp
#include<bits/stdc++.h>
#define int long long 
#define maxn 300005
using namespace std;
const int inf=1e18;
int n,m,a[maxn],b[maxn],maxczr,top,ak[maxn],bk[maxn],dp[maxn];
struct line{int u,v;}l[maxn],stk[maxn];
int head,tail,q[maxn];
inline int Y(int i){return dp[i];}
inline int X(int i){return -ak[i+1];}
inline long double k(int i,int j){
	int up=Y(i)-Y(j);
	if(X(i)==X(j)){
		return inf;
	}
	return up*1.00/(X(i)-X(j));
}
bool cmp(line a,line b){
	if(a.u!=b.u)return a.u<b.u;
	return a.v>b.v;
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;++i)cin>>a[i];
	for(int i=1;i<=n;++i)cin>>b[i];
	for(int i=1;i<=m;++i)cin>>l[i].u>>l[i].v;
	sort(l+1,l+1+m,cmp);
	for(int i=1;i<=m;++i){
		if(maxczr>=l[i].v)continue;
		stk[++top]=l[i];
		maxczr=max(maxczr,l[i].v);
	}
	int minczr=inf,now=1;
	for(int i=1;i<=n&&now<=top;++i){
		if(i==stk[now].u){
			while(i==stk[now].u&&now<=top){
				ak[now]=minczr;
				now++;
			}
		}
		minczr=min(minczr,a[i]);
	}
	minczr=inf;now=top;
	for(int i=n;i>=1&&now>=1;--i){
		if(i==stk[now].v){
			while(i==stk[now].v&&now>0){
				bk[now]=minczr;
				now--;
			}
		}
		minczr=min(minczr,b[i]);
	}
	for(int i=1;i<=n;++i)dp[i]=inf;
	for(int i=1;i<=top;++i){
		while(head<tail&&k(q[head],q[head+1])<=1.00*bk[i])head++;
		int j=q[head];dp[i]=dp[j]+bk[i]*ak[j+1];
		while(head<tail&&k(q[tail],q[tail-1])>=k(i,q[tail]))tail--;
		q[++tail]=i;
	}
	cout<<dp[top];
	return 0;
}
```
