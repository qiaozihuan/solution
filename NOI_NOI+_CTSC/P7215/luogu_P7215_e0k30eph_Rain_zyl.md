## 题目大意

在一颗树上，每个点有一个点权，你的任务是选出一个最小的非空集合 $S$，使得所有点权属于 $S$ 的点属于同一个连通块内。

## 题目分析

首先不难想出一个 $O(n^2)$ 的暴力。我们依次钦定每个点为根，并且该点的权值在集合内。然后开始模拟：将被选的点加入一个队列，并不断地判断：弹出队首，如果当前点的父亲没有被选，则加入该点点权，并将所有对应的点入队。直到队列为空。正确性显然，因为我们每次都选择了必须选择的点。

问题在于，我们没有考虑点与点之间的可利用关系。

考虑贪心。

按照暴力的方法，对于以 $x$ 为根时的答案，一定不劣于以其它点为根时选了 $x$ 的方案。否则，以 $x$ 为根时就肯定能找到这样的方案。

这样就可以转换为点分治的板子了。复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define pb push_back
#define ull unsigned ll
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57) s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(ll x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =2e5+5,M=1e6+5,inf=2147000000;
const double eps=1e-6;
const ll mod=1e9+7,llf=1e18;
const ui base=13331;
using namespace std;
int ans,n,k,h[N],to[N<<1],nxt[N<<1],cnt,c[N];
vector<int>p[N];
inline void add(int a,int b){
	to[++cnt]=b,nxt[cnt]=h[a],h[a]=cnt;
}
int siz[N],f[N],bel[N],fr[N];
bool vis[N];
inline void dfs(int x,int fa){
	siz[x]=1;
	e(x)if(y^fa&&!vis[y])dfs(y,x),siz[x]+=siz[y];
}
inline void Dfs(int x,int fa,int Siz,int &root){
	f[x]=0;
	e(x)if(y^fa&&!vis[y])f[x]=max(f[x],siz[y]),Dfs(y,x,Siz,root);
	f[x]=max(f[x],Siz-f[x]-1);
	if(f[x]<=f[root])root=x;
}
inline void dFs(int x,int fa,int root){
	fr[x]=fa,bel[x]=root;
	e(x)if(!vis[y]&&y^fa)dFs(y,x,root);
}
bool v[N];
int s[N],top,ct;
inline void sol(int root){
	while(top)v[s[top--]]=0;
	queue<int>q;
	ct=0;
	for(auto y:p[c[root]])if(bel[y]^root)return;
	else q.push(y),v[y]=1,s[++top]=y;
	int now=0;
	while(!q.empty()){
		int x=q.front();
		q.pop();
		if(x==root)continue;
		if(!v[fr[x]]){
			for(auto y:p[c[fr[x]]])if(bel[y]^root)return;
			else v[y]=1,s[++top]=y,q.push(y);
			now++;
		}
	}
	ans=min(ans,now);
	return;
		
}
inline void solve(int x){
	int root=0;f[0]=inf;
	dfs(x,0),Dfs(x,0,siz[x],root),dFs(root,0,root);
	sol(root);
	vis[root]=1;
	e(root)if(!vis[y])solve(y);
}
int main(){
	n=read(),k=read();
	for(int i=1,x,y;i^n;i++)x=read(),y=read(),add(x,y),add(y,x);
	rep(i,1,n)c[i]=read(),p[c[i]].pb(i);
	ans=k-1; 
	solve(1);
	cout <<ans;
	return 0;
}
```
