前置知识：[P4174 [NOI2006] 最大获利](https://www.luogu.com.cn/problem/P4174)，以及他的双倍经验 [SP1476 PROFIT](https://www.luogu.com.cn/problem/SP1476)。

可以参考我的[题解](https://www.luogu.com.cn/article/dalqdw84)。

:::info[题解]
1.30 修改了一处笔误，重新提交审核。

***

双倍经验：[P4174 [NOI2006] 最大获利](https://www.luogu.com.cn/problem/P4174)。

这道题其实和 [P2762 太空飞行计划问题](https://www.luogu.com.cn/problem/P2762) 差不多。

这种东西有一个专有名词：最大权闭合子图。我们**使用最小割来进行选择决策**。

首先我们来看题目。每个用户依赖 $A_i,B_i$，然后可以获得 $C_i$ 的价格。

还是超源超汇，将 $s$ 与服务站连接，容量为 $p_i$，将顾客与 $t$ 连接，将顾客和需要的服务站连接，容量为 $c_i$。中间再进行连接，将  容量为 $\infty$。

这里其实是把容量看成权值进行决策。

考虑证明答案最优。

设选出来的人集合为 $P$，选出来的服务站集合为 $Q$

$ans=\sum\limits_{i\in P}p_i-\sum\limits_{j\in Q}c_j=\sum p-\sum\limits_{i\notin P}p_i-\sum\limits_{j\in Q}c_j$。

![](https://cdn.luogu.com.cn/upload/image_hosting/dbxsecn9.png)

可以参考上面的图片，红色是割。

可以看到 $\sum\limits_{i\notin P}p_i+\sum\limits_{j\in Q}c_j$ 就是最小割容量 $Cut(G)$。（绿色，橙色部分）

所以 $ans=\sum p-Cut(G)$，最小化割即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
int m,n;
const int maxn=800001,inf=INT_MAX;
int lvl[maxn],tot=2,head[maxn],cur[maxn],s,t;
struct edge{
	int u,v,w,nxt;
}ed[maxn];
void adde(int u,int v,int w){
	ed[tot]={u,v,w,head[u]};
	head[u]=tot;
	tot++;
}
bool bfs(){
	queue<int> q;
	for(int i=0;i<maxn;i++)lvl[i]=-1;
	lvl[s]=0;
	q.push(s);
	while(q.size()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=ed[i].nxt){
			int v=ed[i].v,flow=ed[i].w;
			if(lvl[v]==-1&&flow){
				lvl[v]=lvl[u]+1;
				q.push(v);
			}
		}
	}
	return lvl[t]!=-1;
}
int dfs(int u,int cap){
	if(u==t)return cap;
	int flow=0;
	for(int i=cur[u];i&&cap;i=ed[i].nxt){
		cur[u]=i;
		int v=ed[i].v,fl=ed[i].w;
		if(lvl[v]==lvl[u]+1){
			int use=dfs(v,min(cap,fl));
			if(use>0){
				cap-=use;
				flow+=use;
				ed[i].w-=use;
				ed[i^1].w+=use;
			}
		}
	}
	return flow;
}
void dinic(){
	while(bfs()){
		memcpy(cur,head,sizeof(head));
		int tmp=dfs(s,inf);
	}
}
int E[maxn],I[maxn];
signed main(){
	//有m个实验，每个实验只可以进行一次，但会获得相应的奖金。
	//有n个仪器，每个实验都需要一定的仪器，每个仪器可以运用于多个实验，但需要一定的价值。
	//问奖金与代价的差的最大值是多少？
	ios::sync_with_stdio(0);cin.tie(0);
	int T;
	cin>>T;
	while(T--){
		cin>>n>>m;
		string str;
		s=0,t=n+m+1;
        tot=2;
        memset(head,0,sizeof(head));
        for(int i=0;i<maxn;i++)ed[i]={0,0,0,0};
        memset(E,0,sizeof(E));
        memset(I,0,sizeof(I));
		for(int i=1;i<=n;i++){
			int p;
			cin>>p;
			adde(i+m,t,p);
			adde(t,i+m,0);
			I[i+m]=p;
		}
		for(int i=1;i<=m;i++){
			int idA,idB,p;
			cin>>idA>>idB;
			adde(i,idA+m,inf);
			adde(idA+m,i,0);
			adde(i,idB+m,inf);
			adde(idB+m,i,0);
			cin>>p;//p 为赞助商同意支付该实验的费用 
			E[i]=p;
			adde(s,i,p);
			adde(i,s,0);
		}
		//最小割选择点
		dinic();
		int g=0,k=0;
		for(int i=head[s];i;i=ed[i].nxt){
			if(lvl[ed[i].v]!=-1){
				g+=E[ed[i].v];
			}
		}
		for(int i=head[t];i;i=ed[i].nxt){
			if(lvl[ed[i].v]!=-1){
				k+=I[ed[i].v];
			}
		}
		cout<<g-k<<endl;
	}
	return 0;
}

```
:::

这道题新增了租借功能，可以对于单个工作，租借机器。

怎么处理呢？

考虑在之前的建模上进行修改，将工作与机器之间的连边的边权从 $\infty$ 改为 $b_{ij}$。

为什么这样是对的？

想一下之前为什么要设为 $\infty$：是为了让最小割无法选择这条边割掉，来保证**选了某一个工作就必须选择所有对应的机器**。

但现在不是了。选择了某一个工作，不一定要选择所有对应的机器，还可以花钱 $b_{ij}$ 租机器。

~~不要在意注释。~~

```cpp
#include<bits/stdc++.h>
using namespace std;
int m,n;
const int maxn=3000001,inf=INT_MAX;
int lvl[maxn],tot=2,head[maxn],cur[maxn],s,t;
struct edge{
    int u,v,w,nxt;
}ed[maxn];
void adde(int u,int v,int w){
    ed[tot]={u,v,w,head[u]};
    head[u]=tot;
    tot++;
}
bool bfs(){
    queue<int> q;
    for(int i=0;i<maxn;i++)lvl[i]=-1;
    lvl[s]=0;
    q.push(s);
    while(q.size()){
        int u=q.front();
        q.pop();
        for(int i=head[u];i;i=ed[i].nxt){
            int v=ed[i].v,flow=ed[i].w;
            if(lvl[v]==-1&&flow){
                lvl[v]=lvl[u]+1;
                q.push(v);
            }
        }
    }
    return lvl[t]!=-1;
}
int dfs(int u,int cap){
    if(u==t)return cap;
    int flow=0;
    for(int i=cur[u];i&&cap;i=ed[i].nxt){
        cur[u]=i;
        int v=ed[i].v,fl=ed[i].w;
        if(lvl[v]==lvl[u]+1){
            int use=dfs(v,min(cap,fl));
            if(use>0){
                cap-=use;
                flow+=use;
                ed[i].w-=use;
                ed[i^1].w+=use;
            }
        }
    }
    return flow;
}
int dinic(){
    int ans=0;
    while(bfs()){
        memcpy(cur,head,sizeof(head));
        ans+=dfs(s,inf);
    }
    return ans;
}
int E[maxn],I[maxn];
signed main(){
    //有m个实验，每个实验只可以进行一次，但会获得相应的奖金。
    //有n个仪器，每个实验都需要一定的仪器，每个仪器可以运用于多个实验，但需要一定的价值。
    //问奖金与代价的差的最大值是多少？
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>n>>m;
    long long sum=0;
    s=0,t=n+m+1;
    for(int i=1;i<=n;i++){
        int x,p;
        cin>>x>>p;
        sum+=x;
        adde(s,i,x);
        adde(i,s,0);
        for(int j=1;j<=p;j++){
            int a,b;
            cin>>a>>b;
            adde(i,a+n,b);
            adde(a+n,i,0);
        }
    }
    for(int i=1;i<=m;i++){
        int y;
        cin>>y;
        adde(i+n,t,y);
        adde(t,i+n,0);
    }
    cout<<sum-dinic();
    return 0;
}


```
