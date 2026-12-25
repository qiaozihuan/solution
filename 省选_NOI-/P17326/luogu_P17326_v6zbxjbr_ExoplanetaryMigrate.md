网络流板子。考虑怎么处理这个药水，新建两个虚点 $v_1$ 和 $v_2$，源点 $s$ 向 $v_1$ 连容量为 $n$ 的边，向 $v_2$ 连容量为 $k$ 的边，这样就能处理喝药的情况。这两个点向每个人连容量为 $1$ 的边，每个人对他的怪连容量为 $1$ 的边，每个怪向汇点 $t$ 连容量为 $1$ 的边。然后跑最大流即可。

可能的更简单算法：没药水就是二分图最大匹配，那么先跑一遍匈牙利，然后每个人复制一遍表示喝药，然后再跑一遍匈牙利，但是这次只取 $k$ 个额外的。由于我不会匈牙利算法，所以这个算法没代码。

:::info[代码]
```cpp
#include <bits/stdc++.h>

#define int long long

#define fr for

using namespace std;

inline int read(){
	int x=0,f=0;char ch=getchar();
	while(ch<'0'||ch>'9'){
		f|=ch=='-';ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return f?-x:x;
}
const int N=2007,M=1000007,inf=0x3f3f3f3f3f3f3f3f;
int tot=1;
int ans,d[N],head[N],ver[M],nxt[M],edge[M],cur[N],n,m,s,t;
bitset<N>vis;
void add(int u,int v,int w){
	ver[++tot]=v,edge[tot]=w,nxt[tot]=head[u],head[u]=tot;
	ver[++tot]=u,edge[tot]=0,nxt[tot]=head[v],head[v]=tot;
}

int bfs(){
	memset(d,0x3f,sizeof d);
	queue<int>q;
	q.push(s);
	d[s]=0;
	cur[s]=head[s];
	while(q.size()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=nxt[i]){
			int v=ver[i];
			if(edge[i]>0&&d[v]==0x3f3f3f3f3f3f3f3f){
				q.push(v);
				cur[v]=head[v];
				d[v]=d[u]+1;
				if(v==t)return 1;
			}
		}
	}
	return 0;
}
int dfs(int u,int sum){
	if(u==t)return sum;
	long long k=0,res=0;
	for(int i=cur[u];i&&sum;i=nxt[i]){
		cur[u]=i;
		int v=ver[i];
		if(edge[i]>0&&d[v]==d[u]+1){
			k=dfs(v,min(sum,1ll*edge[i]));
			if(k==0)d[v]=0x3f3f3f3f3f3f3f3f;
			edge[i]-=k;edge[i^1]+=k;
			res+=k;sum-=k;
		}
	}
	return res;
}
signed main(){
//	ios::sync_with_stdio(0);cin.tie(0);
  n=read(),m=read();int K=read();
  s=0;t=n+m+3;
  add(s,n+m+1,n);
  add(s,n+m+2,K);
  fr(int i=1;i<=n;i++){
    add(n+m+1,i,1);add(n+m+2,i,1);
  }
  fr(int i=1;i<=n;i++){
    int sz=read();
    while(sz--){
      int id=read();add(i,n+id,1);
    }
  }
  
  fr(int i=1;i<=m;i++)add(n+i,t,1);
  while(bfs())ans+=dfs(s,0x3f3f3f3f3f3f3f3f);
	printf("%lld\n",ans); 
  return 0;
}
```

:::
