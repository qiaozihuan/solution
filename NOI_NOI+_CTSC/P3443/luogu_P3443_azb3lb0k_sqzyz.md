核心的部分在于强制走的子序列。

这一个限制相当于将某些边走的顺序钦定了，于是考虑用链表维护这些已经钦定的边集，将除了第一条边外的边标记，意味着这条边的前驱与后继都钦定了。

在传统的跑欧拉回路的 dfs 中，如果我们在一条已经钦定的路径中走，就顺着链表存的顺序走即可。

否则在没有被标记的边里任意走。

注意无解的情况包括：

1. 序列中有不存在的边。

2. 序列中一条边有多个后继。

3. 序列中有环。

4. 无法形成欧拉回路。



代码好看捏：

```
#include<bits/stdc++.h>
using namespace std;
const int N=5e4+100;
const int M=2e5+100;
int n,m,T;
map<int,int>id[N];
vector<int>e[N];
int nxt[M],to[M];
bool ban[M],vis[M];
int cur[N],d[N],stk[M],top=0;
void fucked(){
	cout<<"NIE\n";
	exit(0);
}
void dfs(int u,int ne){
	if(ne!=0){
		if(vis[ne])fucked();
		vis[ne]=1;
		dfs(to[ne],nxt[ne]);
	}
	else{
		for(int &i=cur[u];i<e[u].size();i++){
			int ed=e[u][i];
			if(ban[ed]||vis[ed])continue;
			vis[ed]=1;
			dfs(to[ed],nxt[ed]);
		}
	}
	stk[++top]=u;
} 
int main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		id[u][v]=i;
		e[u].push_back(i);
		to[i]=v;
		d[v]++;
		d[u]--; 
	}
	for(int i=1;i<=n;i++)if(d[i]!=0)fucked();
	cin>>T;
	while(T--){
		int k;
		cin>>k;
		int u,v;
		cin>>u>>v;
		int pre=id[u][v];
		if(pre==0)fucked();
		for(int i=3;i<=k;i++){
			u=v;
			cin>>v;
			int now=id[u][v];
			if(now==0)fucked();
			if(nxt[pre]!=0&&nxt[pre]!=now)fucked();
			nxt[pre]=now;
			ban[now]=1;
			pre=now;
		}
	}
	dfs(1,0);
	if(top!=m+1)fucked();
	cout<<"TAK\n";
	for(int i=top;i>=1;i--)cout<<stk[i]<<"\n";
	return 0;
}
```
