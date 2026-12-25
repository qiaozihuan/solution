## solutin

看到对树上距离不超过 $d$ 的节点进行修改，很容易想到到点分树。\
因为点分树上 $x$ 与 $y$ 的最近公共祖先在原树上 $x$ 到 $y$ 的路径上\
在修改时，沿着节点 $x$ 在点分树上跳父亲结点，在每一个节点上开一个线段树在 $x$ 到其他子树的最远距离处加上 $w$。\
在查询时，沿着节点 $x$ 在点分树上跳父亲结点，线段树上查找当前子树内大于 $x$ 到当前节点的距离的权值和即可。\
为了防止祖父节点重复计算贡献，考虑对于每个节点再开一个线段树存储当前子树内的信息，查询时减去即可。

## code
时空复杂度都是 $O(n {\log_2}^2 n)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e5;
vector <int> rood[maxn+5];
int dept[maxn+5],pre[maxn+5][17];
int n,m,x,y;
struct sgmenttree{//动态开点线段树
	int tot;
	struct node{
		int ls,rs,sum;
	}tree[maxn*256];
	void pushup(int now){
		tree[now].sum=tree[tree[now].ls].sum+tree[tree[now].rs].sum;
	}
	void modify(int &now,int lef,int rig,int to,int add){
		if(!now)now=++tot;
		if(lef==rig){
			tree[now].sum+=add;
			return;
		}
		int mid=lef+rig>>1;
		if(to<=mid)modify(tree[now].ls,lef,mid,to,add);
		else modify(tree[now].rs,mid+1,rig,to,add);
		pushup(now);
	}
	int query(int now,int lef,int rig,int l,int r){
		if(!now)return 0;
		if(l<=lef&&rig<=r){
			return tree[now].sum;
		}
		int mid=lef+rig>>1;
		int res=0;
		if(l<=mid)res+=query(tree[now].ls,lef,mid,l,r);
		if(mid<rig)res+=query(tree[now].rs,mid+1,rig,l,r);
		return res;
	}
}tree1,tree2;
void dfs(int now,int fa){
	dept[now]=dept[fa]+1; 
	pre[now][0]=fa;
	for(int to:rood[now]){
		if(to==fa)continue;
		dfs(to,now);
	}
}
void prepare(){
	for(int k=1;k<=16;k++){
		for(int i=1;i<=n;i++){
			pre[i][k]=pre[pre[i][k-1]][k-1];
		}
	}
}
int LCA(int x,int y){
	if(x==y)return x;
	if(dept[x]<dept[y])swap(x,y);
	for(int k=16;k>=0;k--){
		if(dept[pre[x][k]]>=dept[y]){
			x=pre[x][k];
		}
	}
	if(x==y)return x;
	for(int k=16;k>=0;k--){
		if(pre[x][k]!=pre[y][k]){
			x=pre[x][k];
			y=pre[y][k];
		}
	}
	return pre[x][0];
}
int dis(int x,int y){
	return dept[x]+dept[y]-2*dept[LCA(x,y)];
}
vector <int> G[maxn+5];
int dp[maxn+5],size[maxn+5],sum,vis[maxn+5],root;
void work(int now,int fa){
	size[now]=1;dp[now]=0;
	for(int to:rood[now]){
		if(vis[to]||to==fa)continue;
		work(to,now);
		size[now]+=size[to];
		dp[now]=max(dp[now],size[to]);
	}
	dp[now]=max(dp[now],sum-size[now]);
	if(!root||dp[root]>dp[now]){
		root=now;
	}
}
int rt1[maxn+5],rt2[maxn+5],f[maxn+5];
void solve(int now){
	vis[now]=1;
	for(int to:rood[now]){
		if(vis[to])continue;
		root=0;
		sum=size[to];
		work(to,now);
		f[root]=now;
		solve(root);
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m;
	for(int i=1;i<n;i++){
		cin>>x>>y;
		rood[x].push_back(y);
		rood[y].push_back(x);
	}
	dfs(1,0);
	prepare();
	sum=n;root=0;
	work(1,0);
	solve(root);
	while(m--){
		char opt;
		cin>>opt;
		if(opt=='M'){
			int x,d,w;
			cin>>x>>d>>w;
			int son=0;
			for(int now=x;now;now=f[now]){
				int distance=dis(x,now);
				if(d-distance>=0){
					tree1.modify(rt1[now],0,n-1,d-distance,w);
					if(son){
						tree2.modify(rt2[son],0,n-1,d-distance,w);
					}
				}
				son=now;
			}
		}else{
			int x;
			cin>>x;
			int ans=0;
			for(int now=x;now;now=f[now]){
				int distance=dis(x,now);
				ans+=tree1.query(rt1[now],0,n-1,distance,n-1);
				int fa=f[now];
				if(fa){
					distance=dis(x,fa);
					ans-=tree2.query(rt2[now],0,n-1,distance,n-1);
				}
			}
			cout<<ans<<"\n";
		}
	}
	return 0;
}
```
~~**人傻常数大**~~
