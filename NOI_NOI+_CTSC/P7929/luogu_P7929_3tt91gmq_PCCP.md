## 题意

给定一个 $ n $ 个点的基环树，现在对基环树上的点染色，使得每个点都有且仅有一个与他相连的点（不包括它自身）被染色，求最少的染色点数，或者返回无解。

## 做法

其实基环树 DP 就是树形 DP，只是需要额外考虑环上断边两个端点的情况。

对于普通的树来说，DP 式子并不难推，我们可以设 DP 数组为 $ f_{x,a,b} $；其中 $ a,b \in \{ 0,1 \} $。

则有以下转移式：

$$ f_{x,0,0}=\displaystyle\sum_{v \in son_x}{f_{v,0,1}} $$

$$ f_{x,0,1}=\displaystyle\min_{y \in son_x}(f_{v,1,1} + \displaystyle\sum_{v \in \complement_{son_x}{y}}{f_{v,0,1}}) $$

$$ f_{x,1,0}=1+\displaystyle\sum_{v \in son_x}{f_{v,0,0}} $$

$$ f_{x,1,1}=1+\displaystyle\min_{y \in son_x}(f_{v,1,0} + \displaystyle\sum_{v \in \complement_{son_x}{y}}{f_{v,0,0}}) $$

其中，$ f_{x,0/1,0/1} $ 代表 当前节点为 $ x $，当前节点**否/是**被染色，与当前节点相邻的点中**父亲/儿子**被染色的最小代价；$ son_{x} $ 表示 $ x $ 的子节点的集合。

那么把树上两点连边形成一个基环树又会多有哪些限制呢？对于这种我们一般选择增加状态或分类讨论，我这里选择分类讨论这些情况：

首先我们规定：把断开的边的两端点记为 $ pccp $ 与 $ zyh $，其中 $ pccp $ 是树的根。$ fa_x $ 表示 $ x $ 的父节点。

* 第一种情况：$ f_{pccp,0,0} $ 对应 $ f_{zyh,1,0/1} $，即根节点无色且父节点有色，即根节点的兄弟节点必须有色（因为根节点无父节点，对应为兄弟节点）。强制限定 $ f_{zyh,0,0}=f_{zyh,0,1}=inf $ 即可。

* 第二种情况：$ f_{pccp,0,1} $ 对应 $ f_{zyh,0,0/1} $，即根节点无色且子节点有色，即兄弟节点必须无色。强制限定 $ f_{zyh,1,0}=f_{zyh,1,1}=inf $ 即可。

* 第三种情况：$ f_{pccp,1,0} $ 对应 $ f_{zyh,1,2} $，诶，这里就有野生吴彦祖要问了，为什么会多出一个 $ f_{x,a,2} $ 状态来呢？那是因为这代表根节点有色且兄弟节点也有色；那兄弟节点的子节点和父节点都不能有颜色，并且兄弟节点的子节点和父节点都被兄弟节点控制，这个状态就是对应这种情况。这样方便转移，对于兄弟节点的父节点我们就不用再分类讨论了。$ f_{zyh,1,2}=\displaystyle \sum_{v \in son_{zyh}} {f_{v,0,0}} $，$ f_{fa_{zyh},0,1}=f_{zyh,1,2}+\displaystyle\sum_{v \in \complement_{son_{fa_{zyh}}}{zyh}}{f_{v,0,1}} $，并且有且只有 $ f_{zyh,1,2} $ 与 $ f_{fa_{zyh},0,1} $ 两个状态合法，其他赋极大值即可。

* 第四种情况：$ f_{pccp,1,1} $ 对应 $ f_{zyh,0,2} $，代表根节点有色，兄弟节点无色。兄弟节点的父节点只要无色即可，因此限制比第三种状态少。

注意：初始时 $ f_{x,1,1} $ 与 $ f_{x,0,1} $ 都需要赋极大值作为初值。数组需要开 long long 类型，菊花图会爆 int。每次做完 DP 要清空数组。

虽然分类讨论要做四次 DP，写四个函数，但是他们的底子是一样的，复制后改一下就好了，代码看着多，其实内涵没多少。

## 代码：

```cpp
#include<iostream>
#include<cstdio>
#include<cmath>
#include<algorithm>
#include<cstring>
#include<set>
#include<queue>
#include<stack>
#include<vector>
using namespace std;
typedef pair<int,int> PII;
const int N=2e5+10;
const int INF=1e6+10;
int n,pccp,zyh,br;
int he[N],to[N<<1],ne[N<<1],tot=1;
int fat[N],dfo[N];
__int128 ans=1e18,f[N][2][3],cnt;
void addedge(int x,int y){
	to[++tot]=y;
	ne[tot]=he[x];
	he[x]=tot;
}
void get(int x,int f){ //找到要断的边
	dfo[x]=++cnt;
	for(int i=he[x];i;i=ne[i]){
		int v=to[i];
		if(v==f||i==br||i==(br^1)){
			continue;
		}
		if(dfo[v]&&!br){
			br=i;
		}
		get(v,x);
	}
}
//分别对应上面说的各种情况
void dp1(int x,int fa){
	f[x][1][1]=f[x][0][1]=INF;
	fat[x]=fa;
	for(int i=he[x];i;i=ne[i]){
		int v=to[i];
		if(v==fat[x]||i==br||i==(br^1)){
			continue;
		}
		dp1(v,x);
		f[x][1][0]+=f[v][0][0];
		f[x][0][0]+=f[v][0][1];
	}
	f[x][1][0]++;
	for(int i=he[x];i;i=ne[i]){
		int v=to[i];
		if(v==fat[x]||i==br||i==(br^1)){
			continue;
		}
		f[x][1][1]=min(f[x][1][1],f[x][1][0]-f[v][0][0]+f[v][1][0]);
		f[x][0][1]=min(f[x][0][1],f[x][0][0]-f[v][0][1]+f[v][1][1]);
	}
	if(x==zyh){
		f[x][0][0]=f[x][0][1]=INF;
	}
}
void dp2(int x){
	f[x][1][1]=f[x][0][1]=INF;
	for(int i=he[x];i;i=ne[i]){
		int v=to[i];
		if(v==fat[x]||i==br||i==(br^1)){
			continue;
		}
		dp2(v);
		f[x][0][0]+=f[v][0][1];
		f[x][1][0]+=f[v][0][0];
	}
	f[x][1][0]++;
	for(int i=he[x];i;i=ne[i]){
		int v=to[i];
		if(v==fat[x]||i==br||i==(br^1)){
			continue;
		}
		f[x][0][1]=min(f[x][0][1],f[x][0][0]-f[v][0][1]+f[v][1][1]);
		f[x][1][1]=min(f[x][1][1],f[x][1][0]-f[v][0][0]+f[v][1][0]);
	}
	if(x==zyh){
		f[x][1][0]=f[x][1][1]=INF;
	}
}
void dp3(int x){
	bool yet=false;
	f[x][1][1]=f[x][0][1]=INF;
	for(int i=he[x];i;i=ne[i]){
		int v=to[i];
		if(v==fat[x]||i==br||i==(br^1)){
			continue;
		}
		dp3(v);
		if(v==zyh){
			f[x][1][0]+=f[v][0][0];
			f[x][0][0]+=f[v][1][2];
			yet=true;
		}
		else{
			f[x][1][0]+=f[v][0][0];
			f[x][0][0]+=f[v][0][1];
		}
		f[x][1][2]+=f[v][0][0];
	}
	f[x][1][0]++;
	f[x][1][2]++;
	if(yet==true){
		f[x][0][1]=f[x][0][0];
		f[x][0][0]=f[x][1][0]=f[x][1][0]=INF;
		return;
	}
	for(int i=he[x];i;i=ne[i]){
		int v=to[i];
		if(v==fat[x]||i==br||i==(br^1)){
			continue;
		}
		if(v==zyh){
			continue;
		}
		f[x][1][1]=min(f[x][1][1],f[x][1][0]-f[v][0][0]+f[v][1][0]);
		f[x][0][1]=min(f[x][0][1],f[x][0][0]-f[v][0][1]+f[v][1][1]);
	}
	if(x==zyh){
		f[x][1][1]=f[x][0][0]=f[x][0][1]=f[x][1][0]=INF;
	}
}
void dp4(int x){
	f[x][1][1]=f[x][0][1]=INF;
	for(int i=he[x];i;i=ne[i]){
		int v=to[i];
		if(v==fat[x]||i==br||i==(br^1)){
			continue;
		}
		dp4(v);
		if(v==zyh){
			f[x][0][0]+=f[v][0][2];
			f[x][1][0]+=f[v][0][0];
		}
		else{
			f[x][1][0]+=f[v][0][0];
			f[x][0][0]+=f[v][0][1];
		}
		f[x][0][2]+=f[v][0][1];
	}
	f[x][1][0]++;
	for(int i=he[x];i;i=ne[i]){
		int v=to[i];
		if(v==fat[x]||i==br||i==(br^1)){
			continue;
		}
		if(v==zyh){
			continue;
		}
		f[x][1][1]=min(f[x][1][1],f[x][1][0]-f[v][0][0]+f[v][1][0]);
		f[x][0][1]=min(f[x][0][1],f[x][0][0]-f[v][0][1]+f[v][1][1]);
	}
	if(x==zyh){ 
		f[x][1][0]=f[x][1][1]=f[x][0][1]=f[x][0][0]=INF;
	}
}
int main(){
	scanf("%d",&n);
	int x,y;
	for(int i=1;i<=n;i++){
		scanf("%d%d",&x,&y);
		addedge(x,y);
		addedge(y,x);
	}
	get(1,0);
	pccp=to[br],zyh=to[br^1];
	dp1(pccp,0);
	ans=f[pccp][0][0];
	memset(f,0,sizeof f);
	dp2(pccp);
	ans=min(ans,f[pccp][0][1]);
	memset(f,0,sizeof f);
	dp3(pccp);
	ans=min(ans,f[pccp][1][0]);
	memset(f,0,sizeof f);
	dp4(pccp);
	ans=min(ans,f[pccp][1][1]);
	memset(f,0,sizeof f);
	long long res=ans;
	if(ans>=INF){
		printf("-1\n");
	}
	else{
		printf("%lld\n",res);
	}
}
//love zyh
```
