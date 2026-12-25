[题目传送门](https://www.luogu.com.cn/problem/P11360)

来一发题解区暂时没有的做法。

---

## 思路
首先，求割边有如下两种方法：

+ 把图存下来，跑 tarjan。

时间复杂度 $O(N+M)$，空间复杂度 $O(N+M)$，后者因为题目限制会 MLE。

+ 在线维护一棵生成树（其实是森林，但为了方便表述称作生成树，后同理），如果新加入的边与树边构成了环就把环上的点缩成一个点，否则就是一条树边。所有边加完之后还在生成树上的边就是割边。

时间复杂度 $O(NM+N\alpha(N))$，空间复杂度 $O(N)$，前者因为题目限制会 TLE。

观察这两种做法，一种空间需求过高，一种时间需求过高，这启发我们**把两者结合一下**。

具体地，我们仍然考虑维护生成树，只不过我们并不每加一条边就更新树，而是设定一个阈值 $B$，每新加 $B$ 次边再更新这棵树。更新的时候，先把新的树边放到生成树上，然后对于每条新的非树边，用并查集合并环上的点。

这样，我们的时间复杂度变成了 $O(\frac{M}{B}\times N+N\alpha(N))$，空间复杂度变成了 $O(N+B)$。

容易发现 $B=N$ 时满足题目要求，于是最终时间复杂度 $O(M+N\alpha(N))$，空间复杂度 $O(N)$。

## AC code
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace cs{
	#define LL long long
	#define fir first
	#define sec second
	typedef pair<int,int> PII;
	const int N=1e5;
	const int INF=2e9;
	int n,m,B,bcnt;
	int bln[N+5],bcc[N+5];
	int Getfa(int x){return bln[x]==x?x:bln[x]=Getfa(bln[x]);}
	int Getbcc(int x){return bcc[x]==x?x:bcc[x]=Getbcc(bcc[x]);}
	int ecnt,pcnt;
	PII e[N+5],p[N+5];
	vector<int> v[N+5];
	int fa[N+5],dep[N+5];
	void dfs(int rt,int prt,int depth){
		fa[rt]=prt;
		dep[rt]=depth;
		for(auto u:v[rt]){
			if(u==prt) continue;
			dfs(u,rt,depth+1);
		}
	}
	void Merge(int x,int y){
		while(x!=y){
			if(dep[x]>dep[y]){
				bcc[x]=Getbcc(fa[x]);
				x=bcc[x];
			}
			else{
				bcc[y]=Getbcc(fa[y]);
				y=bcc[y];
			}
		}
	}
	void Update(){
		for(int i=1;i<=n;i++){
			v[i].clear();
			fa[i]=dep[i]=0;
			bcc[i]=Getbcc(i);
		}
		for(int i=1;i<=ecnt;i++){
			if(bcc[e[i].fir]==bcc[e[i].sec]) continue;
			v[bcc[e[i].fir]].push_back(bcc[e[i].sec]);
			v[bcc[e[i].sec]].push_back(bcc[e[i].fir]);
		}
		for(int i=1;i<=n;i++){
			if(!dep[bcc[i]]) dfs(bcc[i],0,1);
		}
		for(int i=1;i<=pcnt;i++){
			Merge(Getbcc(p[i].fir),Getbcc(p[i].sec));
		}
		pcnt=0;
	}
	int main(){
		ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
//		freopen("pipes.02b.in","r",stdin);
		cin>>n>>m;
		for(int i=1;i<=n;i++){
			bln[i]=i;
			bcc[i]=i;
		}
		B=n;
		bcnt=B;
		int x,y;
		while(m--){
			cin>>x>>y;
			if(Getfa(x)!=Getfa(y)){
				bln[Getfa(x)]=Getfa(y);
				e[++ecnt]={x,y};
			}
			else p[++pcnt]={x,y};
			bcnt--;
			if(bcnt==0){
				Update();
				bcnt=B;
			}
		}
		if(bcnt!=B) Update();
		for(int i=1;i<=ecnt;i++){
			if(Getbcc(e[i].fir)!=Getbcc(e[i].sec)) cout<<e[i].fir<<" "<<e[i].sec<<"\n";
		}
		return 0;
	}
}
int main(){
	cs::main();
	return 0;
}
```
