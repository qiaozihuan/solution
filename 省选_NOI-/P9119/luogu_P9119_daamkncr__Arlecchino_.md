## P9119 \[春季测试 2023] 圣诞树

赛时想图论去了呜呜呜。

### 题面：

给定一个[凸包](https://oi-wiki.org/geometry/convex-hull/)，求一条最小的链，从最高点出发并且经过所有点一次。

### 思路：

首先有一个结论：最优的链一定不存在交叉。

楼下有证明，而且很好证，此处略。

有了这个结论，就可以使用区间 DP 来计算。

为了方便理解，这里蒟蒻将节点的标号从最高点开始重排了一下，最高点同时排为 $0$ 和 $n$，每个点的原始编号用 $id[i]$ 进行储存。

我们钦定 $dp[i][j][k]$ 表示从 $i$ 到 $j$ 间的点都**没被处理**（不包含 $i$ 和 $j$）的最短长度，若最后停在 $i$ 则 $k = 0$，否则 $k = 1$。

所以答案就是所有 $dp[i][i + 1][0]$ 和 $dp[i][i+1][1]$ 中的最小值。

转移方程可以参考[关路灯](https://www.luogu.com.cn/problem/P1220)，挺好搞的。

最后，本题求解的是方案，所以需要记录上一步从哪一个状态转移而来。

到这里就做完了。

### 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define double long double
const double eps=0.000000001;
const double MX=1000000000000.0;
struct node{
	double x,y;
}a[2005];
double calc(node x,node y){
	double A=(x.x-y.x)*(x.x-y.x);
	double B=(x.y-y.y)*(x.y-y.y);
//	cout<<A<<' '<<B<<'\n';
	double tmp=sqrtl(A+B);
//	cout<<tmp<<'\n';
	return tmp;
}
int n,st,id[1005],pre[1005][1005][2];
double mxy,dp[1005][1005][2];
stack<int> ans;
//dp[i][j][k]表示i到j间没有处理,停在k(左0右1) 
signed main(){
//	freopen("tree6.in","r",stdin);
//	freopen("tree6.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	mxy=-MX;//这里有坑！ 
	for(int i=1;i<=n;i++){
		cin>>a[i].x>>a[i].y;
		if(a[i].y>mxy){
			mxy=a[i].y;
			st=i;
		}
	}
//	cout<<st<<'\n';
	id[0]=id[n]=st;
	for(int i=st+1;i<st+n;i++){
		if(i<=n)id[i-st]=i;
		else id[i-st]=i-n;
	}//重编号 
	for(int i=0;i<=n;i++){
		for(int j=0;j<=n;j++){
			dp[i][j][0]=dp[i][j][1]=MX;
		}
	}//一定不要乱用memset！ 
	dp[0][n][0]=dp[0][n][1]=0;
	for(int len=n;len>=2;len--){//最开始都没被处理，所以倒序 
		for(int i=0;i<=n-len+1;i++){
			int j=i+len-1;
//			cout<<i<<' '<<j<<':'; 
			if(i!=0){
				double A=dp[i-1][j][0];
				double B=dp[i-1][j][1];
				double L=calc(a[id[i]],a[id[i-1]]);
				double R=calc(a[id[i]],a[id[j]]);
				dp[i][j][0]=min(A+L,B+R);
				if(dp[i][j][0]==A+L)pre[i][j][0]=0;
				else pre[i][j][0]=1;
			}
			if(j!=n){
				double C=dp[i][j+1][0];
				double D=dp[i][j+1][1];
				double LL=calc(a[id[j]],a[id[i]]);
				double RR=calc(a[id[j]],a[id[j+1]]);
				dp[i][j][1]=min(C+LL,D+RR);
				if(dp[i][j][1]==C+LL)pre[i][j][1]=0;
				else pre[i][j][1]=1;
			}
//			cout<<dp[i][j][0]<<' '<<dp[i][j][1]<<'\n';
		}
	}
	int l=0,r=0,op=0;
	for(int i=0;i<n;i++){
		if(dp[i][i+1][0]<dp[l][r][op])l=i,r=i+1,op=0;
		if(dp[i][i+1][1]<dp[l][r][op])l=i,r=i+1,op=1;
	}//统计最小值 
//	cout<<l<<' '<<r<<' '<<op<<' '<<dp[l][r][op]<<'\n';
	while(true){
//		cout<<pre[l][r][op]<<'\n';
		if(op==0){
			ans.push(l);
			if(pre[l][r][op]==0)l=l-1;
			else l=l-1,op=1;
		}else{
			ans.push(r);
			if(pre[l][r][op]==0)r=r+1,op=0;
			else r=r+1;
		}
		if(l==0&&r==n)break;
	}//反推 
	cout<<id[0];
	while(!ans.empty()){
		cout<<' '<<id[ans.top()];
		ans.pop();
	}
	return 0;
}
```
