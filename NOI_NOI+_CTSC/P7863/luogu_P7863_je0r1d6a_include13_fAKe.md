好家伙，nbwnd 三个月前讲的题现在才过掉。

而且这还是 inf 个题中唯一解决的。

## 题意

给定一个 $n\times m$ 网格。每个格子有高度 $h_{i,j}$，有两种行走方式：

- 向四联通且高度**严格小于**目前格子的格子走。不消耗代价。
- 向任意一个格子走。消耗的代价为 $1$，消耗的体力为 $h_{i',j'}-h_{i,j}$。其中 $(i',j')$ 是接下来走到的格子。**代价可以为负。**

目标是走过所有的格子恰好一次并回到原点。在代价尽量小的情况下体力尽量小。

$n,m\le 50$。

## 解法

看到数据范围就已经可以开始往网络流上想了。

考虑[最小路径覆盖问题](https://www.luogu.com.cn/problem/P2764)的建图方式：对于边 $u\to v$，从 $st_u\to ed_v$。然后跑最大匹配即可。

本题的第一问也可以这么做。注意到**图是一个 DAG**（因为只能从 $h$ 大的向 $h$ 小的连边），所以也使用相同的方式连边。第一问的答案即为 $n\times m$ 减去最大匹配。

第二问就是把最大流的问题换成了费用流。以下用 $(u,v,w,x)$ 代表一条从 $u$ 指向 $v$，流量限制为 $w$、费用为 $x$ 的边。注意其反向为 $(v,u,0,-x)$。按照费用流的写法去写就是了。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define mp(a,b) make_pair(a,b)
using namespace std;

inline int read(){
	int a=0,b=1;
	char c=getchar();
	while(!isdigit(c)){
		if(c=='-')	b=-1;
		c=getchar();
	}
	while(isdigit(c)){
		a=(a<<1)+(a<<3)+(c-'0');
		c=getchar(); 
	}
	return a*b;
} 
inline void write(int x){
	if(x<0)	putchar('-'),x=-x;
	if(x>=10)	write(x/10);
	putchar(x%10+48);
}
inline void write1(int x){
	write(x),putchar(' ');
}
inline void write2(int x){
	write(x),putchar('\n');
}
/*
经典网络流题目！ 
考虑以下建图：直接把开头是正边权 结尾是复边权  
*/
struct node{
	int to,nxt,w,x;	//w 代表代价 x 代表费用  
}edge[1919810];
int head[1919810],eidx=1;
void add(int u,int v,int w,int x){
	eidx++,edge[eidx].to=v,edge[eidx].w=w,edge[eidx].x=x,edge[eidx].nxt=head[u],head[u]=eidx;
} 
void Add(int u,int v,int w,int x){
	add(u,v,w,x),add(v,u,0,-x);
}
int n,m,x_,y_;
int h[70][70],st[70][70],ed[70][70],S=0,T=1,vidx=1;
int dx[4]={0,1,0,-1},dy[4]={1,0,-1,0};

int include13=0,include13_fAKe=0;

int zdl[114514];	//代表最短路要找的路 
int lst[114514],lst1[114514];	//最短路树的情况  
bool bfs(){
	for(int i=0;i<=vidx;i++)	zdl[i]=1e18,lst[i]=lst1[i]=-1;
	zdl[0]=0;
//	priority_queue<pair<int,int> > q; 
	queue<int> q;
	q.push(0);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=edge[i].nxt){
			int v=edge[i].to,w=edge[i].w,x=edge[i].x;
			if(w<=0)	continue;
			if(zdl[v]>zdl[u]+x){
				zdl[v]=zdl[u]+x,lst[v]=u,lst1[v]=i;
				q.push(v);
			}
		}
	}
	return zdl[1]<1e16;
}
#undef int
int main(){
	#define int long long
	n=read(),m=read(),x_=read(),y_=read();	//首先要发现 x0,y0 是没用的？  
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			h[i][j]=read(),st[i][j]=++vidx,ed[i][j]=++vidx;
			Add(S,st[i][j],1,h[i][j]),Add(ed[i][j],T,1,-h[i][j]);
			
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			for(int k=0;k<4;k++){
				int x=i+dx[k],y=j+dy[k];
				if(1<=x&&x<=n&&1<=y&&y<=m&&h[i][j]>h[x][y]){
					Add(st[i][j],ed[x][y],1,0);
				}
			}
		}
	}
	while(bfs()){
		include13++,include13_fAKe+=zdl[1];
//		cout<<'#'<<include13<<' '<<include13_fAKe<<endl; 
		int now=1;
		while(now){
			int lst_=lst[now],lst_1=lst1[now];
			edge[lst_1].w--,edge[lst_1^1].w++;
			now=lst_;
		}
	}
	write1(n*m-include13),write2(include13_fAKe);
	return 0;
}//重振绵中荣光我辈义不容辞，重振四川荣光我辈义不容辞！ 
```

## 后记

~~作者语文很差，读不下去的就别读了。~~

$2021$ 年第一次看的题，$2025$ 年听同学讲，$2026$ 年才真正解决。

五年以来，多少时间已经从我手中流过。岁月流年之间，我浪费了多少的时间，荒废了多少的能力。

还有最后一年了。会赢吗？

过去的 $2025$ 年，我的 NOIP 只有 $95+28+8+0=131$，文化课也没跟上班级的节奏。

我还是自己口中的传奇吗？

多少女孩曾经和我交往过的，如今我们却在天南海北。到底谁是飞鸟呢？谁是蝉呢？

我也将在不远的未来，离开 OI 的世界。

> 飞鸟 和蝉 不属于同一片天空
>
> 但是 谢谢你
>
> 曾经 给了我 最纯粹的心动
>
> （任然《飞鸟和蝉》MV 结尾）

这就是 OI 给我最纯粹的心动吗？

《飞鸟和蝉》前奏的那种感觉，我再也回不去了。

我在网络流上还能取得多大的进步呢？

如果用《无人之岛》为名来出一个 OI 题，该怎样出呢？
