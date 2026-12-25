~~倒序开题一眼相中你了。~~
### 题意简述  
有 $n$ 个英雄，$m$ 个怪物，$k$ 瓶药剂，题目给出每一个英雄分别可以杀死的怪物种类，每瓶药剂可以让一个英雄多杀死一只怪物，且每个英雄至多使用一瓶药剂，问最多杀死几只怪物（每种怪物只能被杀死一次）。  
$n,m,k\le 500$。  
### 思考  
很显然不考虑药剂就像二分图最大匹配，但是引入了药剂能够多击杀怪物的信息，考虑网络流，我们先把网络流跑二分图最大匹配的模式先建出来，即源点向每个英雄连容量为 $1$ 的边，每名英雄向可以打败的怪物连一条容量为 $1$ 的边，所有怪物向汇点连一条边。  
这个药剂怎么处理呢？考虑设立一个中转点，让源点向其连容量为 $k$ 的边，再让这个中转点向每个英雄连一条容量为 $1$ 的边，就可以确保每位英雄只会喝最多一瓶药剂。  
然后跑 EK 或者 Dinic 即可，应该都能过。  
难度大概在蓝左右，不是很难的建模，甚至没有拆点之类的套路，想到什么建什么就可以了，思维量很小。
### 代码
```cpp
#include <bits/stdc++.h>
#define debug puts("-1")
#define il inline
#define int long long
#ifdef int
#define inf 0x3f3f3f3f3f3f3f3f
#else
#define inf 0x3f3f3f3f
#endif
#define db double
#define fir first
#define sec second
#define pb push_back
#define pii pair<int, int>
#define max(a, b) (a > b ? a : b)
#define min(a, b) (a < b ? a : b)
#define ulp(i, a, b) for (int i = a; i <= b; ++i)
#define dlp(i, a, b) for (int i = a; i >= b; --i)
#define mod 1000000007
#define Zero (void)0
#define ci const int &
#define lowbit(x) (x & (-x))
using namespace std;

int read() {
    int num = 0;
    bool f = 0;
    char c = getchar();
    while (!isdigit(c)) {
        if (c == '-') f = 1;
        c = getchar();
    }
    while (isdigit(c)) num = (num << 3) + (num << 1) + (c ^ 48), c = getchar();
    return f ? -num : num;
}

void write(int x, char ed = ' ') {
    if (x < 0) {
        putchar('-');
        x = -x;
    }
    int stk[55], top = 0;
    do {
        stk[++top] = x % 10;
        x /= 10;
    } while (x);
    while (top) putchar(stk[top--] + '0');
    putchar(ed);
}
#define N 1005
int n,m,k;
int supers,supert,Mid;
struct path{
    int v,c,rev;
};
vector<path> G[N];
int t[N];
void add(int u,int v,int c){
    G[u].pb({v,c,(int)G[v].size()});
    G[v].pb({u,0,(int)G[u].size()-1});
}
int dis[N];
int que[N];
int cur[N];
int head,tail;
bool bfs(){
    memset(dis,0x3f,sizeof dis);
    head=1,tail=0;
    que[++tail]=supers;
    dis[supers]=0;
    while(head<=tail){
        int u=que[head++];
        for(path t : G[u]){
            if(!t.c||dis[t.v]!=inf)continue;
            dis[t.v]=dis[u]+1;
            que[++tail]=t.v;
        }
    }
    return dis[supert]!=inf;
}
int dfs(int u,int flow){
	if(u==supert)return flow;
	int pushed=0;
	ulp(i,cur[u],(int)G[u].size()-1){
		if(!flow)return pushed;
		cur[u]=i;
		path &t=G[u][i];
		if(dis[t.v]==dis[u]+1&&t.c){
			int k=dfs(t.v,min(flow,t.c));
			if(k){
				t.c-=k;
				G[t.v][t.rev].c+=k;
				pushed+=k;
				flow-=k;
			}
		}
	}
	if(!pushed)dis[u]=-1;
	return pushed;
}
void Dinic(){
    int all=0;
    while(bfs()){
        ulp(i,0,n+m+2)cur[i]=0;
        all+=dfs(supers,inf);
    }
    write(all,'\n');
}
signed main() {
    supers=0;
    n=read(),m=read(),k=read();
    ulp(i,1,n){
        t[i]=read();
        while(t[i]--){
            int x=read();
            add(i,x+n,1);
        }
    }
    supert=n+m+1,Mid=n+m+2;
    ulp(i,1,m)add(n+i,supert,1);
    ulp(i,1,n)add(supers,i,1);
    add(supers,Mid,k);
    ulp(i,1,n)add(Mid,i,1);
    Dinic();
    return 0;
}

```
