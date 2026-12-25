珂朵莉可爱喵。

---

题意省流：

写一个数据结构，维护一张图，点有点权，支持：

+ 求某个连通块内点权第 $k$ 小值；
+ 加边；
+ 可持久化。

**允许离线。**

---

不强制在线的可持久化那就不用可持久化！

考虑建操作树。

于是变成维护加边，撤边，求连通块第 $k$ 小。

加边撤边连通块？想到带撤并查集。

但是并查集合并的时候怎么维护连通块内第 $k$ 小呢？

考虑值域分块。

具体的，我们整块内直接维护该连通块中值在这个块内的点的数量，散块直接暴力扫过去扔到并查集里面查归属即可。

撤销显然同理，不说了。

于是时间复杂度应该是 $O(n\sqrt n\log n)$ 的。

过不去的话调调块长。

Ynoi 那题卡空间，不怎么卡时间，块长可以往大的开。

```cpp
#include<bits/stdc++.h>
int kuai=715;
int read(){
    int sum=0,fish=1;
    char c=getchar();
    while((c<'0'||c>'9')&&c!='-')c=getchar();
    if(c=='-')fish=-1,c=getchar();
    while(c>='0'&&c<='9')sum=sum*10+(c-'0'),c=getchar();
    return sum*fish;
}
void print(int x){
    if(x<0)putchar('-'),x=-x;
    if(x<10)putchar(x+'0');
    else print(x/10),putchar(x%10+'0');
}
using namespace std;
int n,m;
int fa[500001];
int siz[500001];
inline int find(int x){
    return x==fa[x]?x:find(fa[x]);
}
struct fish{
    int op,u,v;
}a[500001];
basic_string<int>ve[500001];
int ans[500001];
short p[500001][705];
int f[500001];
void dfs(int x){
    int flc=-1;
    if(a[x].op==1){
        a[x].u=find(a[x].u);
        a[x].v=find(a[x].v);
        if(a[x].u!=a[x].v){
            if(siz[a[x].u]<siz[a[x].v])swap(a[x].u,a[x].v);
            flc=fa[a[x].v];
            siz[a[x].u]+=siz[a[x].v];
            fa[a[x].v]=a[x].u;
            for(int i=0;i<=700;i++)
            p[a[x].u][i]+=p[a[x].v][i];
        }
    }
    if(a[x].op==3){
        a[x].u=find(a[x].u);
        if(siz[a[x].u]<a[x].v)ans[x]=-1;
        else{
            for(int i=0;i<=700;i++)
            if(a[x].v>p[a[x].u][i])a[x].v-=p[a[x].u][i];
            else{
                for(int j=i*kuai;j<(i+1)*kuai&&j<=n;j++){
                    if(find(f[j])==a[x].u)a[x].v--;
                    if(a[x].v)continue;
                    ans[x]=j;
                    break;
                }
                break;
            }
        }
    }
    for(int i:ve[x])dfs(i);
    if(a[x].op==1&&flc!=-1){
        fa[a[x].v]=flc;
        siz[a[x].u]-=siz[a[x].v];
        for(int i=0;i<=700;i++)
        p[a[x].u][i]-=p[a[x].v][i];
    }
}
struct lsh{
    int x,id;
}qwq[500001];
bool cmp(lsh x,lsh y){
    return x.x<y.x;
}
bool pmc(lsh x,lsh y){
    return x.id<y.id;
}
int pm[500001];
int main(){
    int meow;
    n=read(),m=read(),meow=read();
    for(int i=1;i<=n;i++)
    qwq[i].x=i,qwq[i].id=i;
    sort(qwq+1,qwq+1+n,cmp);
    for(int i=1;i<=n;i++)
    pm[i]=qwq[i].x,qwq[i].x=i,f[i]=qwq[i].id;
    sort(qwq+1,qwq+1+n,pmc);
    for(int i=1;i<=n;i++)
    p[i][qwq[i].x/kuai]++;
    for(int i=1;i<=n;i++)
    fa[i]=i,siz[i]=1;
    for(int i=1;i<=m;i++){
        a[i].op=read();
        if(a[i].op==2)a[i].op=1;
        else if(a[i].op==1)a[i].op=3;
        else a[i].op=2;
        if(a[i].op==1||a[i].op==3){
            a[i].u=read(),a[i].v=read();
            ve[i-1].push_back(i);
        }else if(a[i].op==2){
            int x=read();
            ve[x].push_back(i);
        }
        ans[i]=-2;
    }
    dfs(0);
    for(int i=1;i<=m;i++)
    if(ans[i]>=0)print(pm[ans[i]]),puts("");
    else if(ans[i]==-1)puts("-1");
    return 0;
}
// ── 堕鬼族的温柔，不可能是真的。

// 这是欧黛的口头禅。

// 每当她对别人露出甜美的表情时，只要纳克斯指出这一点，她都会这么说……
// 也或许，那是欧黛在反覆如此告诉自己。

// 这大概是事实吧。
// 在抹上谎言，一再说谎之间，反而迷失真正的事物，这是常有的事。
// 他们那一族不适合与真实为伍。

// 因此，事到如今，纳克斯才如此想道：

// ── 或许，堕鬼族的冷酷也未必是真的。
```
