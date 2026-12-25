题目说不必保证是简单路径，这样就会出现反复横跳的情况，不好处理。

先不考虑这样的情况。只看连接 `(` 和 `)` 的边，这样的边一定构成一张二分图，此时如果 $x$ 是 `(`，$y$ 是 `)` 且 $x,y$ 在当前图上连通，那么肯定有解，路径一定形如 `()()()...`。

否则，必须要走连接两个 `(` 或两个 `)` 的边，这时又会出现奇偶性的问题，例如路径上只有两个连着的 `(`，就意味着一次来回走就会增加两个 `(`，而未配对的 `)` 数量如果是奇数，一样无解。这意味着一条路径上，我们除去所有 `()` 后，剩下的序列左右括号数量奇偶性一定要相同，且一定是以 `(` 打头，`)` 结尾，这时肯定有解，否则无解。

如何判断这个呢，首先，如果 $x,y$ 原图上就不连通，肯定无解。然后我们要对上面的二分图进行处理，处理出上面是否有点满足该点为 `(` 且连接了另一个 `(`，或该点为 `)` 且连接了另一个 `)`。这可以用来判断是否存在路径满足去掉 `()` 后以 `(` 打头，以 `)` 结尾。而奇偶性的问题，注意到最后路径长度一定是偶数，如果这个连通块中存在奇环，就一定存在这样的路径，否则这个连通块是一个二分图，需要 $x,y$ 在异侧才行。

可以使用并查集解决。

```cpp
#include<bits/stdc++.h>
#include <iostream>
#include <string.h>
#include <stdio.h>
#include <vector>
#include <map>
#include <queue>
#include <algorithm>
#include <math.h>
#include <cstdio>
#define int long long
using namespace std;
const int inf=1e18;
const int N=1e6+5;
struct edge{
	int to,nxt;
}e[N<<1];
int cnt,head[N];
int n,m,q,a[N],fa[N],fb[N],fl[N],fr[N],col[N],L[N],R[N];
bool flag[N],G;
string s; 
int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
int find(int x){
	return fa[x]==x?x:fa[x]=find(fa[x]);
}
int findb(int x){
	return fb[x]==x?x:fb[x]=findb(fb[x]);
}
void add(int u,int v){
	e[++cnt].to=v;
	e[cnt].nxt=head[u];
	head[u]=cnt;
}
void solve(int u,int v){
	add(u,v);fb[findb(u)]=findb(v);
	if(a[u]==1&&a[v]==-1)fa[find(u)]=find(v);
	if(a[u]==1&&a[v]==1)fl[u]=1;
	if(a[u]==-1&&a[v]==-1)fr[u]=1;
}
void dfs(int u,int c){
	if(col[u]&&col[u]!=c)G=1;
	if(col[u])return;
	col[u]=c;
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		dfs(v,c^3);
	}
}
signed main(){
	//freopen("std.in","r",stdin);
	//ios::sync_with_stdio(0);cin.tie(NULL);cout.tie(NULL);
	n=read();m=read();q=read();cin>>s;
	for(int i=1;i<=n;i++)fa[i]=i,fb[i]=i;
	for(int i=0;i<s.length();i++){
		if(s[i]=='(')a[i+1]=1;
		else a[i+1]=-1;
	}
	for(int i=1;i<=m;i++){
		int u,v;u=read();v=read();
		solve(u,v);
		solve(v,u);
	}
	for(int i=1;i<=n;i++)if(fb[i]==i)G=0,dfs(i,1),flag[i]=G;
	for(int i=1;i<=n;i++)L[find(i)]|=fl[i],R[find(i)]|=fr[i];
	while(q--){
		int x,y;x=read();y=read();
		//cout<<"?"<<x<<" "<<y<<" "<<findb(x)<<" "<<findb(y)<<endl; 
		if(a[x]==-1||a[y]==1||findb(x)!=findb(y))printf("%d",0);
		else if(find(x)==find(y))printf("%d",1);
		else if((flag[findb(x)]||col[x]!=col[y])&&L[find(x)]&&R[find(y)])printf("%d",1);
		else printf("%d",0);
	}
	return 0;
}
```
