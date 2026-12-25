update on 11.1：修复一处公式错误。

DP of DP 哦哦哦。

首先最短路径策略肯定是每一次都尽可能往右边走。

以下记点 $i$ 到 $j$ 的最短路径长度为 $d_{i,j}$，不可达的情况记 $d_{i,j}=-1$。

然后考虑一个高复杂度的做法，比如 $O(n^2)$，考虑枚举左端点 $l$，尝试统计其到几个点有且仅有两条路径。

记 $f_i$ 为到 $i$ 的最短路径条数，容易得到转移：

$$
f_i=\sum_{x_j\in[x_i-d,x_i)\wedge d_{l,j}+1=d_{l,i}}f_j
$$

统计 $f_i=2$ 的个数容易做到 $O(n^3)$。

接着考虑降低复杂度，我们发现，大于 $3$ 的 DP 值实际上是无用的，可以合并为 $\ge 3$ 一个状态，这也意味着我们 DP 只需要维护出最后 $3$ 个满足 $f_x\neq 0$ 的转移点 $x$，但其实这个 DP 转移到不可达的点就没有意义了，也不用再往后跑，所以其实不用管 $f_x\neq 0$ 的条件。

考虑利用 $d_{l,j}+1=d_{l,i}$ 的特点，其把元素分为了很多层，我们只用维护每层坐标最大的三个点对应的 DP 值就可以完成转移（若不足三个点则不存在的点认为对应的其 $f$ 值为 $0$）。

记 $dp_{i,x,y,z}$ 表示以点 $i$ 结尾的层最后三个点按坐标从小到大的顺序对应的的 $f$ 值分别为 $x,y,z$，点 $i$ 后有多少个点 $j$ 满足 $f_j=2$.

我们预处理出 $nxt_i$ 代表满足 $x_j\le x_i+d$ 的最大的数，根据状态定义，容易算出下一层所有数的 $f$，于是转移是简单的。

由于先前的结论，我们可以知道有用的 $f$ 的值并不多，否则可以被压缩到更小的数对应的状态里，所以有 $x\in\{0,1\},y\in\{0,1,2\},z\in\{0,1,2,3\}$。

于是答案即为：

$$
ans=\sum_{i=1}^ndp_{i,0,0,1}
$$

直接记忆化搜索，由于总状态数为 $O(n)$，所以时空复杂度均为 $O(n)$。

以下是考场代码在赛后的复现：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int>
#define PLI pair<ll,int>
#define PIL pair<int,ll>
#define PLL pair<ll,ll>
#define fi first
#define se second
#define YES() cout<<"YES\n",0
#define NO() cout<<"NO\n",0
#define Yes() cout<<"Yes\n",0
#define No() cout<<"No\n",0
using ll=long long;
const int N=2e6+5;
ll c,T;
ll n,d,x[N],nxt[N],ans;
int dp[N][2][3][4];
int DP(int now,int x,int y,int z){
	if(now==n||z==0||z==3)	return 0;
	if(dp[now][x][y][z]!=-1)	return dp[now][x][y][z];
	int ret=0,vx=0,vy=0,vz=0;
	int nx=(x?nxt[now-2]:now),ny=(y?nxt[now-1]:now),nz=nxt[now];
	if(nz>now)	vz=min(3,z+y*(ny==nz)+x*(nx==nz));
	if(nz-1>now)	vy=min(2,z+y*(ny>=nz-1)+x*(nx>=nz-1));
	if(nz-2>now)	vx=min(1,z+y*(ny>=nz-2)+x*(nx>=nz-2));
	if(z==2)	ret+=nz-ny;
	else if(y==1)	ret+=ny-nx;
	return dp[now][x][y][z]=ret+DP(nz,vx,vy,vz);
}
void Main(){
	cin>>n>>d;ans=0;
	for(int i=1;i<=n;i++)	cin>>x[i];
	for(int i=1;i<=n;i++){
		for(int j=0;j<2;j++){
			for(int k=0;k<3;k++){
				for(int l=0;l<4;l++)	dp[i][j][k][l]=-1;
			}
		}
	}
	int r=n;
	for(int i=n;i>=1;i--){
		while(x[r]-x[i]>d)	r--;
		nxt[i]=r;
	}
	for(int i=1;i<=n;i++)	ans+=DP(i,0,0,1);
	cout<<ans<<"\n";
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin>>c>>T;
	while(T--)	Main();
}
```
