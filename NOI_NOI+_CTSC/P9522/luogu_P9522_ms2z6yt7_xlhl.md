[原题链接](https://www.luogu.com.cn/problem/P9522)

首先观察限制，设 $S_{x...y}$ 表示 $S$ 的 $[x,y]$ 这一段字符依次拼起来形成的子串，限制可以分为 $2$ 种：

1. $a_j<b_j$，此时由于 $T_{a_j}$ 和 $T_{b_j}$ 的前 $a_j-1$ 位都相同，后 $n-b_j$ 位也相同，所以为满足限制，应有 $S_{a_j+1,b_j} \le S_{a_j,b_j-1}$。也就是说，$[a_j,b_j-1]$ 中第一个 $S_k \neq S_{k+1}$ 的位置 $k$ 需满足 $S_k > S_{k+1}$。
2. $a_j>b_j$，同理，为满足限制，应有 $S_{b_j,a_j-1} \le S_{b_j+1,a_j}$。也就是说，$[b_j,a_j-1]$ 中第一个满足 $S_k \neq S_{k+1}$ 的位置 $k$ 需满足 $S_k < S_{k+1}$。可对照下图。
![](https://cdn.luogu.com.cn/upload/image_hosting/q2q54x4l.png)

考虑 DP，设 $f_{i,j}$ 表示填了前 $i$ 个字符，$s_i$ 填了 $j$ 的方案数，分 $3$ 类转移。
- $S_i=S_{i+1}$，此时不会被限制，直接让 $f_{i,j}$ 转移到 $f_{i+1,j}$ 即可。
- $S_i<S_{i+1}$，此时可能被第一种限制约束。枚举一个位置 $k$，钦定 $S_k=S_{k+1}=...=S_{i}$，则不能存在一个第一种限制 $[l,r]$，使 $k<l$ 且 $i \le r$，否则 $i$ 作为第一个 $S_i \neq S_{i+1}$ 的位置，没有满足 $S_i>S_{i+1}$ 的条件，方案就不合法了。找到合法的 $k$ 时，让 $f_{k+1,j}-f_{k,j}$ 转移到 $f_{i+1,t}$，其中 $t>j$。  
  现在问题变成如何找到合法的位置 $k$。合法的 $k$ 一定是 $i-1$ 结尾的一段后缀，其能取到的最小值即为所有 $r_x>i$ 的限制 $[l_x,r_x]$ 中 $l_x$ 的最大值 $+1$，用优先队列维护。可以结合下图理解。
  ![](https://cdn.luogu.com.cn/upload/image_hosting/yfjup0oy.png)
- $S_i>S_{i+1}$，此时可能被第二种限制约束，处理方法和前一类类似。

最后答案即为 $\sum_{j=0}^{25}f_{n,j}$。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5+10,mod=1e9+7;
int id,T,n,m,aj,bj,ans;
int f[N][30],sum[30];
vector<int>v1[N],v2[N];
void add(int &x,int y){x=(x+y)%mod;}
priority_queue<pair<int,int> >q1,q2;
signed main(){
	cin>>n>>m,ans=0;
	for(int i=1;i<=m;i++){
		scanf("%lld%lld",&aj,&bj);
		if(aj<bj) v1[aj].push_back(bj-1);
		else if(aj>bj) v2[bj].push_back(aj-1);
	}
	for(int i=0;i<26;i++) f[1][i]=1;
	for(int x:v1[1]) q1.push({1,x});
	for(int x:v2[1]) q2.push({1,x});
	for(int i=2;i<=n;i++){
		for(int j=0;j<26;j++) add(f[i][j],f[i-1][j]);
		while(!q1.empty()&&q1.top().second<i-1) q1.pop();
		int k=(q1.empty()?0:q1.top().first);
		sum[0]=0;
		for(int j=0;j<26;j++){
			sum[j]=(f[i-1][j]-f[k][j]+mod)%mod;
			//原本其实是(f[i-1][j]-f[i-2][j])+(f[i-2][j]-f[i-3][j])+(f[i-3][j]-f[i-4][j])+...+(f[k+1][j]-f[k][j])
			if(j>0) add(sum[j],sum[j-1]);
		}
		for(int j=0;j<26;j++) add(f[i][j],sum[j-1]);
		while(!q2.empty()&&q2.top().second<i-1) q2.pop();
		k=(q2.empty()?0:q2.top().first);
		sum[26]=0;
		for(int j=25;j>=0;j--) sum[j]=(f[i-1][j]-f[k][j]+mod)%mod,add(sum[j],sum[j+1]); 
		for(int j=25;j>=0;j--) add(f[i][j],sum[j+1]);
		for(int x:v1[i]) q1.push({i,x});
		for(int x:v2[i]) q2.push({i,x});
	}
	for(int i=0;i<26;i++) add(ans,f[n][i]);
	cout<<ans;
	return 0;
}
```
