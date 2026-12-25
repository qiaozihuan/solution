[广告](https://www.cnblogs.com/lewisak)

## 题目大意

给定一个矩阵 $A$，构造一个所有数值都在 $[L,R]$ 中的矩阵 $B$ 使 $A,B$ 矩阵元素差所构成的矩阵的：每一行的和的绝对值与每一列和的绝对值最小。

## 题解

最大值最小一眼二分答案，我们令最终的答案必须 $\le mid$。

注意到当 $A$ 矩阵某一行/列的和为 $sum$ 时，为了让两矩阵该行/列的和的差不超过 $mid$，$B$ 矩阵对应行/列的和的范围就被限制在了 $[sum-mid,sum+mid]$ 中，配合上单个元素的上下界限制，这启示我们使用上下界有源汇可行流判断。

考虑将源点与行/列连上下界为 $A$ 该行/列的和 $\pm mid$ 的边，行与列连上界 $R$，下界 $L$ 的边。

跑上下界有源汇可行流判断即可。

注意到我们的二分的 $mid$ 越大，我们的容量限制就越宽松，自然更容易跑出合法解，所以这是符合二分单调性的。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
namespace kong{bool st;}
namespace zhu{
int all,tot=1,head[100100],lead[100100],dep[100100],gap[100100],n,m,s,t,ys,yt,liu[100100],L,R,a[210][210],si[210],sj[210];
queue<int> q;
struct{
	int nxt,to,w;
}e[200200];
void add(int u,int v,int w){
	e[++tot]={head[u],v,w};
	head[u]=tot;
	e[++tot]={head[v],u,0};
	head[v]=tot;
	return;
}
void add(int u,int v,int l,int r){
	add(u,v,r-l);
	liu[u]-=l,liu[v]+=l;
}
void bfs(){
	while(!q.empty()) q.pop();
	for(int i=1;i<=tot;i++) lead[i]=head[i];
	q.push(t);
	dep[t]=1;
	gap[1]++;
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(int i=head[x];i;i=e[i].nxt){
			int v=e[i].to;
			if(!dep[v]){
				dep[v]=dep[x]+1;
				q.push(v);
				gap[dep[v]]++;
			}
		}
	}
}
int dfs(int x,int flow){
	if(x==t) return flow;
	int rest=flow;
	for(int i=lead[x];i&&rest;i=e[i].nxt){
		lead[x]=i;
		int v=e[i].to,w=e[i].w;
		if(dep[x]==dep[v]+1&&w>0){
			int t=dfs(v,min(rest,w));
			rest-=t;
			e[i].w-=t;
			e[i^1].w+=t;
		}
	}
	if(rest){
		gap[dep[x]]--;
		if(!gap[dep[x]]){
			dep[s]=t+1;
		}
		dep[x]++;
		gap[dep[x]]++;
	}
	return flow-rest;
}
int ISAP(){
	int ans=0;
	memset(dep,0,sizeof(dep));
	memset(gap,0,sizeof(gap));
	bfs();
	while(dep[s]<=t){
		for(int i=1;i<=t;i++){
			lead[i]=head[i];
		}
		ans+=dfs(s,1e18);
	}
	return ans;
}
bool check(int mid){
	memset(liu,0,sizeof liu);
	memset(head,0,sizeof head);
	all=0;tot=1;
	ys=n+m+1,yt=ys+1,s=yt+1,t=s+1;
	for(int i=1;i<=n;i++){
		add(ys,i,max(0ll,si[i]-mid),si[i]+mid);
	}
	for(int i=1;i<=m;i++){
		add(i+n,yt,max(sj[i]-mid,0ll),sj[i]+mid);
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			add(i,j+n,L,R);
		}
	}
	add(yt,ys,1e18);
	for(int i=1;i<=yt;i++){
		if(liu[i]>0){
			add(s,i,liu[i]);
			all+=liu[i];
		}
		else if(liu[i]<0){
			add(i,t,-liu[i]);
		}
	}
	if(ISAP()!=all){
		return 0;
	}
	return 1;
}
string main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>a[i][j];
			si[i]+=a[i][j];
			sj[j]+=a[i][j];
		}
	}
	cin>>L>>R;
	int l=0,r=100000000;
	while(l<r){
		int mid=(l+r)>>1;
		if(check(mid)){
			r=mid;
		}
		else{
			l=mid+1;
		}
	}
	cout<<r<<'\n';
	return "12321";
}
}
namespace kong{bool ed;double MB(){return (&st-&ed)/1048576.0;}}
signed main(){
	cerr<<zhu::main()<<' '<<kong::MB();
	return 0;
}
```
