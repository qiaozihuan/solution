相当厉害的题目👍

最小化问题，数据范围不大，可以考虑一下最小割。

本质上是决策每个点学或不学，所以我们定义超级源点代表学，超级汇点代表不学。

显然要将 $s$ 连向 $X$ 一条流量 $+ \infty$ 的边，代表 $X$ 必须学会。 

随后我们考虑割一条边的意义，显然是学习这个知识点，而我们有两种学习方法，所以我们需要拆点。

将每个点拆成 $x_1$ 和 $x_2$ 两个点，分别代表直接学和学会前置后再学。

我们将选择方式连在一起，连出一个 $x_1 \to x_2 \to t$。

那么割掉 $x_1 \to x_2$ 就代表直接学 $x$，则 $x_1 \to x_2$ 的流量为 $b$，同理 $x_2 \to t$ 的流量就是 $a$。

最后，我们去刻画这个限制：对于一个限制 $x \to y$，将其刻画为 $y_2 \to x_1$，流量为 $+\infty$，代表学会前置后学 $y$ 就必须要先学会 $x$。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define get(x,op) ((op-1)*n+(x))
using namespace std;

const int N=205,M=4e4+5;
int h[N],dis[N],n,m,s,t;
int ver[M],ne[M],w[M],head[N],tot=1;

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
    for(int i=s;i<=t;i++) dis[i]=0,head[i]=h[i];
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
        int y=ver[i];head[x]=i;
        if(dis[y]==dis[x]+1 && w[i]){
            int f=dfs(y,min(w[i],mf));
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

signed main(){
    cin>>n>>m;s=0,t=get(n,2)+1;
    for(int i=1;i<=m;i++){
        int x=read(),y=read();
        Add(get(y,2),get(x,1),2e9);
    }
    for(int i=1;i<=n;i++) Add(get(i,2),t,read());
    for(int i=1;i<=n;i++) Add(get(i,1),get(i,2),read());
    Add(s,get(read(),1),2e9);
    for(int i=s;i<=t;i++) h[i]=head[i];
    cout<<Dinic();
    return 0;  
}
```
:::
