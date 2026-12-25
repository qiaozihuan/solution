~~关注 B 站@[猫羽おかゆ](https://space.bilibili.com/3706969395300793)喵，关注 B 站@[猫羽おかゆ](https://space.bilibili.com/3706969395300793)谢谢喵。~~
# 题意
给定一颗大小为 $n$，边权为 $1$ 的树，另有一个连接 $x$ 和 $y$ 的边权为 $0$ 的边。任选起点和终点，找一条路径，使得每个点被经过**至少一次**，每条边可以经过**任意次**，求路径的最小长度。
# 思路
这里给一个大力分讨的做法。

首先观察下面两张图。

![](https://cdn.luogu.com.cn/upload/image_hosting/h0hr1ud2.png)
![](https://cdn.luogu.com.cn/upload/image_hosting/o31ct6dz.png)

前者的最优路径为 $4\to2\to1\to6\to1\to3\to5$，$1\to6\to1$ 走 $0$ 边。

后者的最优路径为 $9\to8\to2\to6\to7\to5\to2\to1\to3\to4$，$7\to5$ 走 $0$ 边。

不难注意到前者经过的边构成一棵树，后者经过的边不构成一颗树。

所以我们分成两类开始分讨。

## 树
加入的 $0$ 边会使原树出现一个环，于是我们考虑枚举删去环上的哪一条边（包括 $0$ 边）。

删去 $0$ 边，$ans=2 \times (n-1)-\text{树的直径}$。

删去非 $0$ 边，$ans=2 \times (n-2)-\text{树上的最长路径}$。

直径很好求，考虑如何求最长路径。

最长的路径可能经过 $0$ 边，也可能不经过，于是我们再次分类讨论。

![](https://cdn.luogu.com.cn/upload/image_hosting/da07x4vu.png)

如图，我们称环上的原树边为主边。

1. 不经过 $0$ 边，最长路径要么在 $x$ 侧，要么在 $y$ 侧。对于 $x$ 侧我们删去 $y$ 相邻的主边和 $0$ 边跑一遍直径，$y$ 侧同理，就得到了不经过 $0$ 边的最长路径。
2. 经过 $0$ 边，我们记录删去每条边时，$x$ 侧的最大深度和 $y$ 侧的最大深度，加起来取 $\max$。这个不难计算，就不细讲了。

## 图

首先考虑出现 $0$ 边能干什么，显然你可以先从 $x$ 经过主边跑到 $y$ 并遍历完路上的所有子树再回到 $x$ 跑剩下的，这样环对减少答案的贡献为 $dis(x,y)$。

我们先钦定 $ans$ 会减少这么多，把主边边权改为 $0$，然后像最开始的图 $2$，还是要去找一条最长的路径 $4\to3\to1\to2\to8\to9$，$ans=2 \times (n-1)-dis(x,y)-\text{最长路径}$。

![](https://cdn.luogu.com.cn/upload/image_hosting/93xnhq6w.png)

但是，如图，这样找出的路径可能会经过主边 $2\to3$，导致主边重复贡献，于是我们把主边的边权改为 $-1$，这样找出来的最长路径就会减去重复的贡献。

至此我们得到了一个常数巨大的 $O(n)$ 做法。

代码写出来有些过于丑陋了，将就看一下吧。
::::success[Code]
```cpp
//Ciallo～ (∠・ω< )⌒★
//雑魚～❤雑魚～❤
//「爆ぜろリアル！弾けろシナプス！パニッシュメント......ディス、ワールド！」
#include<bits/stdc++.h>
using namespace std;
//#define int long long
typedef long long ll;
const int N=500005;
void read(int &x){
    int f=1;x=0;char s=getchar();
     while(s<'0'||s>'9'){if(s=='-')f=-1;s=getchar();}
     while(s>='0'&&s<='9'){x=x*10+s-'0';s=getchar();}
     x*=f;
}
int t,n,x,y;
vector<int> g[N];
vector<pair<int,int> > gg[N];
bool vis[N];
int dep[2][N],ff[N],d[N],ss[N],um[N],dm[N],ld[N],dp[N];
int dd[N];
void init(){
    for(int i=1;i<=n;i++){
        vis[i]=dd[i]=um[i]=dm[i]=ss[i]=d[i]=ld[i]=0;
        dp[i]=-1e9;
    }
    for(int i=1;i<=n;i++){
        g[i].clear();
        gg[i].clear();
    }
}
void dfs(int i,int fa,int id){
    dep[id][i]=dep[id][fa]+1;
    ff[i]=fa;
    for(int k=0;k<g[i].size();k++){
        int j=g[i][k];
        if(j==fa) continue;
        dfs(j,i,id);
    }
}
void dfs1(int i,int fa,int id,int x){
    dep[id][i]=dep[id][fa]+1;
    for(int k=0;k<g[i].size();k++){
        int j=g[i][k];
        if(j==fa || j==x) continue;
        dfs1(j,i,id,x);
    }
}
int qm1(int i,int fa){
    int maxn=dd[i];
    for(int k=0;k<g[i].size();k++){
        int j=g[i][k];
        if(j==fa) continue;
        dd[j]=dd[i]+1;
        maxn=max(maxn,qm1(j,i));
    }
    ss[i]=maxn;
    return maxn;
}
int qm2(int i,int fa){
    int maxn=dd[i];
    for(int k=0;k<g[i].size();k++){
        int j=g[i][k];
        if(j==fa || vis[j]) continue;
        dd[j]=dd[i]+1;
        maxn=max(qm2(j,i),maxn);
    }
    ss[i]=maxn;
    return maxn;
}
int solve2(int x,int fa){
    for(int i=1;i<=n;i++){
        dep[0][i]=dep[1][i]=0;
    }
    dfs1(x,0,0,fa);
    int maxn=0,id1=x,id2;
    for(int i=1;i<=n;i++){
        if(dep[0][i]>maxn){
            id1=i;
            maxn=dep[0][i];
        }
    }
    dfs1(id1,0,1,fa);
    maxn=0,id2=id1;
    for(int i=1;i<=n;i++){
        if(dep[1][i]>maxn){
            id2=i;
            maxn=dep[1][i];
        }
    }
    int ans=dep[1][id2]-1;
    return ans;
}
int as;
void solve3(int i,int fa){
    int mx1=-1e9,mx2=-1e9;
    for(int k=0;k<gg[i].size();k++){
        int j=gg[i][k].first;
        int w=gg[i][k].second;
        if(fa==j) continue;
        solve3(j,i);
        w+=dp[j];
        if(w>=mx1){
            mx2=max(mx2,mx1);
            mx1=w;
        }
        else{
            mx2=max(mx2,w);
        }
        as=max(as,w);
        dp[i]=max(dp[i],w);
    }
    if(dp[i]==-1e9) dp[i]=0;
    if(mx2!=-1e9) as=max(as,mx1+mx2);
}
void solve(){
    read(n);read(x);read(y);
    int dis;
    as=0;
    init();
    for(int u,v,i=1;i<n;i++){
        read(u);read(v);
        g[u].push_back(v);
        g[v].push_back(u);
    }
    dfs(1,0,0);
    int maxn=0,id1=1,id2;
    for(int i=1;i<=n;i++){
        if(dep[0][i]>maxn){
            id1=i;
            maxn=dep[0][i];
        }
    }
    dfs(id1,0,1);
    maxn=0,id2=id1;
    for(int i=1;i<=n;i++){
        if(dep[1][i]>maxn){
            id2=i;
            maxn=dep[1][i];
        }
    }
    int ans=2*(n-1)-(dep[1][id2]-1);
    dfs(x,0,1);
    dis=dep[1][y]-1;
    vector<int> ll;
    vector<int> l;
    int bg=ff[y];
    l.push_back(y);
    while(bg!=x){
        ll.push_back(bg);
        l.push_back(bg);
        vis[bg]=1;
        bg=ff[bg];
    }
    ll.push_back(x);
    l.push_back(x);
    vis[y]=1;
    vis[x]=1;
    bg=ff[y];
    int las=y;
    qm1(y,bg);
    while(bg!=x){
        las=bg;
        qm2(bg,0);
        bg=ff[bg];
    }
    qm1(x,las);
    um[x]=ss[x];
    dm[ff[y]]=ss[y];
    int maxn1=0;
    for(int k=ll.size()-2;k>=0;k--){
        int i=ll[k];
        um[i]=max(um[ll[k+1]],int(ll.size())-k-1+ss[i]);
    }
    for(int k=1;k<ll.size();k++){
        int i=ll[k];
        dm[i]=max(dm[ll[k-1]],k+ss[ll[k-1]]);
    }
    for(int k=0;k<ll.size();k++){
        maxn1=max(maxn1,um[ll[k]]+dm[ll[k]]);
    }
    ans=min(ans,2*(n-2)-maxn1);
    maxn1=max(solve2(x,y),solve2(y,x));
    ans=min(ans,2*(n-2)-maxn1);
    for(int i=1;i<=n;i++){
        if(vis[i]){
            for(int k=0;k<g[i].size();k++){
                int j=g[i][k];
                if(!vis[j]) gg[i].push_back({j,1});
                else gg[i].push_back({j,-1});
            }
        }
        else{
            for(int k=0;k<g[i].size();k++){
                int j=g[i][k];
                if(!vis[j]) gg[i].push_back({j,1});
                else gg[i].push_back({j,1});
            }
        }
    }
    solve3(1,0);
    ans=min(ans,2*(n-1)-dis-as);
    cout<<ans<<'\n';
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    read(t);
    while(t--) solve();
    return 0;
}
```
::::
