~~树的定向。~~

首先可以想到的一个贪心做法是，每次找到未被看管的、深度最大的某个羊，然后找到其深度最小的、放置后可以看管到这只羊的点，在这个点上放置一个牧羊人，并且更新可以被看管的羊。其正确性在于深度越小，可能可以看管到的羊就越多。基于此可以获得一个 $O(n^2)$ 的做法。

考虑对每个点求出 $dis_i$ 表示 $i$ 最近的羊的距离，不妨使用多源 BFS 求解。此时，对于边 $(u,v)$，若 $dis_v=dis_u+1$，则我们给边定向 $u\to v$，此时羊所在节点的入度为 $0$，以其为根 DFS 到的所有点都是放置牧羊人后可以看管到它的点。

于是对每个点维护 $anc_i$ 表示自己能遍历到的点中深度最小的点，从每个羊节点开始记忆化搜索即可求出。找到此次放置牧羊人的点后，以该节点为根在反图上进行 DFS，将所有 DFS 到的羊节点标记为已被看管。此过程中每个点最多只需要被遍历到 $1$ 次，其能走到的所有羊节点都会被标记过，因此开一个 $vis$ 表示该点是否走到过即可。

不难发现上述的记忆化搜索和反图上 DFS 的复杂度都是均摊线性的，每个点至多只会被遍历 1 次。于是我们就可以快速实现上述的贪心做法了。时间复杂度  $O(n+k\log k)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
#define int long long
#define qingbai 666
using namespace std;
typedef long long ll;
const int N=5e5+5,M=1e6+5,S=(1<<15)+5,inf=(ll)1e18+7,mo=998244353;
void read(int &p){
	int x=0,w=1;
	char ch=0;
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n,k;
struct node{
    int id,dep;
    friend bool operator<(node x,node y){
        if(x.dep!=y.dep)return x.dep>y.dep;
        return x.id<y.id;
    }
};
set<node>st;
vector<int>eg[N],e[N],eb[N],rt[N];
int dis[N],anc[N],dep[N];
void dfs1(int x,int f){
    dep[x]=dep[f]+1;
    for(auto j:eg[x])
        if(j!=f)dfs1(j,x);
}
void dfs2(int x){
    if(anc[x])return;
    anc[x]=x;
    for(auto j:e[x]){
        dfs2(j);
        if(dep[anc[x]]>dep[anc[j]])anc[x]=anc[j];
    }
}
bool vis[N];
void dfs3(int x){
    if(vis[x])return;
    vis[x]=1;
    if(!dis[x])st.erase((node){x,dep[x]});
    for(auto j:eb[x])
        dfs3(j);
}
vector<int>ans;
signed main(){
    read(n),read(k);
    rep(i,1,n-1){
        int x,y;
        read(x),read(y);
        eg[x].push_back(y),eg[y].push_back(x);
    }
    rep(i,1,n)
        dis[i]=inf;
    queue<int>q;
    rep(i,1,k){
        int x;
        read(x);
        dis[x]=0,q.push(x);
    }
    while(!q.empty()){
        int x=q.front();
        q.pop();
        for(auto j:eg[x])
            if(dis[j]>dis[x]+1)dis[j]=dis[x]+1,q.push(j);
    }
    dfs1(1,0);
    rep(i,1,n){
        for(auto j:eg[i])
            if(dis[j]==dis[i]+1)e[i].push_back(j),eb[j].push_back(i);
    }
    rep(i,1,n)
        if(!dis[i])st.insert((node){i,dep[i]}),dfs2(i);
    while(!st.empty()){
        node x=*st.begin();
        int stp=anc[x.id];
        dfs3(stp);
        ans.push_back(stp);
    }
    printf("%lld\n",ans.size());
    for(auto j:ans)
        printf("%lld ",j);
    return 0;
}
```
