## P3305 [SDOI2013] 费用流题解
思路倒是好想，但是对于我这种蒟蒻来说，还是有很多细节要注意的。
### 前置芝士
1. 网络流（Dinic）。
2. 实数二分。

~~所以“蓝 + 橙 = 紫”。~~

[二分](https://www.luogu.com.cn/problem/P2249)，[网络流](https://www.luogu.com.cn/problem/P3376)。
### 题意
给定一张网络。
1. 求出最大流（记为 $ans$）。
2. 在保证最大流的情况下，使得所有边实际流量中最大值最小。
### 思路
看到“最大值最小”或“最小值最大”这种就用二分。
这题要二分答案，确定二分上下界，将 $mid$ 作为传入参数，跑网络流的时候确保每条边的实际流量不超过 $mid$。这对于 Dinic 算法非常友好，dfs 的参数可以直接填。

一定要用实数二分，每次二分要把原图存下！！！

二分每次 check 的时候要把图上的所有容量大于 $mid$ 的边给设为 $mid$，因为不能超过 $mid$ 嘛。最后判断跑出的最大流与 $ans$ 相不相等，注意 double 有精度，所以要允许一定的误差。

### AC Code
```cpp
#include<bits/stdc++.h>
#define inf 1e9
#define pb push_back
using namespace std;
const int N=205;
double eps=1e-6;
int n,m;
double ans,p;
vector<int>level(N),ptr(N);
struct node{
	double v,r,w;//我忘开 double 卡了一下午 QwQ。
};
vector<vector<node> > adj(N);
void add(int u,int v,int w){
	adj[u].pb((node){v,(int)adj[v].size(),w});
	adj[v].pb((node){u,(int)adj[u].size()-1,0});
    return ;
}
bool bfs(int s,int t){
	queue<int>q;
	fill(level.begin(),level.end(),-1);
	level[s]=0;
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(node v:adj[u]){
			if(level[v.v]==-1 && v.w>0){
				level[v.v]=level[u]+1;
				if(v.v==t)return 1;
				q.push(v.v);
			}
		}
	}
	return 0;
}
double dfs(int u,int t,double flow){
	if(u==t)return flow;
	for(int &i=ptr[u];i<(int)adj[u].size();i++){
		node &v=adj[u][i];
		if(level[v.v]==level[u]+1 && v.w>0){
			double nflow=dfs(v.v,t,min(flow,v.w));
			if(nflow>0){
				v.w-=nflow;
				adj[v.v][v.r].w+=nflow;
				return nflow;
			}
		}
	}
	return 0;
}
bool ck(int s,int t,int n,double op){
	double maxflow=0;
    auto g=adj;//保存原图
    for(auto &u:adj){
        for(auto &v:u){
            v.w=min(op,v.w);//全部要在 mid 以下
        }
    }
	adj.resize(n);ptr.resize(n);level.resize(n);
	while(bfs(s,t)){
		fill(ptr.begin(),ptr.end(),0);
		while(double flow=dfs(s,t,op)){
			maxflow+=flow;
		}
	}
    adj=g;
	return abs(maxflow-ans)<eps;//允许一定误差
}
double din(int s,int t,int n){
	double maxflow=0;
    auto g=adj;
	adj.resize(n);ptr.resize(n);level.resize(n);
	while(bfs(s,t)){
		fill(ptr.begin(),ptr.end(),0);
		while(double flow=dfs(s,t,inf)){
			maxflow+=flow;
		}
	}
    adj=g;
	return maxflow;
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
	cin>>n>>m>>p;
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		add(u,v,w);
	}
    ans=din(1,n,n+1);
	cout<<ans<<"\n";
    double l=0,r=inf;
    while(l<=r-eps){//也是允许一定误差
    	double mid=(r+l)/2.0;
    	if(ck(1,n,n+1,mid))r=mid;
    	else l=mid;
	}
	printf("%.4f",p*l);
	return 0;
}
```
QwQ
