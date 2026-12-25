### 前言

洛谷上的[汇总文章](https://www.luogu.com.cn/article/23gmj9j7)。

博客上的[文章](https://www.cnblogs.com/tangzirui1016/articles/19592581)。

如果说网络最大流的关键是**反悔**，那么上下界网络流的关键应该是**平衡**。

### Sub1：[无源汇上下界可行流](https://www.luogu.com.cn/problem/P14578)

注意这个可行流是一个循环流，说人话就是没有源点和汇点的，可以一直循环流下去的流，如下图。

我们先不妨对每个边都取到下界，就是先规定每条边 $i$ 先流一个 $l_i$ 流，这使得我们只需要再添加流量了，且每条边流量上限为 $r_i-l_i$，但是这显然会导致**流量不平衡**。

回想一下流量平衡是什么：进入的流量等于出去的流量。

可以边看下图边理解。其中边红色字迹是原来的边，绿色字迹是钦定的先达到下界，紫色的边就是我们在建图的时候每条边**还**可以流的流量。$d_i$ 表示点 $i$ 的入度减去出度，你可以理解为点 $i$ **剩余**的流量或**缺少**的流量。

关键点来了，如何才能使得原图流量平衡呢？

我们发现 $d_i>0$ 即有剩余流量的点他需要流出去 $d_i$ 流量，$d_i<0$ 的点需要流进来 $-d_i$ 的流量。

考虑建立一个超级源点 SS 和超级汇点 TT，SS 向 $d_i>0$ 的点连一条流量为 $d_i$ 边，表示的是 SS 流向 $i$ 点 $d_i$ 的流量，所以它**必须要流出去** $d_i$ 的流量；$d_i<0$ 的点向 TT 连一条流量为 $-d_i$ 的边，所以它**必须要流进来** $-d_i$ 的流量。

这样去跑**最大流**（想想为什么跑最大流），要保证**满流**，即 SS 出去的边都要流满，TT 进来的边也要流满（当然判一边就可以了），就可以使得流量平衡，也就是说这个**残量网络是平衡的**（注意这个点，之后会用到）。

![](https://cdn.luogu.com.cn/upload/image_hosting/7cevl83d.png)

注意求方案时还有加上每条边的下界！！！

#### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e3+5,M=1e4+5,INF=1e9;
int n,m,SS,TT,tot=1,full;
int head[N],d[N],dep[N],cur[N];
struct edge{
	int to,next,l,c;
}e[M<<2];
void add(int from,int to,int l,int c){
	e[++tot]={to,head[from],l,c};
	head[from]=tot;
	e[++tot]={from,head[to],l,0};
	head[to]=tot;
}
bool bfs(int s,int t){
	memset(dep,0,(TT+1)*sizeof(int));
	queue<int>q;
	q.push(s),dep[s]=1;
	while(!q.empty()){
		int u=q.front(); q.pop();
		if(u==t) return true;
		for(int i=head[u];i;i=e[i].next){
			int v=e[i].to;
			if(e[i].c&&!dep[v]){
				dep[v]=dep[u]+1;
				q.push(v);
			}
		}
	}
	return false;
}
int dfs(int u,int mf,int t){
	if(u==t) return mf;
	int sum=0;
	for(int i=cur[u];i;i=e[i].next){
		cur[u]=i;
		int v=e[i].to;
		if(e[i].c&&dep[v]==dep[u]+1){
			int now=dfs(v,min(mf,e[i].c),t);
			mf-=now,sum+=now;
			e[i].c-=now,e[i^1].c+=now;
		}
		if(mf==0) break;
	}
	if(sum==0) dep[u]=0;
	return sum;
}
int dinic(int s,int t){
	int res=0,x;
	while(bfs(s,t)){
		memcpy(cur,head,(TT+1)*sizeof(int));
		while(x=dfs(s,INF,t)) res+=x;
	}
	return res;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m;
	for(int i=1,x,y,l,r;i<=m;i++){
		cin>>x>>y>>l>>r;
		d[x]-=l,d[y]+=l;
		add(x,y,l,r-l);
	}
	SS=0,TT=n+1;
	for(int i=1;i<=n;i++){
		if(d[i]>=0) add(SS,i,0,d[i]),full+=d[i];
		else add(i,TT,0,-d[i]);
	}
	int sum=dinic(SS,TT);
	if(sum<full) cout<<"No\n";
	else{
		cout<<"Yes\n";
		for(int i=2;i<(m+1)*2;i+=2) cout<<e[i].l+e[i^1].c<<'\n';
	}
	return 0; 
}
```
### Sub2：[有源汇上下界最大流](https://www.luogu.com.cn/problem/P14579)

现在，我们只会做上面的无源汇的可行流，那怎么办呢？

其实我们添加一条从**汇点向源点**连一条流量无穷大的辅助边，是不是就把原图变为一个循环流了？那么这时我们跑一个无源汇的可行流，图变得**流量平衡**，那我们就可以正常做网络流。

具体的，添加辅助边后，我们跑无源汇的可行流，然后记一下辅助边的流量，即源点 S 到汇点 T **先**流过的流量，当然此时不一定是 S 到 T 的最大流，所以我们去掉辅助边，然后在**残量网络**上跑一遍 S 到 T 的网络最大流，那么原图的流量就是之前记的流量再加上这次跑网络流多流的流量。

#### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e3+5,M=1e4+5,INF=1e9;
int n,m,SS,TT,s,t,tot=1,full;
int head[N],d[N],dep[N],cur[N];
struct edge{
	int to,next,l,c;
}e[M<<2];
void add(int from,int to,int l,int c){
	e[++tot]={to,head[from],l,c};
	head[from]=tot;
	e[++tot]={from,head[to],l,0};
	head[to]=tot;
}
bool bfs(int s,int t){
	memset(dep,0,(TT+1)*sizeof(int));
	queue<int>q;
	q.push(s),dep[s]=1;
	while(!q.empty()){
		int u=q.front(); q.pop();
		if(u==t) return true;
		for(int i=head[u];i;i=e[i].next){
			int v=e[i].to;
			if(e[i].c&&!dep[v]){
				dep[v]=dep[u]+1;
				q.push(v);
			}
		}
	}
	return false;
}
int dfs(int u,int mf,int t){
	if(u==t) return mf;
	int sum=0;
	for(int i=cur[u];i;i=e[i].next){
		cur[u]=i;
		int v=e[i].to;
		if(e[i].c&&dep[v]==dep[u]+1){
			int now=dfs(v,min(mf,e[i].c),t);
			mf-=now,sum+=now;
			e[i].c-=now,e[i^1].c+=now;
		}
		if(mf==0) break;
	}
	if(sum==0) dep[u]=0;
	return sum;
}
int dinic(int s,int t){
	int res=0,x;
	while(bfs(s,t)){
		memcpy(cur,head,(TT+1)*sizeof(int));
		while(x=dfs(s,INF,t)) res+=x;
	}
	return res;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m>>s>>t;
	for(int i=1,x,y,l,r;i<=m;i++){
		cin>>x>>y>>l>>r;
		d[x]-=l,d[y]+=l;
		add(x,y,l,r-l);
	}
	SS=0,TT=n+1;
	for(int i=1;i<=n;i++){
		if(d[i]>=0) add(SS,i,0,d[i]),full+=d[i];
		else add(i,TT,0,-d[i]);
	}
	add(t,s,0,INF);
	int sum=dinic(SS,TT);
	if(sum<full) cout<<"N\n";
	else{
		int k=e[tot].c;
		e[tot-1].c=e[tot].c=0;
		cout<<dinic(s,t)+k<<'\n';
	}
	return 0; 
}
```
### Sub3：[有源汇上下界最小流](https://www.luogu.com.cn/problem/P14580)

注意有上下界，所以最小流也是一个合理的问题。

其实我们只需要在刚刚的最后一步，在平衡后的残量网络上从 T 向 S 退回最大流量即可，即跑 T 到 S 的最大流，答案为记的流量减去最大流。

#### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e3+5,M=1e4+5,INF=1e9;
int n,m,SS,TT,s,t,tot=1,full;
int head[N],d[N],dep[N],cur[N];
struct edge{
	int to,next,l,c;
}e[M<<2];
void add(int from,int to,int l,int c){
	e[++tot]={to,head[from],l,c};
	head[from]=tot;
	e[++tot]={from,head[to],l,0};
	head[to]=tot;
}
bool bfs(int s,int t){
	memset(dep,0,(TT+1)*sizeof(int));
	queue<int>q;
	q.push(s),dep[s]=1;
	while(!q.empty()){
		int u=q.front(); q.pop();
		if(u==t) return true;
		for(int i=head[u];i;i=e[i].next){
			int v=e[i].to;
			if(e[i].c&&!dep[v]){
				dep[v]=dep[u]+1;
				q.push(v);
			}
		}
	}
	return false;
}
int dfs(int u,int mf,int t){
	if(u==t) return mf;
	int sum=0;
	for(int i=cur[u];i;i=e[i].next){
		cur[u]=i;
		int v=e[i].to;
		if(e[i].c&&dep[v]==dep[u]+1){
			int now=dfs(v,min(mf,e[i].c),t);
			mf-=now,sum+=now;
			e[i].c-=now,e[i^1].c+=now;
		}
		if(mf==0) break;
	}
	if(sum==0) dep[u]=0;
	return sum;
}
int dinic(int s,int t){
	int res=0,x;
	while(bfs(s,t)){
		memcpy(cur,head,(TT+1)*sizeof(int));
		while(x=dfs(s,INF,t)) res+=x;
	}
	return res;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m>>s>>t;
	for(int i=1,x,y,l,r;i<=m;i++){
		cin>>x>>y>>l>>r;
		d[x]-=l,d[y]+=l;
		add(x,y,l,r-l);
	}
	SS=0,TT=n+1;
	for(int i=1;i<=n;i++){
		if(d[i]>=0) add(SS,i,0,d[i]),full+=d[i];
		else add(i,TT,0,-d[i]);
	}
	add(t,s,0,INF);
	int sum=dinic(SS,TT);
	if(sum<full) cout<<"N\n";
	else{
		int k=e[tot].c;
		e[tot-1].c=e[tot].c=0;
		cout<<k-dinic(t,s)<<'\n';
	}
	return 0; 
}
```

### 例题：[东方文花帖](https://www.luogu.com.cn/problem/P5192)

这是之前的上下界网络流模板题。

对天数和少女建模。

S 向第 $i$ 天连一条 $[0,d_i]$ 的边，表示第 $i$ 天拍的照片不超过 $d_i$ 张，第 $i$ 天分别向该天拍的少女连一条 $[L,R]$ 的边，然后每一个少女 $x$ 向 T 连一条 $[G_x,+\infty)$ 的边，表示至少拍 $G_x$ 张照片，具体的可以看代码。

#### Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int M=1005,INF=1e9;
int n,m,head[M<<2],cur[M<<2],tot;
int SS,TT,s,t,outflow;
int in[M<<2],dep[M<<2];
struct edge{
	int to,next,c;
}e[M*M];
void add(int from,int to,int c){
	e[++tot]={to,head[from],c};
	head[from]=tot;
	e[++tot]={from,head[to],0};
	head[to]=tot; 
}
bool bfs(int s,int t){
	queue<int>q;
	memset(dep,0,sizeof(dep));
	q.push(s); dep[s]=1; 
	while(!q.empty()){
		int tmp=q.front(); q.pop();
		for(int i=head[tmp];i;i=e[i].next){
			int v=e[i].to;
			if(!dep[v]&&e[i].c){
				dep[v]=dep[tmp]+1;
				q.push(v);
			} 
		}
		if(tmp==t) return true;
	}
	return false;
}
int dfs(int u,int mf,int t){
	if(u==t) return mf;
	int sum=0;
	for(int i=cur[u];i;i=e[i].next){
		cur[u]=i;
		int v=e[i].to;
		if(dep[v]==dep[u]+1&&e[i].c){
			int k=dfs(v,min(mf,e[i].c),t);
			e[i].c-=k,e[i^1].c+=k;
			sum+=k,mf-=k;
		}
		if(mf==0) break;
	}
	if(sum==0) dep[u]=0;
	return sum;
}
int dinic(int s,int t){
	int flow=0,maxflow=0;
	while(bfs(s,t)){
		memcpy(cur,head,sizeof(head));
		while(flow=dfs(s,INF,t)) maxflow+=flow;
	}
	return maxflow;
}
void solve(){
	SS=n+m+2,TT=n+m+3;
	s=0,t=n+m+1;
	outflow=0,tot=1;
	memset(in,0,sizeof(in));
	memset(head,0,sizeof(head));
	for(int i=1,g,p;i<=m;i++){
		cin>>g;
		p=n+i;
		add(p,t,INF-g); //[g,INF]
		in[t]+=g,in[p]-=g; 
	}
	for(int i=1,c,d;i<=n;i++){
		cin>>c>>d;
		add(s,i,d); //[0,d]
		for(int j=1,p,l,r;j<=c;j++){
			cin>>p>>l>>r;
			p=n+p+1;
			add(i,p,r-l); //[l,r]
			in[p]+=l,in[i]-=l;
		}
	}
	for(int i=0;i<=n+m+1;i++){
		if(in[i]>0){
			add(SS,i,in[i]); 
			outflow+=in[i];
		}
		else if(in[i]<0) add(i,TT,-in[i]);
	}
	add(t,s,INF);
	if(dinic(SS,TT)!=outflow) cout<<"-1\n\n";
	else{
		int f1=e[tot].c;
		e[tot].c=e[tot^1].c=0;
		cout<<f1+dinic(s,t)<<"\n\n";
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	while(cin>>n>>m) solve();
	return 0;
}
```

### 写在最后

后续我应该会出一个上下界网络流题目专讲的文章，这一篇先把模板熟悉，还有关于我先学的上下界网络流，再学的最大流这件事……

**如果本文章有任何问题，欢迎私信或在评论下指正。**
