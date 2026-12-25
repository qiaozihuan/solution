2026.2.7 upd：之前代码放错了。

## 思路分析：
树形 DP，将从一个点走到 $1$ 等价为从 $1$ 开始向下遍历，每个点就只能从祖先转移。

$$dp_i=\min dp_j+(d_i-d_j)\times p_i+q_i$$

其中 $j$ 是 $i$ 的祖先，$d_i$ 表示 $1\to i$ 的距离，可以理解为深度。

钦定 $j<k$，如果从 $j$ 转移比从 $k$ 转移优：

$$dp_j+(d_i-d_j)\times p_i+q_i<dp_k+(d_i-d_k)\times p_i+q_i$$

$$dp_j-d_j\times p_i<dp_k-d_k\times p_i$$

$$\frac{dp_j-dp_k}{d_j-d_k}>p_i$$

（由于 $j<k$，$d_j<d_k$，此处变号。）

斜率优化维护下凸壳，题目保证 $p_i$ 单调性，直接单调队列找决策点，并不用二分。回溯一下，时间复杂度严格 $O(n)$，不理解为什么题解区之前没有严格线性做法。

## AC Code:
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+10;
int n,d[N],p[N],dp[N];
vector<int>g[N],_[N];
int q[N],_q[N],l=1,r;
long double K(int j,int k){
	return(dp[j]-dp[k])*1.0/(d[j]-d[k]);
}
void dfs(int u,int fa){
	d[u]+=d[fa];
	int _l=l,_r=r;
	while(l<r&&K(q[l],q[l+1])<=p[u])l++;
	dp[u]+=dp[q[l]]+(d[u]-d[q[l]])*p[u];
	while(l<r&&K(q[r-1],q[r])>=K(q[r],u))_[u].push_back(q[r--]);
	q[++r]=u;
	for(int v:g[u])dfs(v,u);
	l=_l,r=_r;
    for(int i=r,j=0;j<_[u].size();i--,j++)
        q[i]=_[u][j];
//如果被构造卡空间可以直接在回溯后释放空间，使空间复杂度也达到严格线性，这里没卡所以没释放。
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
    cin>>n;
    for(int i=2,fa;i<=n;i++)
		cin>>fa>>d[i]>>p[i]>>dp[i],
		g[fa].push_back(i);
	dfs(1,1);
	for(int i=2;i<=n;i++)
		cout<<dp[i]<<'\n';
	return 0;
}

```
完结撒花！！！
