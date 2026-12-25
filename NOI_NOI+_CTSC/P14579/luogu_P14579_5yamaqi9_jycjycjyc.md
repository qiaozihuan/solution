# 问题介绍

给你一张 $n$ 个点，$m$ 条有向边的有源汇点的网络图，每一条边有流量限制，即在任意时刻，流过第 $i$ 条边的流量必须在 $l_i,r_i$ 之间。求 $s$ 到 $t$ 的最大流。

# 解决步骤

[无源汇上下界可行流](https://www.luogu.com.cn/article/609zhdxn)改一改就行了其实。

我们先对着这个图跑一遍无源汇上下界可行流。

怎么跑？这不是有源汇点吗？

我们只需要将汇点向原点连一条容量下界为 $0$，上界为 $+\infin$ 的边就可以转化了。

然后我们考虑怎么求现在的最大流。

首先我们肯定要把这条边删了，然后由于我们已经跑过一遍可行流了，那么现在我们有一个残量网络。然后我们跑一遍源点到汇点（注意这里不是跑可行流时的超级源和超级汇）的最大流，将可行流加上最大流即可。

# 正确性证明

对于将汇点连接一条下容量为 $0$，上容量为 $+\infin$ 的边来说，相当于是使得源点和汇点都具有了流量守恒性。既然它们具有流量守恒性，那么它们就变成了普通点。

对于在可行流上跑最大流，这个的正确性是显然的。对于已经找到的一个解，在其残量网络上跑可以类比为如下操作：

在跑最大流时，设我现在在跑第 $i$ 轮，那么我在跑第 $i+1$ 轮的时候，也是在跑第 $i$ 轮的基础（残量网络）上进行拓展，能加多少加多少。

上下界最大流也是同理的。原理是我们已经将“界”的概念淡化了，转而变成了容量为 $r-l$ 的一条边。

code:

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
using namespace std;
using namespace __gnu_cxx;
constexpr int N = 1e5+3,M = 1e6+2,inf = 0x3f3f3f3f3f3f3f3f;
namespace fastIO{char *p1,*p2,buf[100000];inline void read(int&n){int x=0,f=1;char ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);while(ch<48||ch>57){if(ch=='-'){f=-1;}ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}while(ch>=48&&ch<=57){x=(x<<3)+(x<<1)+(ch^48),ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}n=x*f;}inline void read(string&s){s="";char ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);while(ch==' '||ch=='\n'){ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}while(ch!=' '&&ch!='\n'){s+=ch,ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}}inline void read(char&ch){ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);while(ch==' '||ch=='\n'){ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}}inline void write(int x){if(x<0){putchar('-'),x=-x;}if(x>9){write(x/10);}putchar(x%10+'0');return;}inline void write(const string&s){for(int i=0;i<(int)s.size();++i){putchar(s[i]);}}inline void write(const char&c){putchar(c);}}using namespace fastIO;
int n,m,S,T,s,t,V[N],dist[N],now[N],ans = 0;
namespace Graph{
	int tot = 1,head[N],nxt[M<<1],to[M<<1],cap[M<<1];
	inline void connect_head(const int &u,const int &v,const int &w){
		nxt[++tot] = head[u];
		head[u] = tot;
		to[tot] = v;
		cap[tot] = w;
		nxt[++tot] = head[v];
		head[v] = tot;
		to[tot] = u;
		cap[tot] = 0; 
	}
}using namespace Graph;
bool bfs(){
	queue<int>q;
	q.push(s);
	for(int i = 1;i<=n+2;++i){
		dist[i] = inf;
	}
	dist[s] = 0;
	now[s] = head[s];
	while(!q.empty()){
		int u = q.front();
		q.pop();
		for(int i = head[u];i;i = nxt[i]){
			int v = to[i];
			if(cap[i]>0&&dist[v] == inf){
				dist[v] = dist[u]+1;
				q.push(v);
				now[v] = head[v];
				if(v == t){
					return true;
				}
			}
		}
	}
	return false;
}
int dfs(const int &u,int flow){
	if(u == t){
		return flow;
	}
	int res = 0;
	for(int i = now[u];i&&flow>0;i = nxt[i]){
		int v = to[i];
		now[u] = i;
		if(cap[i]>0&&dist[v] == dist[u]+1){
			int k = dfs(v,min(flow,cap[i]));
			if(!k){
				dist[v] = inf;
			}
			cap[i]-=k;
			cap[i^1]+=k;
			res+=k;
			flow-=k;
		}
	}
	return res;
}
signed main(){
	read(n),read(m),read(S),read(T);
	s = n+1,t = s+1;
	for(int i = 1;i<=m;++i){
		int u,v,l,r;
		read(u),read(v),read(l),read(r);
		connect_head(u,v,r-l);
		V[u]-=l;
		V[v]+=l;
	}
	connect_head(T,S,inf);
	int sum = 0;
	for(int i = 1;i<=n;++i){
		if(V[i]>0){
			connect_head(s,i,V[i]);
			sum+=V[i];
		}else{
			connect_head(i,t,-V[i]);
		}
	}
	while(bfs()){
		ans+=dfs(s,inf);
	}
	if(ans<sum){
		write('N');
		return 0;
	}
	m = (m+1)<<1;
	ans = cap[m|1];
	s = S,t = T;
	cap[m] = 0,cap[m+1] = 0;
	int res = 0;
	while(bfs()){
		res+=dfs(s,inf);
	}
	write(ans+res);
	return 0;
}
```
