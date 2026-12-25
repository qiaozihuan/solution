## 上下界网络流

这种网络流不仅有最高流量，还有最低流量限制，也就是边的流量满足 $l(u,v)\le flow(u,v)\le r(u,v)$。
## 无源汇上下界可行流
设 $H(u\to v)$ 表示有 $u\to v$ 这条边。

其实就是：请设计边权，满足下列条件：
1. $l(u,v)\le w(u,v)\le r(u,v)$。
2. $\forall u\in V,\sum\limits_{\{x\in V|H(x\to u)\}}w(x,u)=\sum\limits_{\{x\in V|H(u\to x)\}}w(u,x)$。

我们建立下界网络 $G_{\text{low}}$。

我们从[阴阳](https://cn.puzzle-yin-yang.com/)中联想到可以用**调整大法**。直接假设现在网络已经流了下界的流量 $l(u,v)$。

现在，这个流函数 $f(u)=\sum\limits_{\{x\in V|H(x\to u)\}}w(x,u)-\sum\limits_{\{x\in V|H(u\to x)\}}w(u,x)$ 不一定为 $0$，开始在 $G_{\text{low}}$ 调整。

- 如果 $f(u)=0$，不用调整。
- 如果 $f(u)<0$，将超级源点 $s$ 和 $u$ 连接边 $|f(u)|$，表示提供流。
- 如果 $f(u)>0$，将 $u$ 和超级汇点 $t$ 连接边 $|f(u)|$，表示提供流。
- 跑最大流，如果 $s$ 连接的所有边全部流满了，那么说明有解，每一条边的流量是 $l_i+use_i$，也就是下界与 $G_{\text{low}}$ 最大流流过的流量之和。
```cpp
for(int i=1;i<=m;i++){
    cout<<R[i]-ed[i<<1].w<<endl;//就是L[i]+ed[i<<1|1].w
}
```
上面的代码中，`ed[i<<1].w` 就是剩下的流量，`ed[i<<1|1].w` 就是流过的流量，反正怎么写都是一样的。
:::info[为什么不用判断和 $t$ 连接的边是否流满]{open}
流量守恒，这样多余了，没有必要。
:::
:::info[为什么要跑最大流]{open}
我们的目的是尽可能让网络平衡，所以要让最大流来流满新建的差值边。
:::
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1205,M=25005,inf=2147483647;
int n,m,s,t;
int lvl[N];//层数
struct edge{
	int u,v,w;
	int nxt;
}ed[M*2];
int head[N],cur[N],cnt=2,infl[N],outfl[N],R[M];
void adde(int u,int v,int w){
	ed[cnt].u=u;
	ed[cnt].v=v;
	ed[cnt].w=w; 
	ed[cnt].nxt=head[u];
	head[u]=cnt;
	cnt++; 
}
bool bfs(){
	queue<int> q;
	for(int i=0;i<=n+1;i++)lvl[i]=-1;
	lvl[s]=0;
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=ed[i].nxt){
			if(lvl[ed[i].v]==-1&&ed[i].w>0){
				lvl[ed[i].v]=lvl[u]+1;  
				q.push(ed[i].v);
				if(ed[i].v==t)return 1;
			}
		}
	}
	return(lvl[t]!=-1);
}
int dfs(int u,int cap){//cap:容量
	int flow=0;//跑过的流
    if(u==t)return cap;
    for(int i=cur[u];i&&cap;i=ed[i].nxt){
		cur[u]=i;
        int v=ed[i].v,w=ed[i].w;
        if(w&&lvl[v]==lvl[u]+1){
            int use=dfs(v,min(cap,w));
            if(use==0)lvl[v]=-1;
            if(use>0){
                ed[i].w-=use;
                ed[i^1].w+=use;
                cap-=use;
                flow+=use;
            }
        }
    }
    return flow;
}
int dinic(){
	int ans=0;
	while(bfs()){
        cerr<<"ok";
		memcpy(cur,head,sizeof(head));
		ans+=dfs(s,inf);
	}
	return ans;
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int u,v,l,r;
		cin>>u>>v>>l>>r;
		adde(u,v,r-l);
		adde(v,u,0);
        outfl[u]+=l;
        infl[v]+=l;
        R[i]=r;
	}
    s=0,t=n+1;
    bool pd=1;
    for(int i=1;i<=n;i++){
        if(infl[i]>outfl[i]){//连接s->i
            adde(s,i,infl[i]-outfl[i]);
            adde(i,s,0);
        }
        else if(infl[i]<outfl[i]){
            adde(i,t,outfl[i]-infl[i]);
            adde(t,i,0);
        }
    }
	int ans=dinic();
    for(int i=head[s];i&&pd;i=ed[i].nxt){
        if(ed[i].w)pd=0;
    }
    if(pd){
        cout<<"Yes\n";
        for(int i=1;i<=m;i++){
            cout<<R[i]-ed[i<<1].w<<endl;
        }
    }
    else cout<<"No";
	return 0;
}
```
## 有源汇上下界可行流

我们仍然遵循无源汇上下界可行流的做法，将**真实汇点 $T$ 与真实源点 $S$ 连接一条上界为 $\infty$，下界为 $0$ 的引流边**，将 $T$ 的流量引到 $S$。

引流边的流量就是可行流大小，因为这对应着 $T$ 的流出。
:::info[为什么要引流]{open}
比较无源汇，这里要求变了。

设 $V'=V\setminus\{S,T\}$。
1. $l(u,v)\le w(u,v)\le r(u,v)$。
2. $\forall u\in V',\sum\limits_{\{x\in V|H(x\to u)\}}w(x,u)=\sum\limits_{\{x\in V|H(u\to x)\}}w(u,x)$。
3. $\sum\limits_{\{x\in V|H(x\to T)\}}w(x,T)=\sum\limits_{\{x\in V|H(S\to x)\}}w(S,x)$

说人话就是：$S$ 点有净流出，$T$ 点有净流入，且这两个相等。

我们要把这个网络变得循环，连一条边即可。
:::
## 有源汇上下界最大流
跑完可行流之后，删掉新建的 $T\to S$ 的边，跑最大流。
:::info[为什么并不是直接在增量网络上跑最大流，而是在跑完可行流后的残量网络上再去跑最大流。]{open}
我们还是使用调整的方式思考，对于这个可行流，我们直接在这个网络上增广，才能保证至少可行。
:::
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1205,M=25005,inf=2147483647;
int n,m,s,t,S,T;
int lvl[N];//层数
struct edge{
	int u,v,w;
	int nxt;
}ed[M*2];
int head[N],cur[N],cnt=2,infl[N],outfl[N],R[M];
void adde(int u,int v,int w){
	ed[cnt].u=u;
	ed[cnt].v=v;
	ed[cnt].w=w; 
	ed[cnt].nxt=head[u];
	head[u]=cnt;
	cnt++; 
}
bool bfs(){
	queue<int> q;
	for(int i=0;i<=n+1;i++)lvl[i]=-1;
	lvl[s]=0;
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=ed[i].nxt){
			if(lvl[ed[i].v]==-1&&ed[i].w>0){
				lvl[ed[i].v]=lvl[u]+1;  
				q.push(ed[i].v);
				if(ed[i].v==t)return 1;
			}
		}
	}
	return(lvl[t]!=-1);
}
int dfs(int u,int cap){//cap:容量
	int flow=0;//跑过的流
    if(u==t)return cap;
    for(int i=cur[u];i&&cap;i=ed[i].nxt){
		cur[u]=i;
        int v=ed[i].v,w=ed[i].w;
        if(w&&lvl[v]==lvl[u]+1){
            int use=dfs(v,min(cap,w));
            if(use==0)lvl[v]=-1;
            if(use>0){
                ed[i].w-=use;
                ed[i^1].w+=use;
                cap-=use;
                flow+=use;
            }
        }
    }
    return flow;
}
int dinic(){
	int ans=0;
	while(bfs()){
        cerr<<"ok";
		memcpy(cur,head,sizeof(head));
		ans+=dfs(s,inf);
	}
	return ans;
}
signed main(){
	cin>>n>>m>>S>>T;
	for(int i=1;i<=m;i++){
		int u,v,l,r;
		cin>>u>>v>>l>>r;
		adde(u,v,r-l);
		adde(v,u,0);
        outfl[u]+=l;
        infl[v]+=l;
        R[i]=r;
	}
    s=0,t=n+1;
    bool pd=1;
    for(int i=1;i<=n;i++){
        if(infl[i]>outfl[i]){//连接s->i
            adde(s,i,infl[i]-outfl[i]);
            adde(i,s,0);
        }
        else if(infl[i]<outfl[i]){
            adde(i,t,outfl[i]-infl[i]);
            adde(t,i,0);
        }
    }
	adde(T,S,inf);
	int sp=cnt;
	adde(S,T,0);
	dinic();
    for(int i=head[s];i&&pd;i=ed[i].nxt){
        if(ed[i].w)pd=0;
    }
	int able=ed[sp].w;//可行流
    if(!pd){
        cout<<"N";
		return 0;
    }
    ed[sp].w=ed[sp^1].w=0;//删边
	s=S,t=T;
	cout<<able+dinic();
	return 0;
}
```
## 有源汇上下界最小流
我们还是使用调整的方式思考，对于这个可行流，我们直接在这个网络上**退流**，才能保证至少可行。

**因为是退流，所以要反着跑**，从 $T$ 到 $S$。

最后答案就是可行流减去退的流（反着的最大流）。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1205,M=25005,inf=2147483647;
int n,m,s,t,S,T;
int lvl[N];//层数
struct edge{
	int u,v,w;
	int nxt;
}ed[M*2];
int head[N],cur[N],cnt=2,infl[N],outfl[N],R[M];
void adde(int u,int v,int w){
	ed[cnt].u=u;
	ed[cnt].v=v;
	ed[cnt].w=w; 
	ed[cnt].nxt=head[u];
	head[u]=cnt;
	cnt++; 
}
bool bfs(){
	queue<int> q;
	for(int i=0;i<=n+1;i++)lvl[i]=-1;
	lvl[s]=0;
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=ed[i].nxt){
			if(lvl[ed[i].v]==-1&&ed[i].w>0){
				lvl[ed[i].v]=lvl[u]+1;  
				q.push(ed[i].v);
				if(ed[i].v==t)return 1;
			}
		}
	}
	return(lvl[t]!=-1);
}
int dfs(int u,int cap){//cap:容量
	int flow=0;//跑过的流
    if(u==t)return cap;
    for(int i=cur[u];i&&cap;i=ed[i].nxt){
		cur[u]=i;
        int v=ed[i].v,w=ed[i].w;
        if(w&&lvl[v]==lvl[u]+1){
            int use=dfs(v,min(cap,w));
            if(use==0)lvl[v]=-1;
            if(use>0){
                ed[i].w-=use;
                ed[i^1].w+=use;
                cap-=use;
                flow+=use;
            }
        }
    }
    return flow;
}
int dinic(){
	int ans=0;
	while(bfs()){
        cerr<<"ok";
		memcpy(cur,head,sizeof(head));
		ans+=dfs(s,inf);
	}
	return ans;
}
signed main(){
	cin>>n>>m>>S>>T;
	for(int i=1;i<=m;i++){
		int u,v,l,r;
		cin>>u>>v>>l>>r;
		adde(u,v,r-l);
		adde(v,u,0);
        outfl[u]+=l;
        infl[v]+=l;
        R[i]=r;
	}
    s=0,t=n+1;
    bool pd=1;
    for(int i=1;i<=n;i++){
        if(infl[i]>outfl[i]){//连接s->i
            adde(s,i,infl[i]-outfl[i]);
            adde(i,s,0);
        }
        else if(infl[i]<outfl[i]){
            adde(i,t,outfl[i]-infl[i]);
            adde(t,i,0);
        }
    }
	adde(T,S,inf);
	int sp=cnt;
	adde(S,T,0);
	dinic();
    for(int i=head[s];i&&pd;i=ed[i].nxt){
        if(ed[i].w)pd=0;
    }
	int able=ed[sp].w;//可行流
    if(!pd){
        cout<<"N";
		return 0;
    }
    ed[sp].w=ed[sp^1].w=0;//删边
	s=T,t=S;
	cout<<able-dinic();
	return 0;
}
```
