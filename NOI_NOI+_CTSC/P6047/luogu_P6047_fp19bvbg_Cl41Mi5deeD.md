[题目传送门](https://www.luogu.com.cn/problem/P6047)

这是一道斜优 dp，令 $dp[i]$ 表示切到第 $i$ 根弦时的最小代价。

给出的弦是没有什么顺序的，挖掘性质并做预处理。
- 所有的弦都要被切掉，不妨对弦按左端点排序。
- 如果在 $(l,r)$ 上的一次切割切断了弦 $(u_0,v_0)$，那么所有满足 $u_0<u<v<v_0$ 的弦 $(u,v)$ 都会被顺带切断。我们只需 dp 不会被顺带切断的弦。
- $a_i$ 可以作为所有 $a_j>a_i,j>i$ 的更优选择，同理，$b_i$ 可以作为所有 $b_j>b_i,j<i$ 的更优选择。

```cpp
bool cmp(node a,node b){
	if(a.u==b.u)return a.v<b.v;
	return a.u<b.u;
}
...
signed main(){
	scanf("%lld%lld",&n,&m);
	a[0]=b[n+1]=inf;
	for(int i=1;i<=n;i++)scanf("%lld",&a[i]);
	for(int i=1;i<=n;i++)scanf("%lld",&b[i]);
	for(int i=1;i<=n;i++)a[i]=min(a[i],a[i-1]);
	for(int i=n;i>=0;i--)b[i]=min(b[i],b[i+1]);//更新切割(u,v)时的最优代价a[u],b[v]
	for(int i=1;i<=m;i++)scanf("%lld%lld",&s[i].u,&s[i].v);
	sort(s+1,s+1+m,cmp);
	int tmp=0;
	for(int i=1;i<=m;i++){
		int loc=i+1;
		while(s[i].v>=s[loc].v)++loc;
		p[++tmp]=s[i];
		i=loc-1;
	}//排好序后左端点递增，右端点不递增的都算作被顺带切掉的弦。
	m=tmp;
```

令本次转移切割到第 $i$ 条弦，上次切割到第 $j$ 条弦，故本次切割 $j+1\sim i$ 的弦，写出转移方程：

$$
dp[i]=min_{j=0}^{i-1}(dp[j]+a[p[j+1].u-1]*b[p[i].v+1])
$$

考虑斜率优化。转化为 $Y=K*X+B$ 形式。

$$
dp[j]=-b[p[i].v+1]*a[p[j+1].u-1]+dp[i]
$$
$$
Y=dp[j]
$$
$$
K=b[p[i].v+1]
$$
$$
X=-a[p[j+1].u-1]
$$
$$
B=dp[i]
$$

直接套板子即可。

负号的安排是有讲究的。出于对 $a_i,b_i$ 的预处理，序列 $a$ 递减，序列 $b$ 递增，$X=-a[p[j+1].u-1]$ 可以同时让 $K,X$ 递增，无需二分，复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define MAXN 300005
using namespace std;
const int inf=1e18;
int n,m;
int a[MAXN],b[MAXN];
struct node{
	int u,v;
}s[MAXN],p[MAXN];
bool cmp(node a,node b){
	if(a.u==b.u)return a.v<b.v;
	return a.u<b.u;
}
int dp[MAXN];
int q[MAXN],h,t;
int Y(int x){
	return dp[x];
}
int X(int x){
	return -a[p[x+1].u-1];
}
int K(int x){
	return b[p[x].v+1];
}
double slope(int x_1,int x_2){
	return 1.0*(Y(x_1)-Y(x_2))/(X(x_1)-X(x_2));
}
signed main(){
	scanf("%lld%lld",&n,&m);
	a[0]=b[n+1]=inf;
	for(int i=1;i<=n;i++)scanf("%lld",&a[i]);
	for(int i=1;i<=n;i++)scanf("%lld",&b[i]);
	for(int i=1;i<=n;i++)a[i]=min(a[i],a[i-1]);
	for(int i=n;i>=0;i--)b[i]=min(b[i],b[i+1]);
	for(int i=1;i<=m;i++)scanf("%lld%lld",&s[i].u,&s[i].v);
	sort(s+1,s+1+m,cmp);
	int tmp=0;
	for(int i=1;i<=m;i++){
		int loc=i+1;
		while(s[i].v>=s[loc].v)++loc;
		p[++tmp]=s[i];
		i=loc-1;
	}
	m=tmp;
	for(int i=1;i<=m;i++){
		//dp[i]=min(dp[i],dp[j]+a[p[j+1].u-1]*b[p[i].v+1]);
		// Y   =    K            X          + B
		//dp[j]=b[p[i].v+1]*(-a[p[j+1].u-1])+dp[i]
		while(t>h&&K(i)>=slope(q[h+1],q[h]))++h;
		dp[i]=dp[q[h]]+a[p[q[h]+1].u-1]*b[p[i].v+1];
		while(t>h&&slope(i,q[t-1])<=slope(q[t],q[t-1]))--t;
		q[++t]=i;
	}
	printf("%lld",dp[m]);
	return 0;
}
```
