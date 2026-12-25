# 匈牙利算法

题意：求最大权完美匹配和方案。

## Part 0

Kuhn-Munkres 算法，即 KM 算法、匈牙利算法，可以解决此~~毒瘤~~题。

您做到了这道紫题，因此我假定您已经知道了[二分图](https://oi-wiki.org/graph/bi-graph/)，[图的匹配](https://oi-wiki.org/graph/graph-matching/graph-match/)，以及[二分图完美匹配](https://oi-wiki.org/graph/graph-matching/graph-match/#完美匹配)的定义。

标准的解法参见 [OI-wiki](https://oi-wiki.org/graph/graph-matching/bigraph-weight-match/)。

如果您~~和我一样~~既没看懂 OI-wiki，也没看懂其他题解，欢迎您欣赏~~我的大作~~。

## Part 1
###### dfs 大法好！
直接暴搜，获得 $9pts$ 的高分。
## Part 2
###### 蒟蒻初学网络流
新建一个源点和一个汇点，源点向所有左部点连一条流量为 $1$，费用为 $0$ 的边，每个右部点向汇点连一条流量为 $1$，费用为 $0$ 的边，每条题目给的边连一条流量为 $1$，费用为 $-w$ 的边。

EK+SPFA 跑最小费用最大流，获得 $46pts$ 的高分。

其他题解甚至把这种方法优化到了可以通过此题，但是 wtcl，并不会优化的方法。
## Part 3
###### 初步尝试，不想看请跳过
先列出定义：

**可行顶标**：给每个结点 $i$ 分配一个权值 $l_i$，对于所有边 $(x,y)$，满足 $w(x,y)\le l_x+l_y$。

什么意思呢？

每条边的边权都要小于它的两个端点的顶标之和。

我们发现，如果把右部点的顶标设为 $0$，左部点的顶标设为与它相接的所有边的最大权值，刚好可以满足需要。

**相等子图**：在一组可行顶标下原图的生成子图，包含所有点但只包含满足 $w(x,y)=l_x+l_y$ 的边  $(x,y)$。

接下来是一个~~高深的~~定理：

**对于某组可行顶标，如果其相等子图存在完美匹配，那么该匹配就是原二分图的最大权完美匹配。**

**证明**：根据定义，相等子图的完美匹配覆盖了所有点，其完美匹配就是所有点的顶标和。同时，每条边的边权都要小于它的两个端点的顶标之和，所以该匹配就是最大权完美匹配。

那么，我们的目标就是不断调整可行顶标，使得相等子图的边变多，成为完美匹配。

我们现在有了一个相等子图，如何往里加边呢？

**增广路**：始于非匹配点且终于非匹配点（除了起始的点）的由匹配边与非匹配边交错而成的路径。

翻译成人话，就是：

增广路上非匹配边比匹配边的数量多一。我们把增广路上的非匹配边和匹配边反转，就可以把增广路两端的非匹配点纳入匹配点，同时匹配边数量加一。

这个过程就叫**增广**。

请看[增广路定理](https://oi-wiki.org/graph/graph-matching/augment/)。

于是，我们的思路就是：从左部的一个非匹配点出发，不断找增广路进行增广，直到出现完美匹配。

但是，如果一直找不到增广路，最后就会扩展出一棵**匈牙利树**，又叫交错树。

我们把匈牙利树中在左部的点集称为 $S$，在右部的点集称为 $T$，其余部分分别称为 $S'$，$T'$。

我们发现，此时 $S$ 到 $T'$、$S'$ 到 $T$ 没有匹配边（一个点只能匹配一条边），$S$ 到 $T'$ 没有非匹配边（否则可以纳入匈牙利树）。或者说，$S'$ 到 $T$ 没有边，$S'$ 到 $T$ 只有非匹配边。

我们希望给 $S$ 中所有点的顶标减去 $a$，$T$ 中所有点的顶标加上 $a$，使得原图中没有边退出的同时，$S$ 到 $T'$ 有新边加入相等子图。这里 $a$ 应取 $\min\{l_x+l_y-w(x,y)|x\in S,y\in T'\}$，这样刚好使 $(x,y)$ 这条边加入子图。

（~~怎么样，很清晰吧~~ 自行画图理解一下）

## Part 4
###### 我知道您懒得画图
有了理论，让我们模拟一下吧！~~（图有亿点丑）~~如果您有哪一步不理解，请回看**Part 3**部分。

![1](https://cdn.luogu.com.cn/upload/image_hosting/14heaurb.png)

首先，初始化结点顶标：把右部点的顶标设为 $0$，左部点的顶标设为与它相接的所有边的最大权值。

$l_1=6,l_2=5,l_3=5,l_4=3,$

$l_5=0,l_6=0,l_7=0,l_8=0$

生成相等子图并求出它的最大匹配：

![2](https://cdn.luogu.com.cn/upload/image_hosting/13qdc38g.png)

发现左部点中 $4$ 还未匹配，从 $4$ 号点开始，沿匹配边-非匹配边-···的交替路线扩展出匈牙利树：

![3](https://cdn.luogu.com.cn/upload/image_hosting/8oz09ldt.png)

得到 $S=\{3,4\}$，$S'=\{1,2\}$；$T=\{8\}$，$T'=\{5,6,7\}$：

![4](https://cdn.luogu.com.cn/upload/image_hosting/hr28jt0x.png)

接下来，我们要重复以下操作：

再看原图，找到 $a=min\{l_x+l_y-w(x,y)|x\in S,y\in T'\}=1$ 并修改顶标：

$l_1=6,l_2=5,l_3=4,l_4=2,$

$l_5=0,l_6=0,l_7=0,l_8=1$

此时 $(3,7)$ 加入子图。

我们遇到了第一种情况：$7$ 号点已经匹配，于是我们把 $7$ 号点加入 $T$，把与它匹配的 $2$ 号点加入 $S$。

![5](https://cdn.luogu.com.cn/upload/image_hosting/u9bgxjcd.png)

再看原图，找到 $a=min\{l_x+l_y-w(x,y)|x\in S,y\in T'\}=2$ 并修改顶标：

$l_1=6,l_2=3,l_3=2,l_4=0,$

$l_5=0,l_6=0,l_7=2,l_8=3$

此时 $(2,6)$ 加入子图。

![6](https://cdn.luogu.com.cn/upload/image_hosting/g97cubbz.png)

我们遇到了第二种情况：$6$ 号点未匹配，于是我们找到了一条增广路 $4-8-3-7-2-6$，对它增广：

![7](https://cdn.luogu.com.cn/upload/image_hosting/22t0c3d2.png)

相等子图出现完美匹配，算法结束。答案即为 $16$。

~~这份图解清晰易懂，连我这个超级大蒟蒻都看懂了！~~

## Part 5
###### 上代码
让我们来分析一下复杂度。

每次修改顶标都要遍历左部点和右部点，找到 $a$ 的值又需要遍历左部点和右部点，总共是 $O(n^4)$。然而，$n\le500$，~~成功T飞~~。

优化的方法是，定义**松弛量** $slack_y=\min\{l_x+l_y-w(x,y)\}$，于是 $a$ 的计算就优化为 $a=\min\{slack_y|y\in T'\}$。

$slack_y$ 的更新方法是，如果 $y$ 在 $T'$ 中，就把 $slack_y$ 减去 $a$（因为 $S$ 中的点的顶标都减掉了 $a$，而加入的边只可能在 $S$ 和 $T'$ 之间）。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int _=505;
int n,m;
long long w[_][_];//邻接矩阵建图 
long long lx[_],ly[_];//顶标 
long long slack[_];//松弛量 
bool s[_],t[_];//S集和T集 
int match[_];//右部点的对应点 
void init(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			w[i][j]=-INT_MAX;//初始化矩阵 
	for(int i=1,x,y,h;i<=m;i++){
		scanf("%d%d%d",&x,&y,&h);
		w[x][y]=h;
	}//建图 
	for(int i=1;i<=n;i++){
		ly[i]=match[i]=0;
		lx[i]=-INT_MAX;
		for(int j=1;j<=n;j++)
			lx[i]=max(lx[i],w[i][j]);
	}//初始化顶标 
}
bool dfs(int i){
	s[i]=1;//加入匈牙利树 
	for(int j=1;j<=n;j++){
		if(t[j])continue;
		if(lx[i]+ly[j]==w[i][j]){
			t[j]=1;//加入匈牙利树 
			if(!match[j]||dfs(match[j])){
				//未匹配或可继续扩展 
				match[j]=i;//匹配 
				return 1;
			}
		}
		else
			slack[j]=min(slack[j],lx[i]+ly[j]-w[i][j]);
	}
	return 0;
}
void chg(){
	long long a=INT_MAX;
	for(int j=1;j<=n;j++)
		if(!t[j])
			a=min(a,slack[j]);
			//计算修改的值 
	for(int i=1;i<=n;i++){
		if(s[i])lx[i]-=a;
		if(t[i])ly[i]+=a;
		else slack[i]-=a;
		//修改松弛量 
	}//修改顶标 
}
void KM(){
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++)
			slack[j]=INT_MAX; 
		while(1){
			for(int j=1;j<=n;j++)
				s[j]=t[j]=0;//初始化S,T
			if(dfs(i))break;
			else chg();
		}
	}
}
void print(){
	long long ans=0;
	for(int j=1;j<=n;j++)
		ans+=w[match[j]][j];
	printf("%lld\n",ans);
	for(int j=1;j<=n;j++)
		printf("%d ",match[j]);
}
int main(){
	init();
	KM();
	print();
	return 0;
}
```
然而，神奇的事情发生了！

![114514](
https://cdn.luogu.com.cn/upload/image_hosting/rsutnpvm.png)

神奇的数据把 $O(n^3)$ 卡到了 $O(n^4)$！
~~这份代码不辱使命，拿到了 $45pts$ 的高分！！！~~

## Part 6
###### 真正的 $O(n^3)$
我们发现，dfs 的过程中，很多边被重复遍历了很多次，大大降低了速度。

如果我们把 dfs 改成 bfs 呢？（借鉴了一下[Singercoder大佬](https://www.luogu.com.cn/user/239241)的代码部分。）
```cpp
#include<bits/stdc++.h>
using namespace std;
const int _=505;
int n,m;
long long w[_][_];//邻接矩阵建图 
long long lx[_],ly[_];//顶标 
long long slack[_];//松弛量 
bool s[_],t[_];//S集和T集 
int match[_];//右部点的对应点 
int pre[_][2];//记录匈牙利树 
void init(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			w[i][j]=-1e12;//初始化矩阵 
	for(int i=1,x,y,h;i<=m;i++){
		scanf("%d%d%d",&x,&y,&h);
		w[x][y]=h;
	}//建图 
	for(int i=1;i<=n;i++){
		ly[i]=match[i]=0;
		lx[i]=-1e12;
		for(int j=1;j<=n;j++)
			lx[i]=max(lx[i],w[i][j]);
	}//初始化顶标 
}
void chg(int j){
	//0表示右对左，1表示左对右 
	while(j){
		int i=pre[pre[j][0]][1];
		pre[pre[j][0]][1]=j;
		match[j]=pre[j][0];
		j=i;
	}
}
void bfs(int b){
	for(int i=1;i<=n;i++){
		s[i]=t[i]=pre[i][0]=0;
		slack[i]=1e12;
	}
	queue<int>q;
	q.push(b);
	while(1){
		while(!q.empty()){
			int i=q.front();
			q.pop();
			s[i]=1;
			for(int j=1;j<=n;j++){
				if(t[j])continue;
				if(slack[j]>lx[i]+ly[j]-w[i][j]){
					slack[j]=lx[i]+ly[j]-w[i][j];
					pre[j][0]=i;//记录匈牙利树 
					if(!slack[j]){//可以加入子图 
						t[j]=0;//加入T集 
						if(!match[j]){
							//遇到未匹配点，必须增广！
							chg(j);
							return;
						} 
						else//已匹配，必须入队！ 
							q.push(match[j]);
					}
				}
			}
		}
		long long a=1e12;
		for(int j=1;j<=n;j++)
			if(!t[j])
				a=min(a,slack[j]);//计算修改值
		for(int i=1;i<=n;i++){
			if(s[i])lx[i]-=a;
			if(t[i])ly[i]+=a;
			else slack[i]-=a;
		}
		for(int j=1;j<=n;j++){
			if(t[j])continue;
			if(!slack[j]){
				t[j]=1;
				if(!match[j]){
					chg(j);
					return;
				}
				else q.push(match[j]);
			}
		}
	}
}
void KM(){
	for(int i=1;i<=n;i++)
		bfs(i);
}
void print(){
	long long ans=0;
	for(int j=1;j<=n;j++)
		ans+=w[match[j]][j];
	printf("%lld\n",ans);
	for(int j=1;j<=n;j++)
		printf("%d ",match[j]);
}
int main(){
	init();
	KM();
	print();
	return 0;
}
```

终于结束了！

## Part 7

THE END
