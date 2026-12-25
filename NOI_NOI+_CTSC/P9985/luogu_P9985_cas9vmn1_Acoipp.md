## 分析

比较显然的一个状态设计就是在 $A$ 站和 $B$ 站的火车时间从近到远排序之后，$f_{i,j,t}$ 表示 $A$ 站走了 $i$ 辆，$B$ 站走了 $j$ 辆，最后一个是 $A$ 站的火车，到达 $B$ 站的时间是 $t$ 的最小花费，$g_{i,j,t}$ 同理。

答案就是 $\min_{k}\{f_{n,m,k},g_{n,m,k}\}$。

但是这样的话是一个测试点也通过不了的（理论上来说），考虑优化状态设计。

于是我们不记录时间这一个维度，改为：

- $f_{i,j}$ 表示 $A$ 站的火车走了前 $i$ 辆，$B$ 站的火车走了前 $j$ 辆，$A$ 站第 $i$ 辆火车最后一个离开，离开时间是 $a_i$，剩下的车的延误时间总和最少是多少。

- $g_{i,j}$ 表示 $A$ 站的火车走了前 $i$ 辆，$B$ 站的火车走了前 $j$ 辆，$B$ 站第 $j$ 辆火车最后一个离开，离开时间是 $b_j$，剩下的车的延误时间总和最少是多少。

首先有几个比较显然的转移：

> $f_{i,j} \gets f_{i+1,j}$  
> $f_{i,j} \gets g_{i,j+1} (b_{j+1} \ge a_i+T)$  
> $g_{i,j} \gets g_{i,j+1}$  
> $g_{i,j} \gets f_{i+1,j} (a_{i+1} \ge b_j+T)$

但是我们可以发现还有一种转移就是 $b_{j+1} < a_i+T$ 我们仍然想让 $b_{j+1}$ 移动，此时它开始移动的时间就是 $a_i+T$，但是这个时间并不满足上面的任何一种状态，怎么办呢？

我们可以考虑这种情况一定是 $B$ 站的走几个，$A$ 站的走几个，一共不会超过 $n$ 个，直接暴力枚举即可。（这里读者可以自行画图理解一下）

现在我们做到了 $O(n^3)$ 的复杂度了，但是实测能过 $n \le 2 \times 10^3$ 的测试点。

## 优化

注意到我们每次都是让 $b_{j+1} < a_i+T$ 的 $j$ 移动到最大的 $k$ 满足 $b_{k} < a_i+T$ 并且 $b_{k+1} \ge a_i+T$，对于相同的 $i$ 来说这个 $k$ 值是固定的，因此我们可以记录当 $j=k-1$ 的时候的值，$j$ 每减去 $1$ 都要加上我们的增量 $a_i+T-b_{j+1}$。

这样时间复杂度就做到了 $O(n^2)$。

## 代码

代码如下，写得比较丑。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 5005
using namespace std;
ll n,m,t,tim,i,j,a[N],b[N],x,f[N][N],g[N][N],ff[N],gg[N];
char opt;
inline ll solve(ll tp,ll x,ll y,ll limit){
	ll ans = 0x3f3f3f3f3f3f3f3f,sum = 0;
	if(x>n||y>m) return ans;
	while(1){
		if(x==n&&y==m){
			ans=min(ans,sum);
			break;
		}
		if(tp==0){
			while(x+1<=n&&a[x+1]<limit) sum+=limit-a[++x];
			if(x<n) ans=min(ans,sum+f[x+1][y]);
			limit+=tim;
			if(y==m){
				if(x==n) ans=min(ans,sum);
				break;
			}
			if(b[y+1]>=limit){
				ans=min(ans,sum+g[x][y+1]);
				break; 
			}
		}
		else{
			while(y+1<=m&&b[y+1]<limit) sum+=limit-b[++y];
			if(y<m) ans=min(ans,sum+g[x][y+1]);
			limit+=tim;
			if(x==n){
				if(y==m) ans=min(ans,sum);
				break;
			}
			if(a[x+1]>=limit){
				ans=min(ans,sum+f[x+1][y]);
				break;
			}
		}
		tp ^= 1;
	}
	return ans;
}
int main(){
	ios::sync_with_stdio(false);
	cin>>t>>tim;
	while(t--){
		cin>>opt>>x;
		if(opt=='A') a[++n]=x;
		else b[++m]=x;
	}
	a[++n]=0,b[++m]=0,sort(a+1,a+n+1),sort(b+1,b+m+1);
	memset(f,0x3f,sizeof(f)),memset(g,0x3f,sizeof(g));
	for(i=n;i>=1;i--){
		for(j=m;j>=1;j--){
			if(i==n&&j==m){f[i][j]=0,g[i][j]=0;continue;}
			if(i+1<=n) f[i][j]=min(f[i][j],f[i+1][j]);
			if(j+1<=m&&b[j+1]>=a[i]+tim) f[i][j]=min(f[i][j],g[i][j+1]);
			if(j+1<=m&&b[j+1]<a[i]+tim){
				if(j+2>m||b[j+2]>=a[i]+tim) ff[i]=solve(1,i,j,a[i]+tim);
				else ff[i]+=(a[i]+tim-b[j+1]);
				f[i][j]=min(f[i][j],ff[i]);
			} 
			//------------------------un-connect------------------------
			if(j+1<=m) g[i][j]=min(g[i][j],g[i][j+1]);
			if(i+1<=n&&a[i+1]>=b[j]+tim) g[i][j]=min(g[i][j],f[i+1][j]);
			if(i+1<=n&&a[i+1]<b[j]+tim){
				if(i+2>n||a[i+2]>=b[j]+tim) gg[j]=solve(0,i,j,b[j]+tim);
				else gg[j]+=(b[j]+tim-a[i+1]);
				g[i][j]=min(g[i][j],gg[j]);
			}
		}
	}
	cout<<min(f[1][1],g[1][1])<<endl;
	return 0;
}
```
