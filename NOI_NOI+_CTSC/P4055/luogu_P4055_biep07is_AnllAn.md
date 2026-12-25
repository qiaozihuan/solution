第一道二分图博弈论，纪念一下。
## 思路
一般在棋盘上的都可以尝试按照国际象棋棋盘那样进行黑白染色，[like](https://www.luogu.com.cn/problem/P3355)。对于这道题，你会发现我们每次都是从一个点走到另外一个相邻点，即从 A 色走到 B 色。

对于二分图博弈论，有一个很广为人知~~虽然我今天才知道~~的结论是：如果初始在**任意最大匹配必选点**，则先手必胜，否则后者必胜。原因是在该点一定能走到与其最大匹配的点，而从下一个点走无论如何都能走到另外满足这种情况的点。这题要求后手必胜，所以应该选择**不一定能有最大匹配的点**。

考虑如何通过 Dinic 完成。先随便跑个网络流，不难发现，如果跑完后存在点 $x$，在原图中超级源点连向 $x$ 有流量，或点 $x$ 连向超级汇点有流量，则说明点 $x$ 没有找到最大匹配。而存在最大匹配的一组 $x,y$（我们默认在原图中是 $x$ 指向 $y$），当且仅当它们的边在原图中没有流量。于是我们只需要找到不存在最大匹配的点，尝试深搜更新它可以跑到的点的匹配点即可。

## 代码
人困困的可能讲的也迷迷的。具体看代码吧。
```cpp
#include<queue>
#include<cstring>
#include<iostream>
#define int long long
using namespace std;
const int P=105,N=P*P,inf=1e11;
struct Edge{int l,w,nxt;}edges[N<<3];
int n,m,s,t,tt=1,head[N],mp[P][P],pp[P][P];
int cur[N],vu[N],st[N],pr[N];
int pos[4][2]={{1,0},{-1,0},{0,1},{0,-1}};
void add_edge(int f,int l,int w){
	edges[++tt]={l,w,head[f]};
	head[f]=tt;
}
void add(int x1,int y1,int x2,int y2){
	if(x2<1||x2>n||y2<1||y2>m||mp[x2][y2]) return;
	int f=(x1-1)*m+y1,l=(x2-1)*m+y2;
	add_edge(f,l,1);add_edge(l,f,0);
}
bool bfs(){
	memset(vu,0,sizeof(vu));
	queue<int> qo;
	qo.push(s);vu[s]=1;
	while(!qo.empty()){
		int x=qo.front();qo.pop();
		if(x==t) return 1;
		for(int i=head[x];i;i=edges[i].nxt){
			int l=edges[i].l,w=edges[i].w;
			if(!w||vu[l]) continue;
			vu[l]=vu[x]+1;qo.push(l);
		}
	}
	return 0;
}
int dfs(int las,int x,int mf,int an=0){
	if(x==t) return mf;
	for(int i=cur[x];i;i=edges[i].nxt){
		cur[x]=i;
		int l=edges[i].l,w=edges[i].w;
		if(vu[l]!=vu[x]+1||!w) continue;
		int f=min(mf,w);f=dfs(x,l,f);
		mf-=f,an+=f;
		edges[i].w-=f,edges[i^1].w+=f;
		if(!mf) break;
	}
	if(!an) vu[x]=0;
	return an;
}
int Dinic(int ans=0){
	while(bfs()){
		memcpy(cur,head,sizeof(head));
		ans+=dfs(0,s,inf);
	}
	return ans;
}
void dfs2(int x){
	if(st[x]) return;
	st[x]=1;
	for(int i=head[x];i;i=edges[i].nxt){
		int l=edges[i].l,w=edges[i].w;
		if(l==s||l==t) continue;
		dfs2(pr[l]);
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);  
	cin>>n>>m;char a;int tot=0;
	s=n*m+1,t=n*m+2;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>a;
			if(a=='#') mp[i][j]=1,tot++;
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=((i%2)^1)+1;j<=m;j+=2){
			if(mp[i][j]) continue;
			pp[i][j]=1;
			for(int k=0;k<4;k++)
				add(i,j,i+pos[k][0],j+pos[k][1]);
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(mp[i][j]) continue;
			if(!pp[i][j]){
				add_edge((i-1)*m+j,t,1);
				add_edge(t,(i-1)*m+j,0);
			}
			else{
				add_edge(s,(i-1)*m+j,1);
				add_edge((i-1)*m+j,s,0);
			}
		}
	}
	if(n*n-tot-2*Dinic()==0){cout<<"LOSE\n";exit(0);}
	cout<<"WIN\n";
	for(int i=head[s];i;i=edges[i].nxt){
		int x=edges[i].l;
		for(int j=head[x];j;j=edges[j].nxt){
			int l=edges[j].l;
			if(s==l||t==l||edges[j].w) continue;
			pr[x]=l;
		}
	}
	for(int i=head[t];i;i=edges[i].nxt){
		int x=edges[i].l;
		for(int j=head[x];j;j=edges[j].nxt){
			int l=edges[j].l;
			if(s==l||t==l||edges[j^1].w) continue;
			pr[x]=l;
		}
	}
	for(int i=head[s];i;i=edges[i].nxt){
		int l=edges[i].l,w=edges[i].w;
		if(w) dfs2(l);
	}
	for(int i=head[t];i;i=edges[i].nxt){
		int l=edges[i].l,w=edges[i].w;
		if(!w) dfs2(l);
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			int x=(i-1)*m+j;
			if(st[x]) cout<<i<<" "<<j<<endl;
		}
	}
	return 0; 
}
```
