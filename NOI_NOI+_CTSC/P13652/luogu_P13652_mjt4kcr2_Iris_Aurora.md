> 这是一道交互题。
>
> 给定一棵 $n$ 个节点的无根树。
>
> 保证不存在度数为 $2$ 的节点，给定 $D$ 个标记，要求任意时刻每个节点至多只能有 $1$ 个标记。
>
> 初始时，防守方将 $D$ 个标记任意放置在树上的 $D$ 个不同节点上。
>
> 每回合攻击方选择并指定一个目标节点 $x$，
>
> 防守方可以让每个标记在树上移动至多 $1$ 步（留在原地或者移动到相邻节点），要求移动完成后，仍满足每个节点上最多只有一个标记。
>
> 若防守方移动结束后，目标节点 $x$ 上没有标记，则攻击方立即获胜，否则成功防守，进入下一回合，交互最多进行 $365$ 回合。
>
> 你可以选择作为防守方或者攻击方，要求在游戏中获胜。
>
> $4\le n\le 100,0\le D\le n$。

不妨设叶子节点有 $lf$ 个（因为是无根树，所以度数为 $1$ 的我们都称为叶子节点），那么非叶子节点有 $num=n-lf$ 个，然后我们把一个非叶子节点提起来做根。

整棵树的度数之和为 $2n-2$，而非叶子节点的度数 $\ge3$，则有 $lf\times 1+num\times 3\le 2(lf+num)-2$，推出 $lf\ge num+2$。

发现叶子节点一定比非叶子节点多，于是我们考虑 $D$ 和 $num$ 的数量关系。

然后我们会在 $D>num$ 时作为防守方，

具体地，我们可以在所有非叶子节点上放置标记，并在至少 $1$ 个叶子节点上放置标记，

当攻击方攻击非叶子节点时，我们选择不动，

否则我们找到一个有标记的叶子节点 $y$，顺着 $x,y$ 在树上的链依次传递标记，

此时你会发现这棵树仍满足非叶子节点上均有标记，改变的只有 $x,y$ 的标记状态，

所以只要能找到 $y$ 防守就是成功的，而我们前面保证了至少有 $1$ 个有标记的叶子节点，于是一定可行。

反之我们会在 $D\le num$ 时作为攻击方，

如果有一个点和它周围所有点都没有标记，那么我们攻击这个点就能胜利。

否则我们选择攻击叶子节点使得标记往下传递而更有可能出现非叶子节点的空白。

我们记录每个叶子节点被攻击的次数 $cnt$ 并优先攻击攻击次数少的，显然这样使得标记分开的概率更大。

因为 $D\le num$，显然防守方做不到一直保证所有非叶子节点有标记，所以攻击方一定会赢。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define ull unsigned long long
#define ld long double
#define PII pair<int,int>
using namespace std;
const int MAXN = 1e2 + 10;
const int inf = 0x3f3f3f3f;

int n,Cnt;
int dep[MAXN],fa[MAXN],deg[MAXN];
int a[MAXN],b[MAXN],cnt[MAXN],num=0,lf=0;
vector<int>G[MAXN];
PII e[MAXN];
bool us[MAXN],val[MAXN],vis[MAXN];

void dfs(int u,int fth){
	dep[u]=(fth!=-1?dep[fth]+1:0),fa[u]=fth;
	for(int v:G[u]){
		if(v==fth) continue;
		dfs(v,u);
	}
}

int main(){
	scanf("%d%d",&n,&Cnt);
	FL(i,1,n-1){
		int u,v;
		scanf("%d%d",&u,&v);
		G[u].push_back(v);
		G[v].push_back(u);
		deg[u]++,deg[v]++;
	}
	FL(i,0,n-1){
		assert(deg[i]!=2);
		if(deg[i]==1) a[++lf]=i;
		else b[++num]=i,us[i]=1;
	}
	dfs(b[1],-1);
	if(Cnt>num){
		puts("DEFEND");
		FL(i,1,num) printf("%d ",b[i]);
		FL(i,num+1,Cnt) printf("%d ",a[i-num]),val[a[i-num]]=1;
		puts(""),fflush(stdout);
		int x,y;
		while(~scanf("%d",&x)&&x!=-1){
			if(us[x]||val[x]) puts("0"),fflush(stdout);
			else{
				vector<PII> Ed1,Ed2;
				FL(i,1,lf)
					if(val[a[i]]){val[a[i]]=0,val[x]=1,y=a[i];break;}
				while(dep[x]!=dep[y]){
					if(dep[x]>dep[y]) Ed1.push_back({fa[x],x}),x=fa[x];
					else Ed2.push_back({y,fa[y]}),y=fa[y];
				}
				while(x!=y){
					Ed1.push_back({fa[x],x}),x=fa[x];
					Ed2.push_back({y,fa[y]}),y=fa[y];
				}
				reverse(Ed2.begin(),Ed2.end());
				Ed1.insert(Ed1.end(),Ed2.begin(),Ed2.end());
				printf("%d\n",(int)Ed1.size());
				for(auto i:Ed1) printf("%d %d\n",i.first,i.second);
				fflush(stdout);
			}
		}
	}
	else{
		puts("ATTACK");
		fflush(stdout);
		FL(i,1,Cnt){
			int x;
			scanf("%d",&x);
			vis[x]=1;
		}
		while(1){
			int x=-1; 
			FL(u,0,n-1){
				bool fg=!vis[u];
				for(int v:G[u])
					if(vis[v]){fg=0;break;}	
				if(fg){x=u;break;}
			}
			if(x==-1){
				int mn=inf;
				FL(u,0,n-1)
					if(!vis[u]&&deg[u]==1&&cnt[u]<mn) mn=cnt[u],x=u;
			}
			cnt[x]++;
			printf("%d\n",x);
			fflush(stdout);
			int K;
			if(scanf("%d",&K)!=1) exit(0);
			FL(i,1,K) scanf("%d%d",&e[i].first,&e[i].second);
			FL(i,1,K) vis[e[i].first]=0;
			FL(i,1,K) vis[e[i].second]=1;
		}
	}
} 
```
