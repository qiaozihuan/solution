前 $k$ 个字符相等的串可以放在一起，后 $k$ 个字符相等的串也可以放在一起。而每个串最终只能划分到一个集合中，我们容易想到用网络流来描述这些限制。

由于每个串要么划入前缀的集合中，要么划入后缀的集合中。如果将每一种前缀以及每一种后缀分别看作点，原串看作边，那么这是一个最小点覆盖问题。再观察，由于对前缀后缀进行了区分，即便是相同的前缀后缀，我们也给他看作不同的点，因而只有前缀连向后缀的边，从而这是一张二分图。

我们知道，二分图最小点覆盖数等于最大匹配数。

构造方案也是经典地，从左部的未匹配点出发，沿着未匹配边、匹配边交替的路径去 dfs 即可，并给 dfs 到的点打上标记。最终左部的未标记点和右部的标记点，构成了原图的一个最小点覆盖。最后看原串代表的边，两端哪个在点覆盖中，就将其划入哪边，都在点覆盖中就随便划入一边即可。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll mod=1e9+7,bas=13331;
const int N=1e6+5,inf=1e9;
char a[5001][551];
int cnt,n,k,L[N],R[N],ca,cb,st[N],nn;
map<ll,int> ida,idb;ll rev[N],ha[N],hb[N];
int S,T,head[N],num=1,now[N],h[N],vis[N];
struct node{
	int nxt,to,dis;
}e[N];
void add(int x,int y,int z){
	e[++num]=node{head[x],y,z};head[x]=num;
	e[++num]=node{head[y],x,0};head[y]=num;
}
bool bfs(){
	for(int i=1;i<=T;i++)h[i]=inf,now[i]=head[i];
	queue<int> q;q.push(S);h[S]=0;
	while(!q.empty()){
		int u=q.front();q.pop();
		for(int i=head[u];i;i=e[i].nxt){
			int v=e[i].to;
			if(h[v]!=inf||e[i].dis<=0)continue;
			h[v]=h[u]+1;q.push(v);
		}
	}return h[T]!=inf;
}
int dfs(int u,int flow){
	if(u==T)return flow;
	int k,sum=0;
	for(int i=now[u];i&&flow;i=e[i].nxt){
		int v=e[i].to;now[u]=i;
		if(e[i].dis<=0||h[v]!=h[u]+1)continue;
		int k=dfs(v,min(flow,e[i].dis));
		e[i].dis-=k;e[i^1].dis+=k;
		flow-=k;sum+=k;
	}return sum;
}
void dfs1(int u){
	vis[u]=1;
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(vis[v])continue;
		if(e[i].dis)dfs1(v);
	}
}
int main(){
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		scanf("%s",a[i]+1);int len=strlen(a[i]+1);
		for(int j=1;j<=k;j++)
		ha[i]=(ha[i]*bas+(int)a[i][j])%mod;
		for(int j=len;j>=len-k+1;j--)
		hb[i]=(hb[i]*bas+(int)a[i][j])%mod;
		if(ida.find(ha[i])==ida.end())ida[ha[i]]=++cnt,L[++ca]=cnt,rev[cnt]=ha[i];
		if(idb.find(hb[i])==idb.end())idb[hb[i]]=++cnt,R[++cb]=cnt,rev[cnt]=hb[i];
		add(ida[ha[i]],idb[hb[i]],1);
	}
	S=++cnt,T=++cnt;int ans=0;
	for(int i=1;i<=ca;i++)add(S,L[i],1);
	for(int i=1;i<=cb;i++)add(R[i],T,1);
	while(bfs())ans+=dfs(S,inf);
	cout<<ans<<endl;
	for(int i=head[S];i;i=e[i].nxt)
	if(e[i].dis!=0)st[++nn]=e[i].to;
	for(int i=1;i<=nn;i++)dfs1(st[i]);
	set<int> s;
	for(int i=1;i<=n;i++)s.insert(i);
	for(int i=1;i<=ca;i++){
		if(vis[L[i]])continue;
		vector<int> q;
		for(int x:s){
			if(rev[L[i]]==ha[x])
			q.push_back(x);
		}
		if(q.size()){
			cout<<q.size()<<" ";
			for(int x:q)cout<<x<<" ";cout<<endl;
			for(int x:q)s.erase(x);
		}
	}
	for(int i=1;i<=cb;i++){
		if(!vis[R[i]])continue;
		vector<int> q;
		for(int x:s){
			if(rev[R[i]]==hb[x])
			q.push_back(x);
		}
		if(q.size()){
			cout<<q.size()<<" ";
			for(int x:q)cout<<x<<" ";cout<<endl;
			for(int x:q)s.erase(x);
		}
	}
	return 0;
}
```
