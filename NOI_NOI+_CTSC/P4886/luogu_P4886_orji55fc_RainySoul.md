点分治好题。

题目就是说给你一棵树与 $m$ 对 $(a_i,b_i)$，要你找出一个点 $x$ 以最小化 $\max_{i=1}^{m}dis(a_i,x)+dis(x,b_i)$。

考虑点分治，每次拎出来一个点 $u$ 假设它是快递中心，计算它到所有 $(a_i,b_i)$ 的最大值，如果有一个最大值对应的 $a_i$ 与 $b_i$ 属于 $u$ 的不同子树内（即经过 $u$），那么你可以直接输出答案了，因为很容易想到不可能更优了。

而如果所有最大值对应的 $(a_i,b_i)$ 都属于 $u$ 的同一子树内就递归这个子树尝试更小化答案。最后一种情况是存在多个 $(a_i,b_i)$ 分属不同的子树，那么由于边权 $w_i \ge 1$，如果递归子树一定会更大化答案，直接输出。

每次拎出重心，这样可以保证递归层数是 $O(\log n)$ 的，每次分治时间复杂度 $O(n)$，总时间复杂度 $O(n \log n)$，可以通过此题。

AC code：

```
#include<bits/stdc++.h>
using namespace std;
const int N=100010;
inline int read(){
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=x*10+c-'0';
        c=getchar();
    }
    return x*f;
}
struct zyx{int to,w;};
int n,m,rt,sum,ans=0x3f3f3f3f;
int sz[N],son[N],from[N],dis[N],a[N],b[N],vis[N];
vector<zyx> e[N];
void getrt(int now,int fa){
    sz[now]=1;
    son[now]=0;
    for(int i=0;i<(int)e[now].size();i++){
        int to=e[now][i].to;
        if(to==fa||vis[to])continue;
        getrt(to,now);
        sz[now]+=sz[to];
        son[now]=max(son[now],sz[to]);
    }
    son[now]=max(son[now],sum-sz[now]);
    if(son[now]<son[rt])rt=now;
}
void getdis(int now,int fa,int num){
    from[now]=num;
    for(int i=0;i<(int)e[now].size();i++){
        int to=e[now][i].to;
        if(to==fa)continue;
        dis[to]=dis[now]+e[now][i].w;
        getdis(to,now,num);
    }
} 
void update(int now,int fa){
    sz[now]=1;
    for(int i=0;i<(int)e[now].size();i++){
        int to=e[now][i].to;
        if(to==fa||vis[to])continue;
        update(to,now);
        sz[now]+=sz[to];
    }
}
vector<int> temp;
int get(int x){return dis[a[x]]+dis[b[x]];}
void solve(int now){
    vis[now]=1;
    dis[now]=0;
    memset(from,0,sizeof from);
    for(int i=0;i<(int)e[now].size();i++){
        int to=e[now][i].to;
        dis[to]=e[now][i].w;
        getdis(to,now,to);//求出now到每个点的距离
        //额外标记一下每个点是属于哪个子树的
        update(to,now);//这里是为了更新 以now为根的新树，每个点的子树大小，后面要用到
    }
    temp.clear();
    for(int i=1;i<=m;i++){
        if(temp.empty())temp.push_back(i);
        else if(get(temp[0])==get(i))temp.push_back(i);
        else if(get(i)>get(temp[0])){
            temp.clear();
            temp.push_back(i);
        }
    }
    int t=0;//如果最大值对应的 (a[i],b[i]) 属于同一子树，t就是这个儿子节点
    ans=min(ans,get(temp[0]));//更新答案
    for(int i=0;i<(int)temp.size();i++){
        if(from[a[temp[i]]]!=from[b[temp[i]]]){
            cout<<ans;
            exit(0);
        }
        else if(!t)t=from[a[temp[i]]];
        else if(t!=from[a[temp[i]]]){
            cout<<ans;
            exit(0);
        }
    }
    rt=0;
    son[rt]=sum=sz[t];//这里的 sz[t] 是新的，注意
    getrt(t,0);
    if(vis[rt]){//防止反复横跳
        cout<<ans<<'\n';
        exit(0);
    }
    solve(rt);
}
int main(){
    n=read(),m=read();
    for(int i=1;i<n;i++){
        int u=read(),v=read(),w=read();
        e[u].push_back((zyx){v,w});
        e[v].push_back((zyx){u,w});
    }
    for(int i=1;i<=m;i++)a[i]=read(),b[i]=read();
    son[rt]=sum=n;
    getrt(1,0);
    solve(rt);
    return 0;
}
```

后话：写代码的时候认为如果不使用那个 `update` 函数重新算一遍 $sz$ 就会出问题，实际上并不是这样的，[详见此帖](https://www.luogu.com/discuss/277295)，因此这个 `update` 可以不写。
