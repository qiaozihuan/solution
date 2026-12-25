最短路是简单的，考虑建模。

首先有个显然的连边方式：
1. 让空位 $(i,j)$ 向四周最近的冰块连边，边权为 $1$。
2. 让空位 $(i,j)$ 向四周相邻的空位连边，边权为 $2$（因为可以先滑到一块冰块上再滑回来，移动次数为 $2$）。

但这会产生两个问题：
1. 你滑回去再滑回来会多产生一个冰块，这个冰块是否会对答案产生影响（使答案更劣）。
2. 你滑回去再滑回来会多产生一个冰块，这个冰块的产生会导致更多可以滑的路径，同时也会阻碍一些滑的路径，这些是否需要考虑。

## 问题 1
我们假设一种不合法情况，即那个多产生的冰块是最优方案的必经之路。但由于我们的连边方式 $1$，所以滑过去后不回来才是最优的，不会进行连边 $2$，故不会对答案产生影响。
## 问题 2
阻挡的情况和问题 $1$ 是本质相同的。

那么多产生的滑冰路径肯定是从另一个点滑到这个冰块四周，但此时你完全可以不滑回去，而是滑到四周，这样的移动次数显然小于前者，故也不会对答案产生影响。

综上，我们的连边策略是正确的。
:::success[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
#define gcd(a,b) __gcd((a),(b))
using namespace std;
const int maxn=1e3+10;
int r,c;
char ch[maxn][maxn];
int r1,c1,r2,c2;
int get_id(int i,int j){
	return (i-1)*c+j;
}
struct node{
	int to,next,w;
}e[maxn*maxn*8];
int head[maxn*maxn],tot;
void add(int u,int v,int w){
	e[++tot].to=v;
	e[tot].w=w;
	e[tot].next=head[u];
	head[u]=tot;
}
struct qnode{
	int u,w;
	bool operator<(const qnode& other)const{
		return w>other.w;
	}
};
int dis[maxn*maxn];
bitset<maxn*maxn> vis;
int dij(int s,int t){
	memset(dis,0x3f,sizeof(dis));
	priority_queue<qnode> pq;
	dis[s]=0; pq.push({s,0});
	while(!pq.empty()){
		qnode qn=pq.top(); pq.pop();
		if(vis[qn.u]) continue;
		vis[qn.u]=1;
		for(int i=head[qn.u];i;i=e[i].next){
			int v=e[i].to;
			if(dis[v]>dis[qn.u]+e[i].w){
				dis[v]=dis[qn.u]+e[i].w;
				pq.push({v,dis[v]});
			}
		}
	}
	if(dis[t]!=0x3f3f3f3f3f3f3f3f) return dis[t];
	return -1;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>r>>c;
	for(int i=1;i<=r;i++){
		for(int j=1;j<=c;j++) cin>>ch[i][j];
	}
	cin>>r1>>c1>>r2>>c2;
	for(int i=1;i<=r;i++){
		int lst=2;
		for(int j=2;j<c;j++){
			if(ch[i][j]=='#'&&ch[i][j+1]!='#') lst=j+1;
			else{
				int u=get_id(i,j),v=get_id(i,lst);
				add(u,v,1);
				u=get_id(i,j),v=get_id(i,j+1);
				if(ch[i][j+1]!='#') add(u,v,2);
			}
		}
	}
	for(int i=1;i<=r;i++){
		int lst=c-1;
		for(int j=c-1;j>=2;j--){
			if(ch[i][j]=='#'&&ch[i][j-1]!='#') lst=j-1;
			else{
				int u=get_id(i,j),v=get_id(i,lst);
				add(u,v,1);
				u=get_id(i,j),v=get_id(i,j-1);
				if(ch[i][j-1]!='#') add(u,v,2);
			} 
		}
	}
	for(int j=1;j<=c;j++){
		int lst=2;
		for(int i=2;i<r;i++){
			if(ch[i][j]=='#'&&ch[i+1][j]!='#') lst=i+1;
			else{
				int u=get_id(i,j),v=get_id(lst,j);
				add(u,v,1);
				u=get_id(i,j),v=get_id(i+1,j);
				if(ch[i+1][j]!='#') add(u,v,2);
			}
		}
	}
	for(int j=1;j<=c;j++){
		int lst=r-1;
		for(int i=r-1;i>=2;i--){
			if(ch[i][j]=='#'&&ch[i-1][j]!='#') lst=i-1;
			else{
				int u=get_id(i,j),v=get_id(lst,j);
				add(u,v,1);
				u=get_id(i,j),v=get_id(i-1,j);
				if(ch[i-1][j]!='#') add(u,v,2);
			}
		}
	}
	cout<<dij(get_id(r1,c1),get_id(r2,c2));
 	return 0;
}
```
:::
