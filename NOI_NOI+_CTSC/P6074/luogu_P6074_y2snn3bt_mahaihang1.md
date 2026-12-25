### 前情提要
没有学过长链剖分优化 dp 的可以先做 [Dominant Indices](https://www.luogu.com.cn/problem/CF1009F) 和 [[湖南集训] 更为厉害](https://www.luogu.com.cn/problem/P3899)。
## 思路
考虑分数规划，将点权 $val_i$ 变为 $a_i-mid \times b_i$，考虑如何求所有长为 $m$ 的简单路径上的点权之和最小值。

对于一条树上的路径，发现一定可以变成以一个点开头的至多两条链拼在一起，则通过这个点的所有链可以通过两个不相同的子节点开头的链与自己拼起来。

因此不如设 $dp_{i,j}$ 表示以 $i$ 开头的深度为 $j$ 的所有链的最小值，转移方程为 

$$dp_{i,j}= \begin{cases} val_i +  \displaystyle\min_{u \in \text{son}(i)} dp_{u,j-1} & j \ge 1 \\ val_i & j=0 \end{cases}$$

发现这个转移第二维与深度有关，考虑长链剖分优化 dp，发现对于从重子节点直接继承过来的链的节点都要加上 $val_i$，考虑对于每个节点 $i$ 打一个懒标记 $s_i$ 表示对于所有的 $dp_{i,j}$ 都加上 $s_i$。

- 对于 $u$ 为重子节点，$s_i$ 直接加上 $s_u$，因为 $dp_{i,0}=val_i$，要将 $dp_{i,0}$ 减去 $s_u$。
- 对于 $u$ 为轻子节点，暴力合并即可，有 $dp_{i,j}=\displaystyle\min(dp_{u,j-1}+s_u-s_i,dp_{i,j})$，这样才能保证 $dp_{i,j}+s_i$ 为真实值。

最后 $s_i$ 要加上 $val_i$。

我们完成了如何求出 $dp_{i,j}$，考虑如何求解。

- 对于所有在 $i$ 字树内且过 $i$ 的长为 $m$ 的链来说，对于每一次合并的轻子节点 $u$，因为之前的 $dp_{i,j}$ 已经处理好了，可以在合并过程中求解。
- 当以 $i$ 开头的最深的链的长度 $\ge m$ 时，还要考虑以 $i$ 开头的长为 $m$ 的链对答案的贡献。

自此，我们就能做到 $O(n\log n)$ 解决该问题。
## 代码


```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=500010,inf=0x3f3f3f3f3f3f3f3f;
const double eps=1e-4;
int n,m,idx,cnt,a[N],b[N],ver[2*N],nxt[2*N],hd[N],f[N],hs[N],d[N];
double val[N],dp[N],s[N],ans;
void add(int _u,int _v){
	ver[++idx]=_v;
	nxt[idx]=hd[_u];
	hd[_u]=idx;
}
void solve(int p,int fa){
	if(hs[p]){
		f[hs[p]]=f[p]+1;
		solve(hs[p],p);
	}
	s[p]=s[hs[p]];
	for(int i=hd[p];i;i=nxt[i]){
		if(ver[i]==fa||ver[i]==hs[p]) continue;
		f[ver[i]]=cnt,cnt+=d[ver[i]];
		solve(ver[i],p);
		for(int j=max(m-d[p],0ll);j<min(d[ver[i]],m);j++) ans=min(ans,dp[f[ver[i]]+j]+s[ver[i]]+s[p]+dp[f[p]+m-j-1]+val[p]);
		for(int j=0;j<d[ver[i]];j++) dp[f[p]+j+1]=min(dp[f[p]+j+1],dp[f[ver[i]]+j]+s[ver[i]]-s[p]);
	}
	s[p]+=val[p],dp[f[p]]=-s[hs[p]];
	if(d[p]>m) ans=min(ans,dp[f[p]+m]+s[p]);
}
bool check(double x){
	for(int i=1;i<=n;i++) val[i]=1.0*a[i]-b[i]*x,dp[i]=inf,s[i]=0;
	ans=inf,f[1]=1,cnt=d[1]+1;
	solve(1,0);
	return ans<=0;
} 
void dfs(int p,int fa){
	for(int i=hd[p];i;i=nxt[i]){
		if(ver[i]==fa) continue;
		dfs(ver[i],p);
		if(d[hs[p]]<d[ver[i]]) hs[p]=ver[i];
	}
	d[p]=d[hs[p]]+1;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) cin>>b[i];
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		add(u,v),add(v,u);
	} 
	dfs(1,0);
	double l=0,r=2000;
	while(l+eps<=r){
		double mid=(l+r)/2.0;
		if(check(mid)) r=mid;
		else l=mid;
	}
	if(check(r)) cout<<fixed<<setprecision(2)<<r;
	else cout<<"-1";
	return 0;
}
```
