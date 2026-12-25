介绍一个没那么精巧但（自认为）胜在好想的方法。
#### 部分分
  首先，对于静态的问题（即不带修改）我们可以使用 dp 解决。  
  显然，每个数对答案有三种可能：不贡献，作为区间最大值贡献正值，或作为区间最小值贡献负值。  
  我们定义一个贡献点是“已配对的”当且仅当存在一个与它贡献符号相反且中间不存在其他贡献点的未配对点。显然，对于一个全部已配对的贡献点集合，一定存在一个划分方式使得答案不劣于该集合的答案。    
  于是定义 $dp_{i,0/1/2}$ 表示前 $i$ 个数最后一个贡献点已配对或贡献正值或负值。有转移：
$$$
dp_{i,0}=\max(dp_{i-1,0},dp_{i-1,1}-a_i,dp_{i-1,2}+a_i)
$$$
$$$
				dp_{i,1}=\max(dp_{i-1,1},dp_{i-1,0}+a_i) 
$$$
$$$
				dp_{i,2}=\max(dp_{i-1,2},dp_{i-1,0}-a_i)
$$$
答案等于 $dp_{n,0}$。  
对于 $ 1 \le n,q \le 3000$ 的部分，暴力修改并每次重跑一遍 dp 即可。
#### 正解
线段树维护带信息的合并是常见套路，但为了合并信息，我们需要增设状态。定义 $t_{x,0/1/2,0/1/2}$ 表示对于 $x$ 所代表的区间最左边和最右边的贡献点已配对或贡献正或负值。定义 $ls(x)$ 为 x 的左子树（线段树上）,$rs(x)$ 为 x 右子树，有合并:
$$$
t_{x,0,0}=max({t_{ls(x),0,1}+t_{rs(x),2,0},t_{ls(x),0,2}+t_{rs(x),1,0},t_{ls(x),0,0}+t_{rs(x),0,0},t_{ls(x),0,0},t_{rs(x),0,0}})
$$$
$$$
t_{x,0,1}=\max({t_{ls(x),0,1}+t_{rs(x),2,1},t_{ls(x),0,2}+t_{rs(x),1,1},t_{ls(x),0,0}+t_{rs(x),0,1},t_{ls(x),0,1},t_{rs(x),0,1}})
$$$
$$$
t_{x,0,2}=\max({t_{ls(x),0,1}+t_{rs(x),2,2},t_{ls(x),0,2}+t_{rs(x),1,2},t_{ls(x),0,0}+t_{rs(x),0,2},t_{ls(x),0,2},t_{rs(x),0,2}})
$$$
$$$
t_{x,1,0}=\max({t_{ls(x),1,1}+t_{rs(x),2,0},t_{ls(x),1,2}+t_{rs(x),1,0},t_{ls(x),1,0}+t_{rs(x),0,0},t_{ls(x),1,0},t_{rs(x),1,0}})
$$$
$$$
t_{x,1,1}=\max({t_{ls(x),1,1}+t_{rs(x),2,1},t_{ls(x),1,2}+t_{rs(x),1,1},t_{ls(x),1,0}+t_{rs(x),0,1},t_{ls(x),1,1},t_{rs(x),1,1}})
$$$
$$$
t_{x,1,2}=\max({t_{ls(x),1,1}+t_{rs(x),2,2},t_{ls(x),1,2}+t_{rs(x),1,2},t_{ls(x),1,0}+t_{rs(x),0,2},t_{ls(x),1,2},t_{rs(x),1,2}})
$$$
$$$
t_{x,2,0}=\max({t_{ls(x),2,1}+t_{rs(x),2,0},t_{ls(x),2,2}+t_{rs(x),1,0},t_{ls(x),2,0}+t_{rs(x),0,0},t_{ls(x),2,0},t_{rs(x),2,0}})
$$$
$$$
t_{x,2,1}=\max({t_{ls(x),2,1}+t_{rs(x),2,1},t_{ls(x),2,2}+t_{rs(x),1,1},t_{ls(x),2,0}+t_{rs(x),0,1},t_{ls(x),2,1},t_{rs(x),2,1}})
$$$
$$$
t_{x,2,2}=\max({t_{ls(x),2,1}+t_{rs(x),2,2},t_{ls(x),2,2}+t_{rs(x),1,2},t_{ls(x),2,0}+t_{rs(x),0,2},t_{ls(x),2,2},t_{rs(x),2,2}})
$$$
考虑修改，对于整个区间的修改，已配对的贡献点不会有改变。只会使端点处贡献发生改变。
#### Code
```cpp
#include<bits/stdc++.h>
#define int long long
#define ls(x) ((x)<<1)
#define rs(x) ((x)<<1|1)
#define maxn 200005
using namespace std;
int n,q,a[maxn],dp[maxn][3];
struct xds{
	int lazy;
	int maxx[3][3];
	//0:已匹配 1:大 2:小 
}t[maxn*4];
void push_up(int x){
	t[x].maxx[0][0]=max({t[ls(x)].maxx[0][1]+t[rs(x)].maxx[2][0],t[ls(x)].maxx[0][2]+t[rs(x)].maxx[1][0],t[ls(x)].maxx[0][0]+t[rs(x)].maxx[0][0],t[ls(x)].maxx[0][0],t[rs(x)].maxx[0][0]});
	t[x].maxx[0][1]=max({t[ls(x)].maxx[0][1]+t[rs(x)].maxx[2][1],t[ls(x)].maxx[0][2]+t[rs(x)].maxx[1][1],t[ls(x)].maxx[0][0]+t[rs(x)].maxx[0][1],t[ls(x)].maxx[0][1],t[rs(x)].maxx[0][1]});
	t[x].maxx[0][2]=max({t[ls(x)].maxx[0][1]+t[rs(x)].maxx[2][2],t[ls(x)].maxx[0][2]+t[rs(x)].maxx[1][2],t[ls(x)].maxx[0][0]+t[rs(x)].maxx[0][2],t[ls(x)].maxx[0][2],t[rs(x)].maxx[0][2]});
	t[x].maxx[1][0]=max({t[ls(x)].maxx[1][1]+t[rs(x)].maxx[2][0],t[ls(x)].maxx[1][2]+t[rs(x)].maxx[1][0],t[ls(x)].maxx[1][0]+t[rs(x)].maxx[0][0],t[ls(x)].maxx[1][0],t[rs(x)].maxx[1][0]});
	t[x].maxx[1][1]=max({t[ls(x)].maxx[1][1]+t[rs(x)].maxx[2][1],t[ls(x)].maxx[1][2]+t[rs(x)].maxx[1][1],t[ls(x)].maxx[1][0]+t[rs(x)].maxx[0][1],t[ls(x)].maxx[1][1],t[rs(x)].maxx[1][1]});
	t[x].maxx[1][2]=max({t[ls(x)].maxx[1][1]+t[rs(x)].maxx[2][2],t[ls(x)].maxx[1][2]+t[rs(x)].maxx[1][2],t[ls(x)].maxx[1][0]+t[rs(x)].maxx[0][2],t[ls(x)].maxx[1][2],t[rs(x)].maxx[1][2]});
	t[x].maxx[2][0]=max({t[ls(x)].maxx[2][1]+t[rs(x)].maxx[2][0],t[ls(x)].maxx[2][2]+t[rs(x)].maxx[1][0],t[ls(x)].maxx[2][0]+t[rs(x)].maxx[0][0],t[ls(x)].maxx[2][0],t[rs(x)].maxx[2][0]});
	t[x].maxx[2][1]=max({t[ls(x)].maxx[2][1]+t[rs(x)].maxx[2][1],t[ls(x)].maxx[2][2]+t[rs(x)].maxx[1][1],t[ls(x)].maxx[2][0]+t[rs(x)].maxx[0][1],t[ls(x)].maxx[2][1],t[rs(x)].maxx[2][1]});
	t[x].maxx[2][2]=max({t[ls(x)].maxx[2][1]+t[rs(x)].maxx[2][2],t[ls(x)].maxx[2][2]+t[rs(x)].maxx[1][2],t[ls(x)].maxx[2][0]+t[rs(x)].maxx[0][2],t[ls(x)].maxx[2][2],t[rs(x)].maxx[2][2]});
}
void push_down(int x){
	if(t[x].lazy){
		for(int i=0;i<3;i++){
			t[ls(x)].maxx[1][i]+=t[x].lazy;t[rs(x)].maxx[1][i]+=t[x].lazy;
			t[ls(x)].maxx[i][1]+=t[x].lazy;t[rs(x)].maxx[i][1]+=t[x].lazy;
			t[ls(x)].maxx[2][i]-=t[x].lazy;t[rs(x)].maxx[2][i]-=t[x].lazy;
			t[ls(x)].maxx[i][2]-=t[x].lazy;t[rs(x)].maxx[i][2]-=t[x].lazy;
		}
		t[ls(x)].lazy+=t[x].lazy;
		t[rs(x)].lazy+=t[x].lazy; 
		t[x].lazy=0;
	}
	push_up(x);
}
void build(int l,int r,int x){
	if(l==r){
		for(int i=0;i<3;i++)
			for(int j=0;j<3;j++)
				t[x].maxx[i][j]=-100000000000000ll;
		t[x].maxx[0][1]=t[x].maxx[1][0]=a[l];
		t[x].maxx[2][0]=t[x].maxx[0][2]=-a[l];
		return;
	}
	int mid=l+r>>1ll;
	build(l,mid,ls(x));
	build(mid+1,r,rs(x));
	push_up(x);
}
void update(int l,int r,int ex,int s,int e,int x){
	if(l<=s&&e<=r){
		t[x].lazy+=ex;
		for(int i=0;i<3;i++){
			t[x].maxx[1][i]+=ex;
			t[x].maxx[i][1]+=ex;
			t[x].maxx[2][i]-=ex;
			t[x].maxx[i][2]-=ex;
		}
		return;
	}
	push_down(x);
	int mid=s+e>>1ll;
	if(l<=mid)update(l,r,ex,s,mid,ls(x));
	if(mid<r)update(l,r,ex,mid+1,e,rs(x));
	push_up(x);
}
void dfs(int l,int r,int x){
	if(l==r)return;
	push_down(x);
	int mid=l+r>>1ll;
	dfs(l,mid,ls(x));
	dfs(mid+1,r,rs(x));
	push_up(x);
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i];
	if(n<=3000&&q<=3000){
		while(q--){
			int l,r,x;
			cin>>l>>r>>x;
			for(int i=l;i<=r;i++)a[i]+=x;
			for(int i=0;i<=n;i++)
				dp[i][0]=dp[i][1]=dp[i][2]=0;
			dp[0][1]=dp[0][2]=-100000000000000ll;
			for(int i=1;i<=n;i++){
				dp[i][0]=max(dp[i-1][0],max(dp[i-1][1]-a[i],dp[i-1][2]+a[i]));
				dp[i][1]=max(dp[i-1][1],dp[i-1][0]+a[i]);
				dp[i][2]=max(dp[i-1][2],dp[i-1][0]-a[i]);
			}
			cout<<dp[n][0]<<'\n';
		}
	}else{
		build(1,n,1);
		while(q--){
			int l,r,x;
			cin>>l>>r>>x;
			update(l,r,x,1,n,1);
			cout<<t[1].maxx[0][0]<<'\n';
		}
	}
	return 0;
}
```
该做法无需观察性质，代价是比较难写。
