场切掉的简单网络流。

不难发现，当一个点的入度 $d_i\le a_i$ 时，产生的贡献为 $0$，当一个点入度 $d_i>a_i$，产生的贡献为 $d_i-a_i$。

也就是说，当 $d_i>a_i$ 时，入度每加 $1$，会产生额外的 $1$ 的贡献，我们给无向边定向，实际上就是确定这个入度分配给那个点。

注意 $n,m$ 很小，考虑费用流，用最大流限制选择，最小花费求答案。

- 把每个边视为一个点，并令源点向这个点流一条 容量为 $1$，费用 $0$ 的边。

- 将这个点向原图的两个点连边，容量均为 $1$，费用均为 $0$，表示选择。

- 原图中的每个点向汇点流两条边，一条容量 $a_i$，费用 $0$，表示度数在 $a_i$ 内的增加；一条容量为 $+\infty$，费用为 $1$，表示这个范围内度数的增加产生的贡献为 $1$。

最后直接跑最小费用最大流即可，输出方案看那条边流满即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+10;
const int M=1e6+10;
const int inf=1e9+10;
int n,m,S,T;
struct flow {// 贺的板子，别骂qwq
    int cnt = 1, hd[N], nxt[M << 1], to[M << 1], limit[M << 1], cst[M << 1];
    void add(int u, int v, int w, int c) {
        nxt[++cnt] = hd[u], hd[u] = cnt, to[cnt] = v, limit[cnt] = w, cst[cnt] = c;
        nxt[++cnt] = hd[v], hd[v] = cnt, to[cnt] = u, limit[cnt] = 0, cst[cnt] = -c;
    }
    int fr[N], fl[N], in[N], dis[N];
    pair<int, int> mincost(int s, int t) {
        int flow = 0, cost = 0;
        while(1) { 
            queue<int> q;
            memset(dis, 0x3f, sizeof(dis));
            memset(in, 0, sizeof(in));
            fl[s] = 1e9, dis[s] = 0, q.push(s);
            while(!q.empty()) {
                int t = q.front();
                q.pop(), in[t] = 0;
                for(int i = hd[t]; i; i = nxt[i]) {
                    int it = to[i], d = dis[t] + cst[i];
                    if(limit[i] && d < dis[it]) {
                        fl[it] = min(limit[i], fl[t]), fr[it] = i, dis[it] = d;
                        if(!in[it]) in[it] = 1, q.push(it);
                    }
                }
            }
            if(dis[t]>1e9) return make_pair(flow, cost);
            flow += fl[t], cost += dis[t] * fl[t];
            for(int u = t; u != s; u = to[fr[u] ^ 1]) limit[fr[u]] -= fl[t], limit[fr[u] ^ 1] += fl[t];
        }
    }
    void clear(int s,int t){
    	for(int i=s;i<=t;i++){
    		fr[i]=fl[i]=in[i]=dis[i]=hd[i]=0;
		}
		cnt=1;
	}
}g;
int u[N],v[N];
void work(){
	scanf("%d %d",&n,&m);
	S=0,T=m+n+1;
	for(int i=1,x;i<=n;i++){
		scanf("%d",&x);
		g.add(m+i,T,x,0);
		g.add(m+i,T,inf,1);
	}
	for(int i=1;i<=m;i++){
		scanf("%d %d",u+i,v+i);
		g.add(S,i,1,0);
		g.add(i,m+u[i],1,0);
		g.add(i,m+v[i],1,0);
	}
	pair<int,int>ans=g.mincost(S,T);
	cout<<ans.second<<endl;
	for(int i=1;i<=m;i++){
		for(int j=g.hd[i];j;j=g.nxt[j]){
			int nxt=g.to[j];
			if(nxt>m&&nxt<=m+n&&!g.limit[j]){
				if(nxt==m+u[i])printf("1");
				else printf("0");
			}
		}
	}
	printf("\n");
	g.clear(S,T);
	return;
}
int main(){
	int T;
	scanf("%d",&T);
	while(T--)work();
	return 0; 
}

```

如有错误请指出。
