题意说的很清楚了，这边不再赘述。

实际就是现在的水管流少了也不行，然后你还不能让它炸。

一个很朴素的想法就是我们先尝试满足它们所有的下界，然后将所有的边的流量都变为 $r-l$，直接跑最大流。

但这样是错的，为什么？

因为我们很容易就能构造出一组不满足流量守恒的数据：假设有一个点 $u$ 它的入流量为 $7$，而它的出流量却不足 $7$，那么这些流量就没处去了。

那咋办？

我们首先整出来一个虚拟源点和虚拟汇点，让源点向净流量大于 $0$ 的点连一条为容量净流量的边，让净流量为负的点向汇点连一条容量为净流量的相反数的边，然后再跑最大流即可。

若附加边满流，则此图存在无源汇上下界可行流。

方案的话记得将最终的流量再把 $l$ 加回来。

code:

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
using namespace std;
using namespace __gnu_cxx;
constexpr int N = 1e3+3,M = 1e4+N,inf = 0x3f3f3f3f3f3f3f3f;
namespace fastIO{char *p1,*p2,buf[100000];inline void read(int&n){int x=0,f=1;char ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);while(ch<48||ch>57){if(ch=='-'){f=-1;}ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}while(ch>=48&&ch<=57){x=(x<<3)+(x<<1)+(ch^48),ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}n=x*f;}inline void read(string&s){s="";char ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);while(ch==' '||ch=='\n'){ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}while(ch!=' '&&ch!='\n'){s+=ch,ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}}inline void read(char&ch){ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);while(ch==' '||ch=='\n'){ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}}inline void write(int x){if(x<0){putchar('-'),x=-x;}if(x>9){write(x/10);}putchar(x%10+'0');return;}inline void write(const string&s){for(int i=0;i<(int)s.size();++i){putchar(s[i]);}}inline void write(const char&c){putchar(c);}}using namespace fastIO;
int n,m,s,t,V[N],ans = 0,dist[N],now[N],mem[M<<1];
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
	while(!q.empty()){
		int u = q.front();
		q.pop();
		for(int i = head[u];i;i = nxt[i]){
			int v = to[i];
			now[v] = head[v];
			if(cap[i]>0&&dist[v] == inf){
				dist[v] = dist[u]+1;
				q.push(v);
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
		if(cap[i]&&dist[v] == dist[u]+1){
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
	read(n),read(m);
	s = n+1,t = n+2;
	for(int i = 1;i<=m;++i){
		int u,v,l,r;
		read(u),read(v),read(l),read(r);
		connect_head(u,v,r-l);
		V[u]-=l;
		V[v]+=l;
		mem[i] = l;
	}
	int sum = 0;
	for(int i = 1;i<=n;++i){
		if(V[i]>0){
			connect_head(s,i,V[i]);
			sum+=V[i];
		}else if(V[i]<0){
			connect_head(i,t,-V[i]);
		}
	}
	while(bfs()){
		ans+=dfs(s,inf); 
	}
	if(ans<sum){
		write("No");
	}else{
		write("Yes\n");
		for(int i = 3;i<=2*m+1;i+=2){
			write(cap[i]+mem[i>>1]),write('\n');
		}
	}
	return 0;
}
```
