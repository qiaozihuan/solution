# Sol
一个显然的 $O(n^2)$ 的暴力思路。

因为这是一颗树，我们就每一次将城镇 $1\sim n$ 定为根节点，将这个城镇的所属城市定为首都，而要求首都的其他城镇到根节点的路径上只有首都自己的城镇。可事实上路径中是会出现其他的城镇的，我们就需要将这个挡路的城镇的所属城市合并掉。在合并的同时我们也需要将被合并的城市的城镇同样纳入首都，继续维护。

这个过程看似很繁琐，有点绕，其实我们只需要一个队列用来维护需要判断路径的城镇就可以了。而它的时间复杂度也非常好证明，因为每一个城镇最多入队一次，而我们需要枚举的只有根节点，时间复杂度为 $O(n^2)$。

好了，暴力讲完了，我们来讲一讲正解。

我们发现，我们每一次需要维护城镇到根节点的路径，保证没有其他城市的城镇。那么按照暴力的思路，我们每次需要维护相同城镇中点对的路径。

可以考虑贪心，当我们选定城市 $i$ 为首都，则答案一定不劣在选定其他城市为首都时将城市 $i$ 合并的答案。

这样我们用点分治就可以解决了。
# Code
```cpp
#include<bits/stdc++.h>
#define int long long
#define N 200005
#define fir first
#define sec second
#define ls (x<<1)
#define rs (x<<1|1)
#define mid ((l+r)>>1)
#define Pr(i,j) pair<i,j>
#define MP(i,j) make_pair(i,j)
#define Fo(i,j) for(auto i:j)
#define FO(i,j,k) for(int i=j;i;i=k)
#define PB(i) push_back(i)
#define FFF(i,j,k) for(auto i=j;i!=k;++i)
#define For(i,j,k) for(long long i=j;i<=k;++i)
#define FoR(i,j,k) for(long long i=j;i^k;++i)
#define FOR(i,j,k) for(long long i=j;i>=k;--i)
using namespace std;
template <typename _Tp>void read(_Tp& first) {
    _Tp x = 0, f = 1; char c = getchar();
    while (!isdigit(c)) {if (c == '-') f = -1; c = getchar();}
    while (isdigit(c)) x = (x << 3) + (x << 1) + (c ^ '0'), c = getchar();
    first = x * f;
}
int n,k,cnt,rt,ans,x[N];
int siz[N],f[N],Max[N];
int vis[N],a[N],c[N];
int st[N],top;
vector<int>e[N],p[N];
void Getrt(int u,int fa,int s){
    siz[u]=1,Max[u]=0;
    Fo(v,e[u]){
        if(v==fa||vis[v])continue;
        Getrt(v,u,s);
        siz[u]+=siz[v];
        Max[u]=max(siz[v],Max[u]);
    }Max[u]=max(Max[u],s-Max[u]-1);
    if(!rt||Max[u]<=Max[rt])rt=u;
    return;
}
void Gfr(int u,int fa,int fr){
    f[u]=fa,a[u]=fr;
    Fo(v,e[u])if(!vis[v]&&v!=fa)Gfr(v,u,fr);
}
void calc(){
    while(top)c[st[top--]]=0;
    queue<int>q;
    Fo(v,p[x[rt]])
        if(a[v]!=rt)return;
        else q.push(v),c[v]=1,st[++top]=v;
    int now=0;
    while(!q.empty()){
        int u=q.front();q.pop();
        if(u==rt)continue;
        if(!c[f[u]]){
            Fo(v,p[x[f[u]]]){
                if(a[v]!=rt)return;
                else c[v]=1,st[++top]=v,q.push(v);
            }now++;
        }
    }
    ans=min(ans,now);
    return;
}
void solve(int u){
    vis[u]=1;
    calc();
    Fo(v,e[u]){
        if(vis[v])continue;
        rt=0;
        Getrt(v,0,siz[v]);
        Gfr(rt,0,rt);
//        cout<<rt<<endl;
        solve(rt);
    }
}
signed main(){
    read(n),read(k);
    FoR(i,1,n){
        int u,v;
        read(u),read(v);
        e[u].PB(v);
        e[v].PB(u);
    }
    For(i,1,n){
        read(x[i]);
        p[x[i]].PB(i);
    }
    ans=k-1;
    Max[0]=1e16;
    Getrt(1,0,n);
    Gfr(rt,0,rt);
//    cout<<rt<<endl;
    solve(rt);
    cout<<ans;
    return 0;
}
```
