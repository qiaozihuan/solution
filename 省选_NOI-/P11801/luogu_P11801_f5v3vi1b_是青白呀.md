基本的观察是：若当前能**不增加序列权值**而走到的连通块的点集为 $S$，则下一次增加权值走到的一定是与 $S$ 相邻的点中编号最大的一个。因为走了最大的一个后，另外所有的相邻点都可以不花费代价走到了。

因此，我们维护 $S_i$ 表示当前序列中最大值为 $i$ 时，能走到的连通块内的点集。设 $nxt_i$ 表示当前序列中最大值为 $i$ 时，下一次增加权值是走到哪个点，则一次增加权值会使得可达连通块点集从 $S_i$ 变成 $S_{nxt_i}$。这样显然会形成一个树形结构。

考虑如何求出这棵树。我们对于每个点维护一个 set $C_i$，表示当前所有与 $S_i$ 相邻的点。然后从小到大遍历每个点，当遍历到 $i$ 时，先将 $C_i$ 中所有 $<i$ 的点 $j$ 取出来，并将 $C_j$ 与 $C_i$ 做启发式合并，直到 $C_i$ 中的点均大于 $i$ 时停止。此时找到 $C_i$ 中最大的那个点，他就是 $i$ 在树上的父亲。

注意到我们并没有实际求出 $S_i$，考虑对于每个询问如何求答案。对于一个询问 $s,t$，我们求出 $s\to t$ 路径上最大点权的最小值 $targ$，则当且仅当我们序列中的最大值不小于 $targ$ 时，可以走到 $t$。在树上倍增求出 $s$ 首个 $\geq targ$ 的祖先，其与 $s$ 的深度差 $+1$ 即为答案。

求路径上最大点权的最小值可以通过对原图建立树上笛卡尔树解决，最小值点即为 $s,t$ 在笛卡尔树上的 LCA。

总复杂度 $O(n\log^2 n)$，瓶颈在 $C$ 集合的启发式合并。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define pii pair<int,int>
#define mp make_pair
#define fir first
#define sec second
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define lowbit(i) (i&-i)
#define int long long
#define qingbai qwq
using namespace std;
typedef long long ll;
const int N=2e5+5,M=2e6+5,mo=998244353,inf=(ll)1e18+7;
const double PI=acos(-1);
void read(int &a){
    int x=0,w=1;
    char ch=getchar();
    while(!isdigit(ch)){
        if(ch=='-')w=-1;
        ch=getchar();
    }
    while(isdigit(ch)){
        x=(x<<3)+(x<<1)+ch-'0';
        ch=getchar();
    }
    a=x*w;
}
int n,m,q;
set<int>st[N];
struct bcj{
    int fa[N];
    void init(){
        rep(i,1,n)
            fa[i]=i;
    }
    int find(int x){
        if(x==fa[x])return fa[x];
        return fa[x]=find(fa[x]);
    }
    bool merge(int x,int y){
        x=find(x),y=find(y);
        if(x==y)return 0;
        fa[x]=y;
        return 1;
    }
}B;
vector<int>e[N],em[N],et[N];
int fat[N][22],dept[N],fam[N][22],depm[N];
void dfst(int x){//笛卡尔树
    dept[x]=dept[fat[x][0]]+1;
    rep(i,1,18)
        fat[x][i]=fat[fat[x][i-1]][i-1];
    for(auto j:et[x])
        dfst(j);
}
int lca(int x,int y){
    if(dept[x]<dept[y])swap(x,y);
    repp(i,18,0)
        if(dept[fat[x][i]]>=dept[y])x=fat[x][i];
    if(x==y)return x;
    repp(i,18,0)
        if(fat[x][i]!=fat[y][i])x=fat[x][i],y=fat[y][i];
    return fat[x][0];
}
void dfsm(int x){//集合树
    depm[x]=depm[fam[x][0]]+1;
    rep(i,1,18)
        fam[x][i]=fam[fam[x][i-1]][i-1];
    for(auto j:em[x])
        dfsm(j);
}
signed main(){
    read(n),read(m),read(q);
    B.init();
    rep(i,1,m){
        int x,y;
        read(x),read(y);
        e[x].push_back(y),e[y].push_back(x);
    }
    rep(i,1,n){
        for(auto j:e[i]){
            if(j>i)continue;
            int faj=B.find(j);
            if(B.merge(faj,i))et[i].push_back(faj),fat[faj][0]=i;
        }
    }
    fat[n][0]=0,dfst(n);
    B.init();
    rep(i,1,n){
        for(auto j:e[i])
            st[i].insert(j);
    }
    rep(i,1,n){
        while(!st[i].empty()&&*st[i].begin()<i){
            int p=*st[i].begin();
            st[i].erase(p),p=B.find(p);
            if(!B.merge(p,i))continue;
            if(st[p].size()>st[i].size())swap(st[p],st[i]);
            for(auto j:st[p])
                st[i].insert(j);
            st[p].clear();
        }
        if(!st[i].empty()&&*st[i].begin()==i)st[i].erase(st[i].begin());
        if(st[i].empty())break;
        int p=*st[i].rbegin();
        fam[i][0]=p,em[p].push_back(i);
    }
    fam[n][0]=0,dfsm(n);
    while(q--){
        int s,t;
        read(s),read(t);
        int targ=lca(s,t);
        if(s>=targ){
            puts("1");
            continue;
        }
        int nwp=s;
        repp(i,18,0)
            if(fam[nwp][i]<targ&&fam[nwp][i])nwp=fam[nwp][i];
        nwp=fam[nwp][0];
        printf("%lld\n",depm[s]-depm[nwp]+1);
    }
    return 0;
}
```
