若一个栈的栈底为 $x$，栈顶为 $y$，则称其为 $(x,y)$。

首先如果栈中的两个颜色相同，则不会管它们了，不可能会把其中一个挪到一个空栈。每操作一次也最多匹配一个颜色。

假如其中一个栈 $s$ 满了，设其为 $(x,y)$，则 $x$ 要动的前提是把 $y$ 挪走了，我们用一个有向图刻画，对于这种情况我们连边 $y\rightarrow x$，这样每个点的出度和入度之和每时每刻都 $\le 2$，这使得这张图的形式很单一，可以尝试对每种形态逐一攻破。

在分讨之前，我们要了解一个颜色 $x$ 和其它颜色 $y$ 有连边说明有一对 $x,y$ 在同一个栈中。如果 $x$ 的两个度数不全说明有 $x$ 独占一个栈，即 $(x,0)$。

- 孤立点（度数为 $0$）

设其为 $x$，则可以将 $(x,0),(x,0)$ 操作一次变为 $(0,0),(x,x)$。这样只用一步，不仅匹配了 $x$，还多了一个空栈，绝对是不亏的。

- 一条同向链（链上的点和链外的点没有连边）。

设其为 $a_1\rightarrow a_2\rightarrow \dots \rightarrow a_k$。

首先我们无法达到孤立点的效果：只用一步，匹配一种颜色的同时，多出一个空栈。

我们发现 $a_1$ 的分布是 $(a_1,0)$ 和 $(a_2,a_1)$，则我们可以变成 $(a_1,a_1)$ 和 $(a_2,0)$，在匹配 $a_1$ 的同时去掉了 $a_1\rightarrow a_2$ 这条边，我们可以一直这样做直到变成孤立点，这样在不借助其它栈的同时用 $k$ 步将栈删完，还多出一个空栈。

类似的，只要存在入度为 $0$，出度为 $1$ 的点，都可以通过这种方法一步一匹配。我们可以用类似拓扑排序的方法将他们消除。

剩下入度为 $0$ 的点出度均为 $2$，所以我们有以下情况：

- $k$ 个点 $k$ 条边的环（即连通块内出度和入度均为 $1$）。
- 一条非同向链，形如 $a_1\leftarrow \dots \leftarrow a_2 \rightarrow \dots \rightarrow a_3 \leftarrow\dots\leftarrow a_4\rightarrow\dots$，可以视为若干条有向链的链头和链尾合并得到，且两端点均为链尾。
- 非同向链的两端再合并。

此时任何一个点都无法只用一步匹配，且无法在内部调整。移动的限制也导致我们不能在两两弱连通块之间调整。所以我们需要对每个连通块消耗额外的步数和额外的空栈，操作的要求已经严格高于之前的操作。此时我们必须要有至少一个空栈，否则没有合法方案。

- $k$ 个点 $k$ 条边的环。

考虑 $a_2$ 的形态，其所在的两个栈为 $(a_2,a_1),(a_3,a_2)$，此时我们必须找到一个空栈 $(0,0)$，将 $(a_3,a_2),(0,0)$ 变为 $(a_3,0),(a_2,0)$，这样我们利用一个空栈，花一步断开了 $a_2\rightarrow a_3$ 这条边，使这个环变成了有向链，再按链的操作即可再花 $k$ 步匹配完所有的点，并重新生成一个空栈，整个过程只用了额外的一步，没有浪费空栈，已经是当前足够优秀的方案，所以可以直接优先消去，不会对其它的部分产生影响。

- 一条非同向链。

此时我们要考虑从出度为 $2$ 的点处断开，设其为 $x$，则形如 $y\leftarrow x\rightarrow z$，$y$ 和 $z$ 连出了两条链，此时 $x$ 所在栈为 $(y,x),(z,x)$，存在一个空栈 $(0,0)$。

此时，如果两端的链中有一条是有向链（这样的 $x$ 一定存在，就是最靠近链尾的两端的出度为 $2$ 的点），设其为 $y$ 所连的链，则可以用 $1$ 步将 $(y,x),(0,0)$ 变为 $(y,0),(x,0)$，消除 $x\rightarrow y$ 的边，剩下的按有向链解决又会返还一个空栈，并且非同向链长度减小，效果和环一样，甚至还在最后增加一个空栈，优先进行这样的操作肯定不劣。

- 非同向链的两端再合并。

此时我们不得不将一个出度为 $2$ 的点 $x$，其为 $(y,x),(z,x)$，通过 $(0,0)$ 变为 $(y,0),(z,0),(x,x)$，这里额外用了 $1$ 步，消去了一个空栈，将剩下的变为非同向链。这额外的 $1$ 步和一个空栈不得不使用，是最劣的情况，所以把它放到最后处理。

只要模拟这样的过程即可，复杂度 $O(n)$。

当然可以无脑用优先队列和各种 stl 库的东西辅助，复杂度带 $\log$ 无伤大雅，而且很无脑。

这种题的文字篇幅自然会很长，但思路过程中没有思维跳跃和复杂分析，是一道比较繁琐但难度不高的题。如果基本功扎实会很轻松。~~我的基本功很差所以被薄纱了~~

我的代码是一坨，你们肯定看不懂我的缺省源和代码习惯。


```cpp
#include<bits/stdc++.h>
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define Pi pair<int,int>
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
using namespace std;
const int N=2e5+5;
int n,m,sz[N],s[N][3],ma[N],b[N][3],deg[N],f[N],v[N],to[N];
vector<Pi>Ans;
void out(){
	cout <<(int)Ans.size()<<'\n';
	for(auto y:Ans)printf("%d %d\n",y.first,y.second);
}
map<int,int>G,Un;
struct node{
	int x,ty;
}a[N][3];
void refuse(int x,node w,node nx){
	if(a[x][1].x==w.x&&a[x][1].ty==w.ty)a[x][1]=nx;
	else a[x][2]=nx;
}
int getclass(node A,node B){
	int ty=A.ty,Ty=B.ty;
	if(ty>Ty)swap(ty,Ty);
	if(ty==3)return 4;
	if(ty==2)return 0;
	return Ty;
}
struct nod{
	int x,G;
	node A,B;
	bool friend operator<(nod a,nod b){
		int wa=getclass(a.A,a.B),wb=getclass(b.A,b.B);
		if(wa==wb&&wa==1)return a.G<b.G; 
		return wa<wb;
	}
};
int oth(int x,int y){
	if(b[x][1]==y)return b[x][2];
	return b[x][1];
}
int find(int x){
	if(a[x][1].ty!=1&&a[x][2].ty!=1)return to[x]=x;
	if(a[x][1].ty==1)return to[x]=find(s[a[x][1].x][1]);
	return to[x]=find(s[a[x][2].x][1]);
}
bool check(int x,int t){
	if(v[x]!=-1)return v[x];
	if(a[x][1].ty==1){
		if(s[a[x][1].x][1]==t)return v[x]=1;
		return v[x]=check(s[a[x][1].x][1],t);
	}
	if(a[x][2].ty==1){
		if(s[a[x][2].x][1]==t)return v[x]=1;
		return v[x]=check(s[a[x][2].x][1],t);
	}
	return v[x]=0;
}
void Main(){
	Ans.clear(),G.clear(),Un.clear();
	repm(i){
		sz[i]=2;
		rep(j,1,sz[i])s[i][j]=read();
		while(sz[i]&&!s[i][sz[i]])sz[i]--;
	}
	priority_queue<nod>q;
	repn(i)ma[i]=deg[i]=0,v[i]=-1;
	repm(i){
		if(!sz[i])G[i]=1;
		else if(sz[i]==1){
			int w=s[i][1];
			a[w][++ma[w]]={i,3};
		}else if(sz[i]==2){
			if(s[i][1]==s[i][2])continue;
			int x=s[i][1],y=s[i][2];
			a[x][++ma[x]]={i,2},a[y][++ma[y]]={i,1};
		}
	}
	repn(i)if(ma[i]){
		int w=getclass(a[i][1],a[i][2]);
		if(w==1){
			int A=find(s[a[i][1].x][1]),B=find(s[a[i][2].x][1]);
			b[A][++deg[A]]=i,b[B][++deg[B]]=i;
		}
	}
	repn(i)if(ma[i]){
		Un[i]=1;
		int G=0,w=getclass(a[i][1],a[i][2]);
		if(w==1){
			int A=to[s[a[i][1].x][1]],B=to[s[a[i][2].x][1]];
			if(deg[A]==1||deg[B]==1)G=1;
		}
		if(w==2){
			if(!check(i,i))continue;
		}
		q.push({i,G,a[i][1],a[i][2]});
	}
	while(!Un.empty()){
		int x=q.top().x;
		q.pop();
		if(Un.find(x)==Un.end())continue;
		if(a[x][1].ty>a[x][2].ty)swap(a[x][1].ty,a[x][2].ty),swap(a[x][1].x,a[x][2].x);
		int ty=a[x][1].ty,Ty=a[x][2].ty,i=a[x][1].x,j=a[x][2].x,k,y;
		if(ty==3){
			Un.erase(x),Ans.pb({i,j}),G[i]=1;
			continue;
		}
		if(ty==1&&Ty==3){
			Un.erase(x),Ans.pb({i,j}),refuse(s[i][1],{i,2},{i,3}),y=s[i][1],q.push({y,0,a[y][1],a[y][2]});
			continue;
		}
		if(G.empty())return puts("-1"),void();
		k=(*G.begin()).first;
		if(Ty==1){
			Ans.pb({i,k}),Ans.pb({j,k});
			int A=to[s[i][1]],B=to[s[j][1]];
			deg[A]--,deg[B]--;
			if(deg[A])A=oth(A,x),q.push({A,1,a[A][1],a[A][2]});
			if(deg[B])B=oth(B,x),q.push({B,1,a[B][1],a[B][2]});
			refuse(s[j][1],{j,2},{j,3}),refuse(s[i][1],{i,2},{i,3}),G.erase(k);
			Un.erase(x),y=s[i][1],q.push({y,0,a[y][1],a[y][2]}),y=s[j][1],q.push({y,0,a[y][1],a[y][2]});
			continue;
		}
		Ans.pb({j,k}),G.erase(k),s[k][1]=s[j][2],refuse(s[j][2],{j,1},{k,3}),a[x][2].ty=3,q.push({x,0,a[x][1],a[x][2]}),y=s[j][2],q.push({y,0,a[y][1],a[y][2]});
	}
	out();
}
int main(){
	while(scanf("%d %d",&n,&m)!=EOF)Main();
	return 0;
}

```
