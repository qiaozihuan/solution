### 思路：

正着做不好做，考虑让每个人与其不认识的人连边，那么就转化为一条边的两个端点不在一个集合中，是经典二分图问题。

因为整个图不一定联通，考虑对于每个联通块验证是否为二分图，可以用二分图染色法。

若有一个联通块不是二分图，则无解；否则求出该联通块两个集合的分别点的个数 $s_{i,1},s_{i,2}$。

因为要使得两组成员的人数之差（绝对值）尽可能小，考虑动态规划算法，令 $dp_{i,j}$ 表示考虑前 $i$ 个联通块，使得 $A$ 组刚好有 $j$ 个人是否可以分配到，初始 $dp_{0,0}=1$。

则状态转移方程为：

$$dp_{i,j} = dp_{i-1,j-s_{i,0}} ||  dp_{i-1,j-s_{i,1}}$$

设联通块个数为 $cnt$，最后因为我们要使得差尽可能小，那么要找到一个 $k$，满足 $dp_{i,k}=1$，使得 $k$ 尽量接近 $\frac{n}{2}$，枚举一下即可。

现在考虑求方案数，定义 $pre_{i,j}$ 表示 $dp_{i,j}$ 是由 $s_{i,1}$ 还是 $s_{i,2}$ 转移而来，那么可以进行回溯。

初始令 $x=k$，然后要将第 $cnt$ 联通块内是 $pre_{cnt,x}$ 集合的点加入 $A$ 组，然后令 $x \to x - s_{cnt,pre_{cnt,x}}$，回溯到上一层重复此操作。

时间复杂度为 $O(N^2)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef double db;
const ll N=105;
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
ll n,x,cnt,ans;
ll t[N][2];
bool s[N][N],dp[N][N],pre[N][N];
bool f[N],h[N];
bool F=1;
vector<ll> E[N];
vector<ll> G[N][2];
vector<ll> ans1,ans2;
void add(ll u,ll v){
	E[u].push_back(v);
	E[v].push_back(u);
}
void dfs(ll u,ll fa){
	G[cnt][h[u]].push_back(u);
	t[cnt][h[u]]++;
	f[u]=1;
	for(auto v:E[u]){
		if(v==fa)
		  continue;
		if(f[v]){
			if(h[v]^h[u]!=1){
				puts("No solution");
				exit(0);
			}
			continue;
		}
		h[v]=h[u]^1ll;
		dfs(v,u);
	}
}
void init(){
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			if(s[i][j]&&s[j][i])
			  continue;
			add(i,j);
		}
	}
}
void solve(){
	for(int i=1;i<=n;i++){
		if(!f[i]){
			++cnt;
			dfs(i,0);
		}
	}
	for(int i=1;i<=cnt;i++){
		for(int j=0;j<=n/2;j++){
			for(int k=0;k<2;k++){
				if(j>=t[i][k]){
					dp[i][j]|=dp[i-1][j-t[i][k]];
					if(dp[i-1][j-t[i][k]])
					  pre[i][j]=k;
				}
			}
		}
	}
	for(int i=n/2;i>=0;i--){
		if(dp[cnt][i]){
			ans=i;
			break;
		}
	}
}
void print(ll x){
	for(int i=cnt;i>=1;i--){
		for(auto v:G[i][pre[i][x]])
		  ans1.push_back(v);
		for(auto v:G[i][pre[i][x]^1ll])
		  ans2.push_back(v);
		x-=t[i][pre[i][x]];
	}
	sort(ans1.begin(),ans1.end());
	sort(ans2.begin(),ans2.end());
	write(ans1.size());
	putchar(' ');
	for(auto v:ans1){
		write(v);
		putchar(' ');
	}
	putchar('\n');
	write(ans2.size());
	putchar(' ');
	for(auto v:ans2){
		write(v);
		putchar(' ');
	}
	putchar('\n');
}
int main(){	
	dp[0][0]=1;
	n=read();
	for(int i=1;i<=n;i++){
		while(1){
			x=read();
			if(!x)
			  break;
			s[i][x]=1;
		}
	}
	init();
	solve();
	print(ans);
	return 0;
}
```
