# 题目链接

[P3577 [POI2014] TUR-Tourism](https://www.luogu.com.cn/problem/P3577)。

# 分析

## 题目大意

给出 $n$ 个点 $m$ 条边的无向图，在第 $i$ 个点建立旅游站点花费 $c_i$，求最小的花费使每个点要么建立了旅游站点，要么它连出去的点中至少一个建立了旅游站点。

## 题目分析

注意到一个关键的信息：

> **任意两点间不存在节点数超过 $10$ 的简单路径。**

这也就说明了该图的每个连通块内的生成树深度不超过 $10$，于是便容易想出用树形加状压 dp，~~虽然在老师讲之前我就没往 dp 上想过~~。

考虑状态设计，$f_{s,u}$ 肯定有一维 $s$ 表示从根节点到当前节点的路径上的状态，那至于 $u$，如果表示为当前位于节点 $u$，那么空间将会爆，便考虑表示当前位于第 $u$ 层。

现在考虑每个点的状态。因为要考虑是否建站点和它周围节点是否建站点，所以可以得出 $3$ 种状态，$0$ 表示在该点建了站点，$1$ 表示没建站点且周围也没有站点，$2$ 表示没建站点但周围有站点。所以这是一个三进制下的状压。

现在考虑状态转移。

当 dfs 到一个点 $u$ 时，肯定会先被它的父亲转移，所以先枚举一维 $s$，表示从深度为 $0$（即根节点）到深度为 $dep_u-1$ 经过的路径的状态。然后在看它所连出去的点 $v$ 满足 $dep_v<dep_u$（因为要在路径上）在 $s$ 中的状态，然后可分为几种情况讨论（以下 $v$ 均表示满足 $u$ 与 $v$ 有边且 $dep_v<dep_u$ 的点）：

- 在当前 $u$ 点建站点，那么状态 $s$ 加上 $0\times 3^{dep_u}$ 即不变，然后由于 $u$ 建点的原因，所以如果 $s$ 的第 $v$ 位是 $1$，那么就会变为 $2$，所以 $s$ 还要再加上 $\sum{3^{dep_v}}$，记作 $cnt_u$，所以即可得出完整的转移方程：

$$
f_{s+cnt_u,dep_u}= f_{s,dep_u-1}+c_{u}
$$

- 接下来两种不在 $u$ 建站点的情况和 $s$ 的状态有关：
  - $\forall v$ 满足 $s$ 的第 $v$ 位不为 $0$，代表 $u$ 周围没有站点，那么状态 $s$ 加上 $1\times 3^{dep_u}$，则转移方程为：
  
  $$
  f_{s+1\times 3^{dep_u},dep_u}= f_{s,dep_u-1}
  $$
  
  - 至少一个 $v$ 满足 $s$ 的第 $v$ 为 $0$，代表 $u$ 周围有站点，那么状态 $s$ 加上 $2\times 3^{dep_u}$，则转移方程为：
  
  $$
  f_{s+2\times 3^{dep_u},dep_u}= f_{s,dep_u-1}
  $$
  
注意一点，第一种转移需要跟它本身取 $\min$，因为状态可能会重复。

但是这只是从父亲转移，当 dfs 完它儿子时，回溯时也要更新它自己，相当于将它下面的状态给处理完了，此时转移已经包含下面的了。

即枚举一维 $s$，但此时是枚举从深度为 $0$ 到深度为 $dep_u$ 了，需包含它自己，然后有：

$$
f_{s,dep_u}= \min(f_{s,dep_u+1},f_{s+2\times 3^{dep_u+1},dep_u+1})
$$

这里就有点抽象，其实本来有三种：

- $s$ 的 $dep_u$ 位为 $0$，那么就在 $f_{s,dep_u+1}$ 与 $f_{s+2\times 3^{dep_u+1},dep_u+1}$ 中取小，因为它儿子要么建要么不建，不建的话因为 $u$ 有站点，所以周围有站点。

- $s$ 的 $dep_u$ 位为 $1$，那么只能赋值为 $f_{s+2\times 3^{dep_u+1},dep_u+1}$，因为如果它儿子建了，那它应该是 $2$。

- $s$ 的 $dep_u$ 位为 $2$，那么只能赋值为 $f_{s,dep_u+1}$，因为它没建，所以它儿子必须建。

那为什么可以直接赋值为两个中的较小值呢？因为后两种情况的另外一种赋值都没有被更新过，所以都是初始值正无穷。也可以换一种理解，这两种取值的更新都考虑过 $s$ 的第 $dep_u$ 位状态，所以可以理解为 $s$ 是确定的。

然后是一些细节，因为 $f_{s,u}$ 存的是第 $u$ 层，所以在每次从父节点更前时，都应初始化正无穷；至于根节点的赋值，有 $f_{0,0}=c_{u}$，$f_{0,1}=0$，$f_{0,2}=\infty$，最终答案即为 $\min(f_{0,0},f_{0,2})$。然后还要考虑不连通的情况，答案每次累加。

Code：
```
#include<bits/stdc++.h>
using namespace std;
struct node{
	int y,next;
}e[50010];
bool vis[20010];
int cnt,elast[20010];
void add(int x,int y){
	e[++cnt].y=y;
	e[cnt].next=elast[x];
	elast[x]=cnt;
}//链式前向星
int k[11];//预处理3的次幂
int f[11][60000];//0:建,1:不建未覆盖,2:不建但覆盖 
int dep[20010];
int c[20010];
int getnum(int s,int p){
	return s/k[p]%3;
}//看s的第p位
vector<int>fath;
void dfs(int u){
	vis[u]=true;
	if(!dep[u]){
		f[0][0]=c[u];
		f[0][1]=0;
		f[0][2]=1e9;//给根节点初始化
	}
	else{
		fath.clear();
		for(int i=elast[u];i;i=e[i].next){
			int v=e[i].y;
			if(dep[v]<dep[u]){
				fath.push_back(v);
			}//先存入所有满足条件的v，节省时间复杂度
		}
		for(int s=0;s<k[dep[u]+1];s++)f[dep[u]][s]=1e9;//初始化为正无穷
		for(int s=0;s<k[dep[u]];s++){//枚举状态
			int sum=0,ts=0;
			for(auto v:fath){
				if(getnum(s,dep[v])==1)sum+=k[dep[v]];
				if(getnum(s,dep[v])==0)ts++;
			}
			f[dep[u]][s+sum]=min(f[dep[u]][s+sum],f[dep[u]-1][s]+c[u]);
			if(ts)f[dep[u]][s+2*k[dep[u]]]=f[dep[u]-1][s];
			else f[dep[u]][s+k[dep[u]]]=f[dep[u]-1][s];//由父节点更新
		}
	}
	for(int i=elast[u];i;i=e[i].next){
		int v=e[i].y;
		if(!vis[v]){
			dep[v]=dep[u]+1;
			dfs(v);
			for(int s=0;s<k[dep[u]+1];s++){//枚举状态
				f[dep[u]][s]=min(f[dep[u]+1][s],f[dep[u]+1][s+2*k[dep[u]+1]]);//由子节点更新
			}
		}
	}
}
int main(){
	int ans=0;
	k[0]=1;
	for(int i=1;i<=10;i++)k[i]=k[i-1]*3;
	int n,m;
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)scanf("%d",&c[i]),dep[i]=11;
	for(int i=1;i<=m;i++){
		int x,y;
		scanf("%d%d",&x,&y);
		add(x,y);
		add(y,x);
	}
	for(int i=1;i<=n;i++){
		if(!vis[i]){//可能存在多个连通块的情况
			dep[i]=0;
			dfs(i);
			ans+=min(f[0][0],f[0][2]);//求和
		}
	}
	printf("%d",ans);
	return 0;
}
```
