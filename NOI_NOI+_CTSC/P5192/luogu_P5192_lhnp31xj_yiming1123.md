### 闲话&&提醒
你怎么不是板题了？

永远怀念原上下界网络流模板同志。

本题解的讲解过程及其抽象，如有学习上下界网络流的需求，请理性看待。
## 题目大意
你需要给 $m$ 位少女拍照，一共拍 $n$ 天。对于第 $i$ 天，你要给 $C_i$ 位少女拍区间 $[L,R]$ 张照片，但那天你一共只能拍 $D_i$ 张。$n$ 天后，对于第 $x$ 位少女的照片数至少为 $G_x$。试问是否有满足上述条件的最大照片数，无解输出 ``-1``。

## 前置知识
- 网络最大流。（可以看看[这篇题解](https://www.luogu.com.cn/article/ei4nw9cm)）

## 上下界网络流
其本质就是给流量网络在设置流量上界的同时又设置了下界。因而，网络最大流其实就可以看做**下界为 0** 的上下界网络流。显然，上下界网络流既要满足**流量平衡**，也要满足可行流在 $[L,R]$ 中。

## 无源汇上下界可行流
在跑网络流算法时是不保证满足下界的。一个比较自然的想法是将容量设置为**流量上界** $-$ **流量下界**，保证其满足下界。但此时问题又来了，这可能会出现原本**不可能被满足的下界而被满足的情况**，导致**流量不平衡**，所以直接这样操作是不行的。重新定义 $f(u,v)$ 表示在流量下界的基础上**多出的流量**。**假设**原图**流量平衡**，记在新图中流入一个点的流量为 $c_{in}$、流出的流量为 $c_{out}$，此时，$c_{in}$ 和 $c_{out}$ 的大小关系未知。因为原图流量平衡，为了**满足原图的上下界约束**和新图的流量平衡，若 $c_{in}>c_{out}$，我们就连一条源点到该点容量为 $c_{in}-c_{out}$ 的边；若 $c_{in}<c_{out}$，我们就连一条该点到汇点容量为 $c_{out}-c_{in}$ 的边，感性的理解就是源汇点帮 $c_{in}$ 和 $c_{out}$ 在新图上流量平衡。然后在这张图上跑最大流，只要从源点流出的边**满流**（指用 $c_{in}$、$c_{out}$ 连的边），那就存在一种可行解。否则，因为我们是在**假设**原图流量平衡，满足每一个点下界的基础上进行，那不满流则说明流量不平衡，与假设矛盾，故无解。

## 有源汇上下界可行流
那有了源汇点怎么办？往无源汇考虑~~不然我大费周章介绍这个干嘛~~。但无源汇每一个点都流量平衡而有源汇的源汇点不满足流量平衡怎么办？那就让它满足流量平衡。可以在源汇点间连一条 $T\to S$ 的上界为 $\infin$ 的边，形象的认为我们把 DAG 变成一个巨大的环，那么就可以认为源汇点也满足流量平衡，将其转换为了无源汇上下界可行流问题。

## 有源汇上下界最大流
有源汇可行流只是求出了一组可行解，我们只是让原图流量平衡（使用 $c_{in}$、$c_{out}$ 连的边满流）但还不是最优解，在此时的残量网络上还可能有多的流量可以用，那么删掉 $T\to S$ 的上界为 $\infin$ 的边，重新满足有源汇的特点，再跑一次 dinic 即为答案。

## 本题思路
读完题需要理一下，发现有两种类型的点：少女和天数。我们分别把它们像二分图一样分成两列，对于少女和天数的边就可以轻松解决了。然后针对每天的拍照上限，建立一个源点向每一天连边，使满足天数限制；针对少女，同样建立一个汇点并连边，使满足少女限制。然后我们发现这是有源汇上下界网络流问题，套用上述过程解决。

## Code
```cpp
#include <iostream>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <queue>
using namespace std;
#define lint long long
#define line inline
#define int long long

line lint read(){
	lint x=0;int f=1;char c=getchar();
	while(c<'0' or c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0' and c<='9'){x=(x<<3)+(x<<1)+(c^48);c=getchar();}
	return x*f;
}

const int N=3e4+5,M=2e5+5,INF=0x3f3f3f3f;
int n,m,G,C,D,gir,L,R,st,ed,S,E,A[N],ans;

struct edge{
	int to,net;
	int fail;
}e[M];

int head[N],hcnt=1;

line void add(int u,int v,int hif,int lof){
	e[++hcnt].to=v,e[hcnt].fail=hif-lof;
	e[hcnt].net=head[u],head[u]=hcnt;
	
	e[++hcnt].to=u,e[hcnt].fail=0;
	e[hcnt].net=head[v],head[v]=hcnt;
	return ;
}

int dep[N];

line bool bfs(){
	memset(dep,0,sizeof(dep));
	queue <int> q;
	dep[S]=1;
	q.push(S);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=e[i].net){
			int v=e[i].to;
			if(!dep[v] and e[i].fail){
				dep[v]=dep[u]+1;
				q.push(v);
				if(v==E) return true;
			}
		}
	}
	return false;
}

int cur[N];

line int dfs(int u,int mf){
	if(u==E) return mf;
	int res=0;
	for(int &i=cur[u];i;i=e[i].net){
		int v=e[i].to;
		if(dep[v]==dep[u]+1 and e[i].fail){
			int f=dfs(v,min(mf,e[i].fail));
			e[i].fail-=f,e[i^1].fail+=f;
			res+=f,mf-=f;
			if(!mf) break;
		}
	}
	if(!res) dep[u]=0;
	return res;
}

line int dinic(){
	int res=0;
	while(bfs()){
		memcpy(cur,head,sizeof(head));
		res+=dfs(S,INF);
	}
	return res;
}

line void init(){
	memset(A,0,sizeof(A));
	memset(head,0,sizeof(head));
	return hcnt=1,void();
}

signed main(){
//	freopen("P5192_1.in","r",stdin);
//	freopen("check.ans","w",stdout);
	
	while(cin>>n){
		m=read();
		st=n+m+1,ed=st+1;
		S=ed+1,E=S+1;
		init();
		for(int i=1;i<=m;++i){
			G=read();
			add(i+n,ed,INF,G);
			A[i+n]-=G,A[ed]+=G;
		}
		for(int i=1;i<=n;++i){
			C=read(),D=read();
			add(st,i,D,0);
			for(int j=1;j<=C;++j){
				gir=read()+1,L=read(),R=read();
				add(i,gir+n,R,L);
				A[i]-=L,A[gir+n]+=L;
			}
		}
		int tot=0;
		for(int i=1;i<=ed;++i){
			if(A[i]>0){
				tot+=A[i];
				add(S,i,A[i],0);
			}
			if(A[i]<0){
				add(i,E,-A[i],0);
			}
		}
		add(ed,st,INF,0);
		if(dinic()!=tot) puts("-1\n");
		else{
			ans=e[hcnt].fail;
			e[hcnt].fail=e[hcnt-1].fail=0;
			S=st,E=ed;
			printf("%lld\n\n",ans+dinic());
		}
	}
	return 0;
}
```
