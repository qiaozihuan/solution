首先这道题要求环游世界的最小花费，不难想到使用费用流维护。

关于上下界流和普通费用流，其所建的最终的图实际上是大同小异的。~~可以说普通费用流推出来的人是自己发明了上下界流~~。

## 建图

- 典中典之起手割点，首先把每个国家当成两个点，两个点之间连边，流量为 $[V_i,V_i]$。

- 从起点往每个点连边，从每个点向终点连边，流量为 $[0,m]$，即每个人最多经过每条边一次。

- 对于每条飞机路线，连边，流量为 $[0,m]$，费用为 $c_{i,j}$，意义同上。

## 上下界最大流

[见模板](https://www.luogu.com.cn/problem/P5192)

## 上下界最小费用最大流

把上下界最大流中的搜索找增广路换成 `SPFA` 找增广路即可。

## AC 代码

```cpp
#include <bits/stdc++.h>
#define R(x) x = read()
#define ENDL push('\n');
#define SPACE push(' ');
#define int long long
using namespace std;
char pbuf[1<<20], *pp=pbuf;
inline void push(const char &c) {
	if(pp - pbuf == 1<<20)fwrite(pbuf, 1, 1<<20, stdout),pp = pbuf;
	*pp++ = c;
}
class io {public:~io() {fwrite(pbuf, 1, pp - pbuf, stdout);}} _;
inline void write(int x) {
	if (x<0)x=-x,push('-');
	int sta[35],top=0;
	do {
		sta[top++]=x%10,x/=10;
	} while (x);
	while(top)push(sta[--top]^'0');
}
#ifndef LOCAL
	char buf[1<<23],*p1=buf,*p2=buf;
	#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
#endif
inline int read() {
    int x=0,f=1;char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
    while(isdigit(ch)) x=x*10+(ch^48),ch=getchar();
    return x*f;
}
int n,m;
struct edge{
	int to,nxt,flow,cost;
}v[40010];
int len=1,fir[1010];
void add(int x,int y,int f,int c){
	++len;
	v[len].to=y;
	v[len].nxt=fir[x];
	v[len].flow=f;
	v[len].cost=c;
	fir[x]=len;
	return;
}
const int inf=1e17;
int s,t;
int s2,t2;
int d[1010];
int flow[1010],dis[1010],vis[1010],lst[1010];
bool spfa(){
//	cout << endl;
	queue<int> q;
	q.push(s2);
	memset(dis,0x3f3f3f3f,sizeof(dis));
	memset(flow,0x3f3f3f3f,sizeof(flow));
	memset(vis,0,sizeof(vis));
	memset(lst,-1,sizeof(lst));
	dis[s2]=0;
	while(!q.empty()){
		int u=q.front();
		q.pop();
		vis[u]=0;
//		cout << fir[u] << endl;
		for(int i=fir[u];i;i=v[i].nxt){
//			cout << ":" << u << "->" << v[i].to << " "<< v[i].flow << "dd:\n";
			if(v[i].flow>0&&dis[v[i].to]>dis[u]+v[i].cost){
				dis[v[i].to]=dis[u]+v[i].cost;
				flow[v[i].to]=min(flow[u],v[i].flow);
//				cout << ":" << u << "->" << v[i].to << " " << flow[v[i].to] << ":\n";
				lst[v[i].to]=i;
				if(!vis[v[i].to]){
					vis[v[i].to]=1;
					q.push(v[i].to);
				}
			}
		}
	}
	return lst[t2]^(-1);
}
int ans;
void ek(){
	while(spfa()){
		ans+=dis[t2]*flow[t2];
		int u=t2;
		while(u^s2){
			v[lst[u]].flow-=flow[t2];
			v[lst[u]^1].flow+=flow[t2];
			u=v[lst[u]^1].to;
		}
	}
}
signed main(){
	R(n);R(m);
	s=n+n+1;
	t=s+1;
	s2=t+1;
	t2=s2+1;
	for(int i=1,vi;i<=n;i++){
		R(vi);
		add(s,i,m,0);
		add(i,s,0,0);
		add(i+n,t,m,0);
		add(t,i+n,0,0);
		add(i,i+n,0,0);
		add(i+n,i,0,0);
		d[i]+=vi;
		d[i+n]-=vi;
	}
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			R(int c);
			if(c==-1)continue;
			add(i+n,j,m,c);
			add(j,i+n,0,-c);
		}
	}
	add(t,s,m,0);
	add(s,t,0,0);
	for(int i=1;i<=t;i++){
//		cout << d[i] << " ";
		if(d[i]<0){
			add(s2,i,-d[i],0);
			add(i,s2,0,0);
		}
		else if(d[i]>0){
			add(i,t2,d[i],0);
			add(t2,i,0,0);
		}
	}
	ek();
	write(ans);
    return 0;
}
```
