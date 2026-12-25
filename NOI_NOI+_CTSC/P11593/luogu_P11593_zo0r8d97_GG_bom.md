## 本题思路：
这道题正着做肯定不好写，因为我们拿了一个地方的金币后首先这个地方不能被取了，其次是到这个点后值不需要加一和当前的承受极限作比较了，这一点的后效性就会非常大。

俗话说得好，正极必反，考虑反着做。我们假设这个人手上最终拿了 $k$ 枚金币，那么我们就相当于在一个空的冰面上放钱。我们如果知道终点在哪里的话其实就可以根据当前的点往四周扩散，选出 $k$ 个点，这用队列或其他算法都能很快求出。

问题就在于我们其实并不知道终点在哪里。考虑转化一张图出来，给相邻的点（上下和左右）连一条边，边权是两个节点的承受极限，表示如果我在当前这条边的某个端点，要到另一个端点手中最多可以拿多少个金币。显然，一个点如果要到另一个点，那么我们使两点之间的边权最小值最大肯定不劣。那么我们建一棵从大到小的 kruskal 重构树。

有一条性质，就是我们放金币的终点其实没有必要是矩阵的起点，因为如果我们手上一个金币都没有的话不管怎么样都不会有危险。然后我们又知道如果在重构树中的当前节点可以通过，那么其子树内的所有节点都可以到达（因为子树内的边权都比当前节点大）。考虑二分一个答案，然后设一个转移状态表示当前这个点时最少还剩多少金币没放。我们把重构树叶子结点中属于原图边缘且承受极限大于等于当前二分的答案的一部分权值赋为自身承受极限减一。然后非叶子结点就首先看左儿子的最少金币是否可以通过，可以就说明右子树的所有节点他都能到，当前点的状态值就对左子树的转态减去右子树的叶子结点数取最小值。右子树的状态上传同理。那么我们只用看根节点的状态是否小于等于零，是就可以即可。
## 本题代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int>s[1000005],id[1000005];
int dx[2]={1,0},dy[2]={0,1};
vector<pair<int,int> >dis[1000006];
bool pd[2000005];
int fa[2000005],sum[2000005],cnt,lk[2000005];
int ls[2000005],rs[2000005],dp[2000005],siz[2000005];
int st[2000005],topp;
void dfs(int pp,int top){
	for(int i=1;i<=topp;i++){
		int p=st[i];
		dp[p]=INT_MAX;
		if(pd[p]&&lk[p]>=top) dp[p]=top-1;
		if(ls[p]&&rs[p]){
			siz[p]=siz[ls[p]]+siz[rs[p]];
			if(dp[ls[p]]<=sum[p]) dp[p]=min(dp[p],dp[ls[p]]-siz[rs[p]]);
			if(dp[rs[p]]<=sum[p]) dp[p]=min(dp[p],dp[rs[p]]-siz[ls[p]]);
		}
		else siz[p]=1;
	}
}
int check(int p){
	dfs(cnt,p);
	if(dp[cnt]<=0) return 1;
	return 0;
}
int find(int x){
	if(fa[x]==x) return x;
	return fa[x]=find(fa[x]);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,m;cin>>n>>m;int V=0;
	for(int i=1;i<=n;i++){
		s[i].push_back(0);id[i].push_back(0);
		for(int j=1;j<=m;j++){
			int x;cin>>x;s[i].push_back(x);V=max(V,x);
			cnt++;lk[cnt]=x;id[i].push_back(cnt);
			if(i==n||i==1||j==1||j==m)pd[cnt]=1;
		}
	}
	int top=0;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			for(int k=0;k<=1;k++){
				int is=i+dx[k],js=j+dy[k];
				if(is<=n&&is>=1&&js<=m&&js>=1){
					dis[min(s[i][j],s[is][js])].push_back(make_pair(id[i][j],id[is][js]));
				}
			}
		}
	}
	for(int i=1;i<=cnt;i++){fa[i]=i;st[++topp]=i;}
	for(int i=V;i>=1;i--){
		for(int j=0;j<dis[i].size();j++){
			int u=find(dis[i][j].first),v=find(dis[i][j].second);
			if(u==v) continue;
			cnt++;fa[cnt]=cnt;fa[u]=fa[v]=cnt;
			st[++topp]=cnt;
			ls[cnt]=u,rs[cnt]=v;
			sum[cnt]=i;	
		}
	}
	int l=1,r=n*m,sum=1;
	while(l<=r){
		int mid=(l+r)/2;
		if(check(mid)) l=mid+1,sum=mid;
		else r=mid-1;
	}
	cout<<sum;
	return 0;
}
```
