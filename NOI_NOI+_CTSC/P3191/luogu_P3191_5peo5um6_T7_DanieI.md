网络流好多杂题啊，我谔谔。

我们发现题目要求了每一秒每个门**最多**离开一人。

那么直接预处理最短路的贪心肯定就假掉了。

发现数据范围很小，并且这是一个矩形上的问题，看起来就很像是爆搜或者网络流。

爆搜大概率需要状压当前人的位置，显然状压不动。

考虑网络流。

为了实现每一秒最多离开一人，我们需要做一个分层图网络流。

什么意思呢？

简单的说，我们在网络流的基础上，逐步枚举当前时间并更新当前图和对应答案。

放在矩形里，这应该是很好理解的。

- 每个点可以到达下一个时间的自己。

- 每个点可以到达下一个时间的相邻点。

- 若当前点是门，可以出去至多一个人。

把人看成流量，格子看成点。

随后这些限制是网络流比较好处理的，前两个就是连接流量为 $+∞$ 的边，最后一个就是连接汇点，流量为 $1$。

初始的流量当作时间为 $0$ 的图，如果是空地，从源点连一个流量为 $1$ 的边即可。

然后注意，我们每一次都是在残量网络上跑的，所以应该累计当前答案，而不是直接赋值。

:::success[代码]
```cpp
#include<bits/stdc++.h> 
#define get(tim,i,j) ((tim)*n*m+(i-1)*m+j)
using namespace std;

const int N=25,K=2e5+5,M=2e6+5;
int ver[M],ne[M],w[M],head[K],h[K],dis[K],tot=1,s,t;
char mp[N][N];int dx[5]={0,0,0,1,-1},dy[5]={0,1,-1,0,0};

inline int read(){
	int s=0,f=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
	while(isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
	return s*f; 
}	

inline void add(int x,int y,int z){
	ver[++tot]=y,w[tot]=z;
	ne[tot]=head[x],head[x]=tot;
}

inline void Add(int x,int y,int z){add(x,y,z);add(y,x,0);}

inline bool bfs(){
	for(int i=s;i<=t;i++) head[i]=h[i],dis[i]=0;
	queue<int> q;q.push(s);dis[s]=1;
	while(!q.empty()){
		int x=q.front();q.pop();
		for(int i=head[x];i;i=ne[i]){
			int y=ver[i];
			if(dis[y]==0 && w[i]){
				dis[y]=dis[x]+1;q.push(y);
				if(y==t) return 1;
			}
		}
	}
	return 0;
}

inline int dfs(int x,int mf){
	if(x==t) return mf;
	int sum=0;
	for(int i=head[x];i;i=ne[i]){
		head[x]=i;int y=ver[i];
		if(dis[y]==dis[x]+1 && w[i]){
			int f=dfs(y,min(mf,w[i]));
			w[i]-=f,w[i^1]+=f;
			mf-=f,sum+=f;
			if(mf==0) break;
		}
	}
	if(sum==0) dis[x]=-1;
	return sum;
}

inline int Dinic(){
	int ans=0;
	while(bfs()) ans+=dfs(s,2e9);
	return ans;
}

int main(){
	int n,m,sum=0;cin>>n>>m;s=0,t=get(n*m,n,m)+1;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++) cin>>mp[i][j];
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			if(mp[i][j]=='.') sum++,Add(s,get(0,i,j),1);//当前点是初始点，0 时刻有 1 的流量 
	int now=0;//注意我们每一次是在残量网络上跑，所以要记录当前值 
	for(int tim=1;tim<=n*m;tim++){//当前时间，超过 n*m 后无解
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				if(mp[i][j]!='X'){
				 	Add(get(tim-1,i,j),get(tim,i,j),sum);//每个点可以直接进入新一个时间的自己 
					for(int k=1;k<=4;k++){
						int x=i+dx[k],y=j+dy[k];
						if(x<1 || x>n || y<1 || y>m) continue;
						if(mp[x][y]=='X') continue;
						if(mp[x][y]=='.') Add(get(tim-1,x,y),get(tim,i,j),sum);//每个点可以在新图中直接进入新一个时间的相邻点 
					}
					if(mp[i][j]=='D') Add(get(tim,i,j),t,1);//当前点是大门，允许一个人撤离 
				}
			}
		}	
		for(int i=s;i<=t;i++) h[i]=head[i];
		now+=Dinic();if(now>=sum){cout<<tim;return 0;}
	}
	cout<<"impossible";
	return 0;
}
```
:::
