2026.9.28：修正了一些格式问题并优化排版，希望管理员能再次通过。

一道水蓝（~~话说它为什么没有降青~~），必须发题解纪念一下。

## 题意简述
本题可以对若干个点执行题目给定的操作：选取 $k$（$k\in\{3,4,6\}$）个点，将这 $k$ 个点构成的完全图中所有边**取反**（存在则删除，不存在则添加）。
给定一张无向简单图，你需要输出一系列操作，把整张图删为空图，同时操作总代价需要满足题目限制。

下文记：
- $\text{K3}(a,b,c)$：对 $a,b,c$ 三个点执行一次三元操作；
- $\text{K4}(a,b,c,d)$：对 $a,b,c,d$ 四个点执行一次四元操作；
- $\text{K6}(a,b,c,d,e,f)$：对 $a,b,c,d,e,f$ 六个点执行一次六元操作；
- $\text{K2}(u,v)$：封装好的删除单条边 $(u,v)$ 的操作函数。

## Step 1：转化为菊花图
我们首先可以把原图转化为以 $1$ 号点为中心的菊花图。
对于每一条边 $(u, v)$，若两端都不是 $1$ 号节点，我们选择节点 $(1, u, v)$ 执行一次 $\text{K3}$ 操作。通过该操作，就可以把原图转化为菊花图。

用数组 $f$ 标记 $1$ 号节点到其它节点之间是否存在边。遍历完所有边之后，把所有与 $1$ 号点相连的节点存入数组 $q$，$cnt$ 记录该数组长度。

上代码：
```cpp
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		if(u!=1&&v!=1){
			K3(1,u,v);//对3个节点进行一次操作的函数，里面自己实现 
			f[u]=!f[u];//用f数组标记1号节点到别的节点是否有边 
			f[v]=!f[v];	
		}
		else if(u==1&&v!=1)f[v]=!f[v];
		else if(v==1&&u!=1)f[u]=!f[u];
	}
	for(int i=1;i<=n;i++){
		if(f[i])q[++cnt]=i;//用q数组存储与1号节点有边的节点 
	}
```

## Step 2：批量消除中心边（每 $3$ 个一组）

得到菊花图之后，我们每次选取与 $1$ 号节点相连的 $3$ 个节点 $u$、$v$、$w$。

每个点都有一条连向 $1$ 号节点的边。我们先执行 $\text{K4}(1, u, v, w)$，再执行 $\text{K3}(u, v, w)$，就可以一次性消去这 $3$ 条从中心点出发的边。

上代码：
```cpp
	for(int i=1;i<=cnt;i+=3){
		if(i+2>cnt)break;//如果不足3个点就跳出 
		K4(1,q[i],q[i+1],q[i+2]);//对4个点操作的函数 
		K3(q[i],q[i+1],q[i+2]);//对3个点操作的函数
	}
```
## Step 3：单条边删除操作 $\text{K2}$ 的实现

在处理剩余边之前，先给出删除单条边 $(u, v)$ 的通用方法。（~~实际上可以从样例二中看出~~）

设需要删除的边为 $(u, v)$，我们另外选出 $4$ 个不同于 $(u,v)$ 的辅助节点 $(w,x,y,z)$。

操作顺序：

执行 $\text{K6}(u,v,w,x,y,z)$；

执行 $\text{K4}(w,x,y,z)$；

依次执行 $\text{K3}(u,v,w),\text{K3}(u,v,x),\text{K3}(u,v,y),\text{K3}(u,v,z)$。

经过以上操作，就可以恰好消去边 $(u, v)$。

代码（封装为函数）：

```cpp
	void K2(int k1,int k2){
		int k3[4];
		for(int i=0,j=1;i<4;i++,j++){//寻找4个合适的辅助节点
			while(j==k1||j==k2)j++;
			k3[i]=j;
		}
		K6(k1,k2,k3[0],k3[1],k3[2],k3[3]);
		K4(k3[0],k3[1],k3[2],k3[3]);
		K3(k1,k2,k3[0]);
		K3(k1,k2,k3[1]);
		K3(k1,k2,k3[2]);
		K3(k1,k2,k3[3]);
	}
```
## Step 4：处理模 $3$ 剩余情况

经过 Step2 批量处理后，与 $1$ 号节点相连的节点数量会剩下 $0/1/2$ 三种情况。$0$ 直接结束，剩下 $1$ 或 $2$ 个节点需要分类处理。

第一类：剩余两个节点。设剩下两个节点编号为 $u$、$v$。先执行 $\text{K3}(1, u, v)$，此时图中仅剩下边 $(u, v)$，直接调用 $\text{K2}(u, v)$ 将这条边删除。

第二类：剩余一个节点。直接调用 $\text{K2}$ 删除 $1$ 号点与该点之间的这条边即可。

对应代码：
```cpp
	if(cnt%3==2){//对应第一类 
		K3(q[cnt-1],q[cnt],1);
		K2(q[cnt-1],q[cnt]);
	}
	else if(cnt%3==1){//对应第二类 
		K2(q[cnt],1);
	}
```
::::info[完整代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,m,ans[N*30][7],tot,f[N],q[N],cnt;
void K3(int k1,int k2,int k3){
	ans[++tot][0]=3;
	ans[tot][1]=k1;
	ans[tot][2]=k2;
	ans[tot][3]=k3;
}
void K4(int k1,int k2,int k3,int k4){
	ans[++tot][0]=4;
	ans[tot][1]=k1;
	ans[tot][2]=k2;
	ans[tot][3]=k3;
	ans[tot][4]=k4;
}
void K6(int k1,int k2,int k3,int k4,int k5,int k6){
	ans[++tot][0]=6;
	ans[tot][1]=k1;
	ans[tot][2]=k2;
	ans[tot][3]=k3;
	ans[tot][4]=k4;
	ans[tot][5]=k5;
	ans[tot][6]=k6;
}
void K2(int k1,int k2){
	int k3[4];
	for(int i=0,j=1;i<4;i++,j++){
		while(j==k1||j==k2)j++;
		k3[i]=j;
	}
	K6(k1,k2,k3[0],k3[1],k3[2],k3[3]);
	K4(k3[0],k3[1],k3[2],k3[3]);
	K3(k1,k2,k3[0]);
	K3(k1,k2,k3[1]);
	K3(k1,k2,k3[2]);
	K3(k1,k2,k3[3]);
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		if(u!=1&&v!=1){
			K3(1,u,v);
			f[u]=!f[u];
			f[v]=!f[v];	
		}
		else if(u==1&&v!=1)f[v]=!f[v];
		else if(v==1&&u!=1)f[u]=!f[u];
	}
	for(int i=1;i<=n;i++){
		if(f[i])q[++cnt]=i;
	}
	for(int i=1;i<=cnt;i+=3){
		if(i+2>cnt)break; 
		K4(1,q[i],q[i+1],q[i+2]);
		K3(q[i],q[i+1],q[i+2]);
	}
	if(cnt%3==2){
		K3(q[cnt-1],q[cnt],1);
		K2(q[cnt-1],q[cnt]);
	}
	else if(cnt%3==1){
		K2(q[cnt],1);
	}
	cout<<tot<<endl;
	for(int i=1;i<=tot;i++){
		for(int j=0;j<=ans[i][0];j++){
			cout<<ans[i][j]<<" ";		
		}
		cout<<endl;
	}
	return 0;
}
```
::::

## 操作代价证明

第一步最坏情况每条边都对应一次操作，代价为 $9m$。

第二步最坏代价 $\left\lfloor \dfrac{25}{3} n \right\rfloor$。

第三步及第四步最坏代价为 $97$。

总代价：$9m+\left\lfloor \dfrac{25}{3} n \right\rfloor + 97$。

该上界可以满足本题的操作限制，可以通过全部测试点。

::::info[AI使用声明]
本文使用了豆包进行适当润色，并保证作者的贡献大于AI。
::::
