配合 [P12447](https://www.luogu.com.cn/article/qaf1vqx5) 一起食用（相当于加强版）。

和刚才那题是几乎差不多的？

我们发现这个东西非常严格，必须是在 $2n\log n$ 以内才能过，所以我们考虑边分树。

首先先 stable_sort 按照以 1 为根的子树下的 dep 进行排序，发现度数已经 $\le 3$，不需要考虑虚点。在非自适应下的分治应当平均是 $\log n$ 的分治。

我们考虑对于每次 insert，不断地找到一个可以把已经插入了的树尽量均匀地分成两半的边，对边的左右两边进行考虑，把不对的另一边子树撤销即可。调用次数应该是严格小于 $2n\log n$ 的，精确计算是 $\le 18700$。
:::success[Code]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1010;
int ask(int a,int b,int c){
	cout<<"?"<<' '<<b<<' '<<c<<' '<<a<<endl;
	char op[5]; cin>>op;
	return op[0]=='A'?1:2;
}
int n,p[N];
vector<int>g[N];
int sz[N];
bool vis[N];
void add(int u,int v){
	g[u].push_back(v),g[v].push_back(u);
}
int dfs(int u,int fa,vector<int> &cur){
	cur.push_back(u);
	sz[u]=1;
	for(auto v:g[u]) if(v!=fa && !vis[v]){
		sz[u]+=dfs(v,u,cur);
	} 
	return sz[u];
}
void cancel(int u,int fa,int to){
	vis[u]=1;
	for(auto v:g[u]) if(v!=fa && v!=to && !vis[v]) cancel(v,u,to); 
}
void insert(int u,int id){
	for(int i=1;i<=n;i++) vis[i]=1;
	for(int i=1;i<id;i++) vis[p[i]]=0;
	while(1){
		for(int i=1;i<=n;i++) sz[i]=0;
		vector<int> vv;
		int st=-1;
		for(int i=1;i<id;i++) if(!vis[p[i]]){st=p[i]; break;}
		if(st==-1) break;
		int tot=dfs(st,0,vv);
		if(tot==1){add(st,u); break;}
		pair<int,int> ed={-1,-1};
		int mn=1e9;
		for(int u:vv){
			for(auto v:g[u])if(!vis[v] && sz[v]<sz[u]){
				int diff=max(sz[v],tot-sz[v]);
				if(diff<mn) mn=diff,ed={u,v};
			}
		}
		int res=ask(u,ed.first,ed.second);
		int to=(res==1)?ed.first:ed.second,fail=(res==1)?ed.second:ed.first;
		cancel(fail,0,to);
	}
}

int memo[N][N];
bool cmp(int a,int b){
	if(a==b) return 0;
	if(~memo[a][b]) return memo[a][b]==1;
	int res=ask(1,a,b);
	memo[a][b]=res;
	memo[b][a]=3-res;
	return res==1;
}
int main(){
	memset(memo,-1,sizeof memo); 
	scanf("%d",&n);
	for(int i=1;i<=n;i++) p[i]=i;
	stable_sort(p+2,p+1+n,cmp);
	for(int i=2;i<=n;i++) insert(p[i],i); 
	cout<<"!"<<endl;
	for(int u=1;u<=n;u++){
		for(auto v:g[u])if(u<v) printf("%d %d\n",u,v);
	}
	return 0;
}
```
:::
