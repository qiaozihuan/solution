## 题目详解
由于本题要求解最大的总得分，所以要用所有可能收益减去最小可能亏损，即可得到答案，所以这就是最小割问题。接下来，我来说说怎么建图。

本题中的关键是信号塔升级成 $B$ 协议后，其覆盖范围内的所有信号塔也必须进行升级，这是典型的依赖关系，可以枚举所有塔，计算两塔的距离是否在覆盖半径内，然后建无穷边，这样在最小割时，一般不会选择断这条边。

超级源点 $S$ 连向所有正权节点，边权为该节点得分，若割掉这条边，即表示若不升级为 $B$ 协议，就会损失其可得收益。节点得分若为负，升级了就会亏钱，则考虑将该点连向超级汇点 $T$，边权为得分的绝对值，要是割掉这条边，就表示若升级为 $B$ 协议，就会亏损其得分绝对值。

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
	cin>>T;
	while(T--){
		cn++;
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
		cout<<"Case #"<<cn<<": "<<sum-ans<<endl;
	}
    return 0;
}
```
