对于一个知识点，我们一定采用以下三种方式之一：

1. 全力学习前置知识，然后花费 $a_i$。

2. 全力 $b_i$ 学习。

3. 不学。



在三个方式中选择一个，启发我们思考最小割。

考虑以下的连边方式：

1. 将知识点 $x_i$ 拆分为 $x_{i,1}$，$x_{i,2}$。将源点 $S$ 与 $x_{i,1}$ 连边，边权为 $a_i$；将 $x_{i,1}$ 与 $x_{i,2}$ 连边，边权为 $b_i$。

2. 对于 $x$ 依赖 $y$ 的知识点，$y_2$ 向 $x_1$ 连边，边权为正无穷。即这条边不允许被割，因为这是题目所给的。

3. 对于点 $X$，$X_2$ 向汇点连边，边权为正无穷。

这样建图我们发现：

方法一，割掉边权为 $a_i$ 的边后，依赖也要学，再去选择依赖割哪条边；

方法二，割掉边权为 $b_i$ 的边；

方法三，这个最简单，不管它，哪条边也不割就相当于不学了。

选择割哪条边最优的问题可以直接利用最大流最小割定理跑 Dinic 解决。

```cpp
#define int long long
int n,m,s,t;
#define N 286
#define INF 1000000000000000
class node{
    public:
        int v;
        int w;
        int id;
};
std::vector<node>e[N];
//这一部分是手写队列，比较冗长，删掉了。当这里有个 std::queue<int>q 就行
int lv[N];
int kkk[N];
inline bool bfs(){
    memset(kkk,0,sizeof kkk);
    q.clear();
    memset(lv,0,sizeof lv);
    q.push(s);
    lv[s]=1;
    while(not q.empty()){
        int x=q.top();
        q.pop();
        for(int i=0;i<e[x].size();i++){
            int v=e[x][i].v;
            int w=e[x][i].w;
            if(w and not lv[v]){
                lv[v]=lv[x]+1;
                q.push(v);
                if(v==t)
                    return true;
            }
        }
    }
    return false;
}
int dfs(int x,int f){
	if(x==t)
		return f;
    int qwq=f;
    for(int i=kkk[x];i<e[x].size() and qwq;i++){
        kkk[x]=i;
        int v=e[x][i].v;
        int w=e[x][i].w;
        if(w and lv[v]==lv[x]+1){
            int awa=dfs(v,std::min(qwq,w));
            if(not awa)
                lv[awa]=0;
            e[x][i].w-=awa;
            e[v][e[x][i].id].w+=awa;
            qwq-=awa;
        }
    }
    return f-qwq;
}
int ans;
inline void adeg(int u,int v,int w){
    e[u].push_back((node){v,w,e[v].size()});
    e[v].push_back((node){u,0,e[u].size()-1});
    return;
}
int a[N];
int b[N];
int awa;
signed main(){
    std::cin>>n>>m;
    s=(n<<1) bitor 1;
    t=s+1;
    for(int i=1;i<=m;i++){
        int x,y;
        std::cin>>x>>y;
        adeg(x<<1,(y<<1)-1,INF);
    }
    for(int i=1;i<=n;i++)
        std::cin>>a[i];
    for(int i=1;i<=n;i++)
        std::cin>>b[i];
    std::cin>>awa;
    adeg(awa<<1,t,INF);
    for(int i=1;i<=n;i++){
        adeg(s,(i<<1)-1,a[i]);
        adeg((i<<1)-1,i<<1,b[i]);
    }
    while(bfs())
        ans+=dfs(s,INF);
    std::cout<<ans;
    return 0;
}
```
