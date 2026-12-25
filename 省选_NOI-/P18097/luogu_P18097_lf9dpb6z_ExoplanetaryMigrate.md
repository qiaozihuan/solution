应该是每一步都比较套路的题目。

- 首先把 $a$ 和 $b$ 异或一下得到 $c$，问题转化为把 $c$ 变成全零。

- 把 $c$ 做异或差分得到 $d$，然后操作变为异或 $d_l$ 和 $d_{r+1}$ 两个端点。

- 考虑将 $l$ 与 $r+1$ 连无向边，由于每次只能消两个 $1$，相当于如果某个连通块权值和为奇数就无解。这个时候应该全部输出 $0$。

- 考虑删每条边的影响。

- 不是桥：没有影响。

- 考虑 Tarjan 求出桥并边双缩点成一棵树。

- 是桥：删掉这条边后分裂成两个连通块。如果两边权值和都是偶数就可以，否则无解。

- 建出树后预处理子树权值和即可。

- 注意细节与多测清空。以及有 $n+1$ 个点。

:::info[代码]
```cpp
#include <bits/stdc++.h>

#define fr for
#define int long long

using namespace std;

inline int read(){
  int x=0,f=0;char ch=getchar();
  while(ch<'0'||ch>'9'){f|=ch=='-';ch=getchar();}
  while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
  return f?-x:x;
}

const int N=200007,M=4e5+7;
int ver[M],nxt[M],head[N],dfn[N],low[N],c[N];
int tot=1;

bitset<M>bridge;

vector<int>dcc[N];

void add(int u,int v){
	ver[++tot]=v;
	nxt[tot]=head[u];
	head[u]=tot;
}int part=0;
int part_sum[N];
int w[N],h[N],uu[M],vv[M];
vector<int>T[N];
int vis[N];
int cnt,tmr;
int in_part[N];
void tarjan(int u,int in_edge){
  part_sum[part]+=h[u];in_part[u]=part;
	dfn[u]=low[u]=++tmr;
	fr(int i=head[u];i;i=nxt[i]){
		int v=ver[i];
		if(!dfn[v]){
			tarjan(v,i);
			low[u]=min(low[u],low[v]);
			if(low[v]>dfn[u])bridge[i]=bridge[i^1]=1;
		}
		else if(i!=(in_edge^1))low[u]=min(low[u],dfn[v]);
	}
}

void dfs(int u,int id){
	c[u]=id;
	dcc[id].push_back(u);
	for(int i=head[u];i;i=nxt[i]){
		int v=ver[i];
		if(bridge[i]||c[v])	continue;
		dfs(v,id);
	}
}
int s[N];char _[N],__[N];
int tyk[N];
int dep[N];
void dfs_sz(int u,int fa){
  dep[u]=dep[fa]+1;tyk[u]=1;
	s[u]=w[u];
	fr(auto v:T[u]){
		if(v==fa)continue;
		dfs_sz(v,u);
		s[u]+=s[v];
	}
}
int zrr[N],d[N];


void solve(){
  int n=read(),m=read();
  scanf("%s%s",_+1,__+1);tot=1;
  fr(int i=1;i<=m*2+4;i++){
    ver[i]=nxt[i]=bridge[i]=0;
  }tmr=0;
  fr(int i=1;i<=n+4;i++){head[i]=0;
    zrr[i]=d[i]=dfn[i]=low[i]=c[i]=s[i]=h[i]=w[i]=part_sum[i]=tyk[i]=0;T[i].clear();
  }
  fr(int i=1;i<=n;i++)zrr[i]=((_[i]-'0')^(__[i]-'0'));
  fr(int i=1;i<=n+1;i++)h[i]=zrr[i]^zrr[i-1];
  part=0;n++;
  fr(int i=1;i<=m;i++){
		int u=read(),v=read()+1;uu[i]=u;vv[i]=v;
		add(u,v);add(v,u);
	}
	fr(int i=1;i<=n;i++){
		if(!dfn[i])part++,tarjan(i,0);
	}
	cnt=0;	fr(int i=1;i<=n;i++){
		if(!c[i])dfs(i,++cnt);
	}
	fr(int i=1;i<=part;i++){
	  if(part_sum[i]&1){
	    fr(int j=1;j<=m;j++)putchar('0');putchar('\n');return;
    }
    
  }
		int allsum=0;
		fr(int i=1;i<=n;i++){
		w[c[i]]+=h[i];
	}
	fr(int i=1;i<=m;i++){
		int u=uu[i],v=vv[i];
		if(c[uu[i]]!=c[vv[i]]){
			T[c[u]].push_back(c[v]);
			T[c[v]].push_back(c[u]);
		}
	}
	fr(int i=1;i<=cnt;i++)if(!tyk[i])dfs_sz(i,0);
	fr(int i=1;i<=cnt;i++)allsum+=w[i];
	fr(int i=1;i<=m;i++){
	  int u=uu[i],v=vv[i];
	  if(!bridge[i*2]){
	    putchar('0'+(part_sum[in_part[u]]%2==0));
    }
    else{
      
      if(dep[c[u]]<dep[c[v]])swap(u,v);
      putchar('0'+(s[c[u]]%2==0&&((part_sum[in_part[u]]-s[c[u]])%2==0)));
    }
    
  }
  putchar('\n');
} 
signed main(){

	int T=read();
	while(T--)solve();
  return 0;
}
```

:::
