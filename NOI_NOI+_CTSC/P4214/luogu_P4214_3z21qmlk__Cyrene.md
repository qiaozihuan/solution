# 形式化题意
给定一张图，求图中每一对满足 $a < b$ 的点的最大流之和。

# 解法
最小割树的板子。

前置芝士：最小割，最大流最小割定理。

首先注意到 $n$ 很小，但求最大流的次数很多，直接暴力 Dinic 跑求最大流是不可行的。又因为众所周知最大流 $=$ 最小割，于是显然使用最小割树。

最小割树是什么？

简单的说，最小割树是一棵带边权树，这棵树有一个重要的性质：对于原图中的任意两个节点 $u$ 和 $v$ ，原图中 **$u$ 和 $v$ 的最小割容量 $=$ 树上 $u$ 到 $v$ 的路径上的边权的最小值。**

至于为什么最小割可以被建成一颗树，感兴趣的读者可以自己推一下。

因此，根据我们对最小割树的定义，建立最小割树，只需要对 $n$ 个点之间求 $n-1$ 次最小割，然后在树上跑一遍 dfs 就能求出任意两点的最小割。最后 $O(n^2)$ 暴力扫一遍答案矩阵就能轻松求出最大流之和。

最小割树怎么求？

经过观察，题解区的大佬们大部分都使用的分治+最小割的方式求解。这里给出另一种做法： Gusfield 线性迭代法。这种做法的好处是不需要递归，具体操作如下：

先讲讲一些辅助操作：

1. 首先，你需要一份求**最大流**的模板代码（这里以 Dinic 为例，当然 EK 什么的也可以）。
```cpp
//network flow
inline bool haveflow(Edge edge){return edge.capacity>edge.flow;}
bool BFS(int source,int sink,int NumNode){
	fill(level,level+NumNode+1,-1);
	level[source]=0;
	queue<int> Queue;
	Queue.push(source);
	while(Queue.size()){
		int Current=Queue.front();Queue.pop();
		for (Edge &Next:graph[Current]){
			if(level[Next.destination]==-1&&haveflow(Next)){
				level[Next.destination]=level[Current]+1;
				Queue.push(Next.destination);
			}
		}
	}
	return level[sink]!=-1;
} 

int DFS(int Current,int sink,int Flow){
	if(Current==sink) return Flow;
	for (int &i=CurrentPoint[Current];i<graph[Current].size();i++){
		Edge &edge=graph[Current][i];
		if(haveflow(edge)&&level[edge.destination]==level[Current]+1){
			int pushed=DFS(edge.destination,sink,min(Flow,edge.capacity-edge.flow));
			if(pushed>0){
				edge.flow+=pushed;
				graph[edge.destination][edge.ReverseIndex].flow-=pushed;
				return pushed;
			}
		}
	}
	return 0;
}

int Dinic(int source,int sink,int NumNode){
	int maxflow=0,pushed;
	while(BFS(source,sink,NumNode)){
		fill(CurrentPoint,CurrentPoint+NumNode+1,0);
		while(pushed=DFS(source,sink,LLONG_MAX)) maxflow+=pushed;
	}
	return maxflow;
}
```
2. 由于我们需要跑 $n-1$ 次最大流，而每一次最大流求的是不同的点之间的最小割，因此，每一次 Dinic 的过程是相对独立的，所以我们需要将图备份，在每一次 Dinic 之前复原出原始图来。
```cpp
struct RAWEdge{
	int start,destination,weight;
};

vector<RAWEdge>RawEdge;
int NumNode;

void add_rawedge(int Start,int Destination,int Capacity){
	RawEdge.push_back({Start,Destination,Capacity});
}

void build(){
	for (int i=0;i<NumNode;i++) graph[i].clear();
	for (auto &edge:RawEdge){
		add_edge(edge.start,edge.destination,edge.weight);
		add_edge(edge.destination,edge.start,edge.weight);
	}
}

```
3. 不难发现，每一次 Dinic 后，图中有的点已经无法可达，我们将还有沿着剩余容量的边能走到的点称为**源点侧**，不能走到的点称为**汇点侧**。

由于汇点侧的点已经无法到达，所以建树的时候可能会影响最小割树的结构。我们只需要在残量网络上一遍BFS标记出所有源点侧的点，然后对这些点进行下一步操作。代码实现上和 Dinic 中的 BFS 找残量网络基本一样。
```cpp
bool Insource[N];

void Mark(int source){
	fill(Insource,Insource+NumNode+1,0);
	Insource[source]=1;
	queue<int> Queue;
	Queue.push(source);
	while(Queue.size()){
		int Current=Queue.front();Queue.pop();
		for (Edge &Next:graph[Current]){
			if(!Insource[Next.destination]&&haveflow(Next)){
				Insource[Next.destination]=1;
				Queue.push(Next.destination);
			}
		}
	}
}
```
有了这些，我们就来讲讲主体部分的代码：

1. 初始时，因为什么都没有，不妨直接假设节点 $1$ 为根节点，将所有点的 $Parent$ 设为 $1$ 。

2. 接下来，开始遍历每一个点 $i$ ：

3. 首先找出 $i$ 的父亲 $Parent[i]$ 。

4. 其次，重建一遍图并在图上跑一次$i$ 到 $Parent[i]$ 的Dinic 。

5. 然后，标记一遍源点侧的点，随后将所有大于 $i$ （还未遍历到）且父节点是 $Parent[i]$ 的点进行一次更新，这样做的原因很简单：由于这些点在之前的遍历中和 $Parent[i]$ 在同侧，现在经过一次遍历依旧和 $i$ 同在源点侧，因此和 $i$ 的连通关系肯定更紧密，所以最小割也应该更小。因此需要将它们的**父节点设为 $i$ 。** 

然而，如果只是这样，最后的结果还是无法满足最小割树的性质。那么接下来应该怎么做呢？这里就涉及到 Gusfield 核心的操作：**交换操作**。

直白地讲，交换操作就是，我们在遍历的过程中，根据这次割的信息，更新树的父子关系，让最终的树满足最小割树的性质。

那么当什么条件时需要更新呢？

我们考虑一下，假如现在有一个 点 $i$ ，它在最小割树上有一个父亲 $Parent[i]$ ，它的父亲还有一个父亲 $Parent[Parent[i]]$ 。

现在我们计算出了 $i$ 到它父亲的最小割。并且在计算完成后标记了一遍源点侧的点。

然而，我们发现，某一时刻，$i$ 和它父亲的父亲 $Parent[Parent[i]]$ 都还在源点侧，但夹在它们中间的 $Parent[i]$ 却跑到汇点侧了。也就是说，此时的 $Parent[i]$ 已经不可达了。

显然在这种情况下，如果不改变父子关系，树的性质肯定会被破坏。因此，当出现这种情况时，就需要进行交换操作了。

由于这种情况下，$i$ 和 $Parent[Parent[i]]$ 依旧可达，所以可以直接挂在一起。但 $Parent[i]$ 已经不可达，所以需要进行修改。具体来说：

6. 将 $Parent[i]$ 挂在 $i$ 的下方，做 **$i$ 的子节点**。

7. 将 $i$ 的父亲**直接设为 $Parent[Parent[i]]$** ，二者之间的边权不变。

8. 将 $i$ 和 $Parent[i]$ 的边权更新为这次求出的**最小割**。

可以发现，此时不管是 $i$ 向上统计最小割，还是向下统计其和 $Parent[i]$ 的最小割，都不会受到影响。也可以发现，当且仅当存在这一种情况的时候需要交换位置。

另外注意一点：当 $i$ 为根节点的时候，由于没有父亲，所以不需要更新。写代码的时候记得判一下。

由此，我们就完成了建树的所有操作。
```cpp
void Gomory_Hu(){
	for (int i=1;i<NumNode;i++) Parent[i]=1;
	Parent[1]=0;
	for (int i=2;i<NumNode;i++){
		int CurFather=Parent[i];
		build();
		int flow=Dinic(i,CurFather,NumNode);
		ParentCapacity[i]=flow;
		Mark(i);
		for (int j=i+1;j<NumNode;j++){
			if(Insource[j]&&Parent[j]==CurFather){
				Parent[j]=i;
			}
		}
		if(CurFather!=1&&Insource[Parent[CurFather]]){
			Parent[i]=Parent[CurFather];
			ParentCapacity[i]=ParentCapacity[CurFather];
			Parent[CurFather]=i;
			ParentCapacity[CurFather]=flow;
		}
	} 
}
```
建出树后，再dfs 统计一遍答案，大家应该都会，这里就不展开解释了。

最后，可以发现，整个算法的瓶颈主要在 $n-1$ 次最大流中，因此算法的时间复杂度为 $O(nT_{maxflow})$ ，其中 $T_{maxflow}$ 表示最大流算法的单次时间复杂度。

最后的最后，上完整代码。码风不好，还请见谅：
```cpp
#include<bits/stdc++.h>
#define LoveCyrene ios::sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr)
using namespace std;;
constexpr int N=3e3+91;
struct Edge{
	int destination;
	int capacity;
	int flow;
	int ReverseIndex;
};

vector<Edge> graph[N];
int level[N],CurrentPoint[N];
inline bool haveflow(Edge edge){return edge.capacity>edge.flow;}

void add_edge(int Start,int Destination,int Capacity){
	Edge forward={Destination,Capacity,0,(int)graph[Destination].size()};
	Edge backward={Start,0,0,(int)graph[Start].size()};
	graph[Start].push_back(forward);
	graph[Destination].push_back(backward);
}

bool BFS(int source,int sink,int NumNode){
	fill(level,level+NumNode+78,-1);
	level[source]=0;
	queue<int> Queue;
	Queue.push(source);
	while(Queue.size()){
		int Current=Queue.front();
		Queue.pop();
		for (Edge &Next:graph[Current]){
			if(haveflow(Next)&&level[Next.destination]==-1){
				level[Next.destination]=level[Current]+1;
				Queue.push(Next.destination);
				if(Next.destination==sink) return 1;
			}
		}
	}
	return 0;
}

int DFS(int Current,int sink,int Flow){
	if(Current==sink) return Flow;
	for (int &i=CurrentPoint[Current];i<(int)graph[Current].size();i++){
		Edge &edge=graph[Current][i];
		if(haveflow(edge)&&level[edge.destination]==level[Current]+1){
			int pushed=DFS(edge.destination,sink,min(Flow,edge.capacity-edge.flow));
			if(pushed>0){
				edge.flow+=pushed;
				graph[edge.destination][edge.ReverseIndex].flow-=pushed;
				return pushed;
			}
		}
	}
	return 0;
}

int Dinic(int source,int sink,int NumNode){
	int maxflow=0,pushed;
	while(BFS(source,sink,NumNode)){
		fill(CurrentPoint,CurrentPoint+NumNode+78,0);
		while(pushed=DFS(source,sink,INT_MAX)) maxflow+=pushed;
	}
	return maxflow;
}

//---------------------------------

struct RAWEdge{
	int start,destination,capacity;
};
vector<RAWEdge> RawEdge;
int NumNode,NumEdge;

void add_rawedge(int Start,int Destination,int Capacity){
	RawEdge.push_back({Start,Destination,Capacity});
}

void build(){
	for (int i=0;i<NumNode;i++) graph[i].clear();
	for (auto &edge:RawEdge){
		add_edge(edge.start,edge.destination,edge.capacity);
		add_edge(edge.destination,edge.start,edge.capacity);		
	}
}

int Parent[N];
int ParentCapacity[N];
bool Insource[N];

void Mark(int source){
	fill(Insource,Insource+NumNode+78,0);
	Insource[source]=1;
	queue<int> Queue;
	Queue.push(source);
	while(Queue.size()){
		int Current=Queue.front();Queue.pop();
		for (Edge &Next:graph[Current]){
			if(haveflow(Next)&&!Insource[Next.destination]){
				Insource[Next.destination]=1;
				Queue.push(Next.destination);
			}
		}
	}
}

void Gomory_Hu(){
	for (int i=1;i<NumNode;i++) Parent[i]=1;
	Parent[1]=0;
	for (int i=2;i<NumNode;i++){
		int CurFather=Parent[i];
		build();
		int flow=Dinic(i,Parent[i],NumNode);
		ParentCapacity[i]=flow;
		Mark(i);
		for (int j=i+1;j<NumNode;j++){
			if(Insource[j]&&Parent[j]==CurFather){
				Parent[j]=i;
			}
		}
		if(CurFather!=1&&Insource[Parent[CurFather]]){
			Parent[i]=Parent[CurFather];
			ParentCapacity[i]=ParentCapacity[CurFather];
			Parent[CurFather]=i;
			ParentCapacity[CurFather]=flow;
		}
	}
}

vector<pair<int,int>> tree[N];
int ans[N][N];

void FindAns(){
	for (int i=0;i<NumNode;i++) tree[i].clear();
	for (int i=2;i<NumNode;i++){
		int Destination=Parent[i],
		Capacity=ParentCapacity[i];
		tree[i].push_back({Destination,Capacity});
		tree[Destination].push_back({i,Capacity});
	}
	for (int s=1;s<NumNode;s++){
		function<void(int,int,int)> dfs=[&](int Current,int Father,int Min){
			ans[Current][s]=Min;
			for (auto Next:tree[Current]){
				int Destination=Next.first,
				Capacity=Next.second;
				if(Destination==Father) continue;
				dfs(Destination,Current,min(Min,Capacity));
			}
		};
		dfs(s,-1,INT_MAX);
		ans[s][s]=0;
	}
}

signed main(){
    LoveCyrene;
    cin>>NumNode>>NumEdge;
    ++NumNode;
    while(NumEdge--){
    	int Start,Destination;
    	cin>>Start>>Destination;
    	add_rawedge(Start,Destination,1);
	}
    
    Gomory_Hu();
    FindAns();
    
    int sum=0;
    for (int i=1;i<NumNode;i++){
    	for (int j=i+1;j<NumNode;j++){
    		sum+=ans[i][j];
		}
	}
    cout<<sum;
    return 0;
}

```
全剧终。
