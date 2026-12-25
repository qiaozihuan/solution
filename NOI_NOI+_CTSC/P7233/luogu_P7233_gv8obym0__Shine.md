## 题目详解

本题要我们求解最多收益，考虑用所有可能收益减去最小亏损，这就是经典的最小割问题。下面，我来说说怎么建图。

可以用超级源点 $S$ 连向所有正权节点，边权为该节点得分，若割掉这条边，则表示如果基站不升级到 3G 网络，就会损失可得收益。节点得分为负时，升级了就会亏钱，那么考虑把改点连向超级汇点 $T$，边权为得分绝对值，若割掉此边，就表示升级为 3G 网络时，会亏损其得分绝对值。

另外，本题中还有一特殊之处，即所有使用3G网络的基站，其通信范围内的基站，也都是使用 3G 网络的。不难发现这便是典型的依赖关系，考虑枚举所有基站，计算两两之间的距离是否在覆盖范围内，若在，则建无穷边，这样在最小割时，一般就不会选择断这条边。

## 代码示例

```cpp
#include<bits/stdc++.h> 
using namespace std;
#define int long long
const int N=5e6+5;
int n,m,head[N],cnt=1,s,t,dep[N],sum,cur[N],x[N],y[N],r[N],w[N];
struct Edge{
	int v,k,next;
}e[N]; 
void add(int u,int v,int w){
	e[++cnt]={v,w,head[u]};
	head[u]=cnt;
	e[++cnt]={u,0,head[v]};
	head[v]=cnt;
}
bool bfs(){
	memset(dep,-1,sizeof(dep));
	queue<int>q;
	dep[s]=0;
	q.push(s);
	cur[s]=head[s];
	while(q.size()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=e[i].next){
			int v=e[i].v;
			if(dep[v]==-1&&e[i].k>0){
				dep[v]=dep[u]+1;
				cur[v]=head[v];
				if(v==t) return 1;
				q.push(v);
			}
		}
	}
	return 0;
}
int dfs(int x,int r){
	if(x==t) return r;
	int ans=0;
	for(int i=cur[x];i&&r;i=e[i].next){
		int v=e[i].v;
		cur[x]=i;
		if(dep[v]==dep[x]+1&&e[i].k){
			int k=dfs(v,min(e[i].k,r));
			if(!k) dep[v]=-1;
			e[i].k-=k;
			e[i^1].k+=k;
			r-=k;
			ans+=k;
		}
	}
	return ans;
}
signed main(){
	int T,cn=0;
		memset(head,0,sizeof(head));
		memset(cur,0,sizeof(cur));
		cnt=1;
		sum=0;
		int n;
		cin>>n;
		s=1,t=n+2;
		for(int i=1;i<=n;i++){
			cin>>x[i]>>y[i]>>r[i]>>w[i];
			if(w[i]>=0){
				add(s,i+1,w[i]);
				sum+=w[i];
			}else{
				add(i+1,t,-w[i]);
			}
		}
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++){
				if(i!=j&&(x[i]-x[j])*(x[i]-x[j])+(y[i]-y[j])*(y[i]-y[j])<=r[i]*r[i]){
					add(i+1,j+1,1e18);
				}
			}
		}
		int ans=0;
		while(bfs()){
			ans+=dfs(s,1e18);
		}
		cout<<sum-ans;
    return 0;
}
```
