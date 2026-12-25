[Link](https://www.luogu.com.cn/problem/P3588)

~~独立切了，说话！~~

线段树优化建图不错的练习题。

首先对于 $x>y$ 条件，我们可以转化为 $y$ 向 $x$ 连一条边，把问题拍到图上解决。

然后我们考虑拓扑排序，钦定入度为 $0$ 为最小值 $1$，然后在拓扑的过程中赋值就行。

然后现在是怎么优化这个连边。

首先，对于一个询问里面，$k$ 个数把 $[l,r]$ 划分成 $k+1$ 个区间，这些区间里面的数都小于这 $k$ 个数。

表示区间的话线段树显然可以胜任，这样我们就把这些区间也都能看成点。

所以我们就直接把这些区间拍到线段树上面去，转成线段树的区间向这 $k$ 个点去连边。

但问题是现在边数还是很多。

考虑建立中转点，这是一个很经典的情况。有 $x$ 个点要和 $y$ 个点两两连边，且限制条件相同。因为“限制条件相同”，所以我们建立中转点 $p$，让 $x$ 个点连到 $p$，$p$ 连到 $y$ 个点即可。

你注意到这样做以后，$x$ 所有点 到 $y$ 所有点都是连通的。且共性“小于”的性质也能满足。

然后线段树因为我们是区间连向点，为了传递信息，我们线段树上连边向上连即可。

注意拓扑排序的时候，中转点连出去的边，传递到所连向的点时，要加 $1$。（题目要求大于。）

所以这样做以后一共至多是 $k\log n+k$ 个点的有关连边，拓扑排序也是线性的。

所以时间复杂度为 $O(k \log n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N =4e6+10;
#define int long long
#define DEBUG cout<<"when can get npy"<<endl;
vector<int> g[N],G;
int n,lst,s,m,X[N],in[N],tot,id[N],Vus[N],Id[N],Re[N],a[N],Ans[N];
void Add(int u,int v){
	g[u].push_back(v),in[v]++;
}
void Tree_build(int s,int t,int p){
	tot++,id[p]=tot;
	if(s==t){
		if(a[s]!=0)	Vus[tot]=true;
		Id[s]=tot,Re[tot]=s;
		return ;
	}
	int mid=(s+t)>>1;
	Tree_build(s,mid,p<<1),Tree_build(mid+1,t,p<<1|1);
	Add(id[p<<1],id[p]),Add(id[p<<1|1],id[p]);
}
void Tree_Query(int l,int r,int s,int t,int p){
	if(l<=s&&t<=r){
		G.push_back(id[p]); return ;
	}
	int mid=(s+t)>>1;
	if(l<=mid)	Tree_Query(l,r,s,mid,p<<1);
	if(r>mid)	Tree_Query(l,r,mid+1,t,p<<1|1);
}
void Topo(){
	queue<int> q;
	int Dot=0;
	for(int i=1;i<=tot;i++){
		if(in[i]==0){
			Dot++,q.push(i);
			if(Vus[i]==false)	Ans[i]=1;
			else	Ans[i]=a[Re[i]];
		}
	}
	while(!q.empty()){
		int u=q.front(); q.pop();
		for(int i=0;i<g[u].size();i++){
			int v=g[u][i];
			if(Vus[v]==true){
				Ans[v]=a[Re[v]];
				if((u>lst&&Ans[v]<=Ans[u])||(u<=lst&&Ans[v]<Ans[u]))	cout<<"NIE"<<endl,exit(0);
			}
			else{	
				if(u>lst)	Ans[v]=max(Ans[v],Ans[u]+1);
				else	Ans[v]=max(Ans[v],Ans[u]);
			}
			in[v]--;
			if(in[v]==0)	Dot++,q.push(v);
		}
	}
	if(Dot!=tot)	cout<<"NIE"<<endl,exit(0);
	for(int i=1;i<=n;i++){
		if(Ans[Id[i]]>1000000000)	cout<<"NIE"<<endl,exit(0);
	}
	cout<<"TAK"<<endl;
	for(int i=1;i<=n;i++)	cout<<Ans[Id[i]]<<' ';
	cout<<endl;
}
signed main(){
	cin>>n>>s>>m;
	for(int i=1,p,d;i<=s;i++)	cin>>p>>d,a[p]=d;
	Tree_build(1,n,1),lst=tot;
	for(int i=1,l,r,k;i<=m;i++){
		cin>>l>>r>>k,G.clear();
		for(int j=1;j<=k;j++){
			cin>>X[j];
			if(X[j]-1-(X[j-1]+1)+1>=1&&j>1){
				int L=X[j-1]+1,R=X[j]-1;
				Tree_Query(L,R,1,n,1);
			}
		}
		if(X[1]>l)	Tree_Query(l,X[1]-1,1,n,1);
		if(X[k]<r)	Tree_Query(X[k]+1,r,1,n,1);	
		tot++;
//		cout<<"zhong"<<' '<<tot<<endl;
//		cout<<"Do:";
		for(int j=0;j<G.size();j++){
//			cout<<G[j]<<' ';
			Add(G[j],tot);
		}
//		cout<<endl;
//		cout<<"To:";
		for(int j=1;j<=k;j++){
//			cout<<Id[X[j]]<<' ';
			Add(tot,Id[X[j]]);
		}
//		cout<<endl;
	} 
	Topo();
	return 0;
}

```
