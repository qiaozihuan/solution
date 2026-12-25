# 做法：
这是一道网络最大流的题目。将一个点分成两个点，一个是不用药水的点，一个是用药水的点。这两类点都需要向他能杀死的怪物连边。但是怪物只能被打死一次，我们就有一个很经典的做法，将怪物拆成两个点，入点和出点，中间容量为 $1$，这样就处理好了每个怪只能打一次的限制。最后，我们需要建立两个源点，分别连向用药水的点和不用药水的点，再用一个真正的源点将它们连起来即可，汇点只有一个，所有怪的出点连向汇点即可。建完图之后，直接跑一个网络最大流板子就可以了。

# 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=2005,inf=1e9;
struct node{
	int x,c,id;
};
int S,T,cur[N],d[N];
vector<node>e[N];
void add(int x,int y,int z){
	e[x].push_back({y,z,e[y].size()});
	e[y].push_back({x,0,e[x].size()-1});
}
bool bfs(){
	memset(d,0,sizeof(d));
	queue<int>q;
	d[S]=1;
	q.push(S);
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(int i=0;i<e[x].size();i++){
			int y=e[x][i].x,c=e[x][i].c;
			if(c&&!d[y]){
				d[y]=d[x]+1;
				q.push(y);
				if(y==T)return 1;
			}
		}
	} 
	return 0;
}
int dfs(int x,int mf){
	if(x==T)return mf;
	int sum=0;
	for(int i=0;i<e[x].size();i++){
		cur[x]=i;
		int y=e[x][i].x,c=e[x][i].c;
		if(d[y]==d[x]+1&&c){
			int f=dfs(y,min(mf,c));
			mf-=f;
			sum+=f;
			e[x][i].c-=f;
			e[y][e[x][i].id].c+=f;
			if(mf==0)break;
		}
	}
	if(sum==0)d[x]=0;
	return sum;
}
int dinic(){
	int res=0;
	while(bfs()){
		memset(cur,0,sizeof(cur));
		res+=dfs(S,inf);
	}
	return res;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int n,m,k;
	cin>>n>>m>>k;
	int S1=2*n+2*m+2,S2=2*n+2*m+3;
	S=0;
	T=2*n+2*m+1;
	for(int i=1;i<=n;i++){
		int len;
		cin>>len;
		add(S1,i,1);
		add(S2,i+n,1);
		for(int j=1;j<=len;j++){
			int x;
			cin>>x;
			add(i,2*n+x,1);
			add(i+n,2*n+x,1);
		}
	}
	for(int i=1;i<=m;i++){
		add(2*n+i,2*n+m+i,1);
		add(2*n+m+i,T,inf);
	}
	add(S,S1,n);
	add(S,S2,k);
	cout<<dinic()<<"\n";
	return 0;
}
```
