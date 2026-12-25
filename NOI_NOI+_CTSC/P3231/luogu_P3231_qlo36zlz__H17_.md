## 题目分析

考虑[二维弱化](/problem/P7368)，容易发现每次选一行或者一列一定不劣。然后就是行列之间连边跑最小点覆盖，这个等于最大匹配。

同理三维固定最小的那一维的长度之后剩下两维取最大是优秀的。同时固定的那一维取 $1$ 一定最灵活。所以三维一定是一个面一个面的删除。但是经过学习发现三分图求点覆盖好像不能多项式时间内解决，于是考虑暴力。

你发现 $a,b,c$ 中最小的一定不超过 $17$ 考虑暴力枚举。

但是这样暴力跑二分图匹配时间爆炸了，至少在[这个数据](/ticket/UXAQ603590)上。

我们先分析时间，假设使用网络流，下面假设 $T=D$，$a$ 是原题输入的 $a,b,c$ 中最小的，$b,c$ 是剩下俩。

复杂度是 $O(T\times 2^a(abc+bc\sqrt{b+c}))$，我们发现问题出在建图的时候需要枚举每一个位置。

有一种想法是对于每一层需要连接的边的邻接矩阵搞出来，建图的时候把没有消除的层或起来，可以用 bitset 优化。复杂度是 $O(T\times 2^a(\frac{abc}{w}+bc\sqrt{b+c}))$。

然而其实还有一种更厉害的方法：你考虑两个不同部的点 $y,z$ 连起来的条件就是 $\{x|a_{x,y,z}=1\}$ 中有任意一个没被消除。这个可以状压出来，判断是不是枚举的数的子集。这样时间复杂度就是 $O(T\times 2^abc\sqrt{b+c})$。这样之后加入轻微卡常就能通过 Hack 数据，不要用 GCC 9 提交吗，它非常慢。

## 代码

```cpp
#include<bits/stdc++.h>
#define int unsigned
#define getchar getchar_unlocked
#define putchar putchar_unlocked
using namespace std;
constexpr int N=5e3+3,Inf=0x3f3f3f3f;
__inline void read(int&x){
    char ch=getchar();
    x=0;
    while(!isdigit(ch))
        ch=getchar();
    while(isdigit(ch))
        x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
    return;
}
__inline void write(int val){
    if(val>=10)
        write(val/10);
    putchar((val%10)^48);
    return;
}
__inline void writeln(int x){
	write(x);
	putchar('\n');
	return;
}
int T,a,b,c,cur[N],dis[N],ans,added[N][N];
vector<array<int,3> >pos,e[N];
__inline void clear(){
    pos.clear();
    ans=Inf;
    for(int i=1;i<=b;i++)
        for(int j=1;j<=c;j++)
            added[i][j]=0;
    return;
}
__inline void add(int u,int v){
    int a=e[u].size(),b=e[v].size();
    e[u].push_back({v,1,b}),e[v].push_back({u,0,a});
    return;
}
__inline bool bfs(){
    queue<int>q;
    fill(cur,cur+b+c+2,0),
    fill(dis,dis+b+c+2,Inf);
    dis[0]=0;
    q.push(0);
    while(!q.empty()){
        int u=q.front();
        q.pop();
        for(auto&[v,w,rev]:e[u]){
            if(dis[v]!=Inf||!w)
                continue;
            dis[v]=dis[u]+1;
            q.push(v);
            if(v==b+c+1)
                return 1;
        }
    }
    return 0;
}
__inline int dfs(int u,int maxv){
    if(u==b+c+1)
        return maxv;
    int ret=0;
    for(int id=cur[u];id<e[u].size();id=cur[u]){
        cur[u]=id+1;
        auto&[v,w,rev]=e[u][id];
        if(dis[v]!=dis[u]+1||!w)
            continue;
        int val=dfs(v,min(maxv,w));
        w-=val,e[v][rev][1]+=val,maxv-=val,ret+=val;
        if(!val)
            dis[v]=Inf;
        if(!maxv){
            dis[u]=Inf;
            return ret;
        }
    }
    return ret;
}
__inline int dinic(){
    int maxf=0;
    while(bfs())
        maxf+=dfs(0,Inf);
    return maxf;
}
__inline void cleared(){
    for(int i=0;i<=b+c+1;i++)
        e[i].clear();
    return;
}
int check(int val){
    for(int i=1,cnt=0;i<=b;i++)
        for(int j=1;j<=c;j++)
            if((val&added[i][j])!=added[i][j])
                add(i,b+j);
    for(int i=1;i<=b;i++)
        add(0,i);
    for(int i=1;i<=c;i++)
        add(b+i,b+c+1);
    return dinic();
}
void task(){
    clear();
    read(a),read(b),read(c);
    for(int i=1,val;i<=a;i++)
        for(int j=1;j<=b;j++)
            for(int k=1;k<=c;k++){
                read(val);
                if(val)
                    pos.push_back({i,j,k});
            }
    if(a<=b&&a<=c);
    else if(b<=a&&b<=c){
        swap(a,b);
        for(auto&p:pos)
            swap(p[0],p[1]);
    }
    else{
        swap(a,c);
        for(auto&p:pos)
            swap(p[0],p[2]);
    }
    for(auto p:pos)
        added[p[1]][p[2]]|=(1<<(p[0]-1));
    for(int msk=0;msk<(1<<a);msk++){
        cleared();
        ans=min(ans,__builtin_popcount(msk)+check(msk));
    }
    return writeln(ans);
}
string program(){
    for(read(T);T;T--)
        task();
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
