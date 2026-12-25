现有李超树题解的空间复杂度都是假的。

---

设 $dp_i$ 表示节点 $i$ 的答案，则显然有
$$
dp_i=\min dp_j+P_i(dep_i-dep_j)+Q_i
$$
其中 $j$ 是 $i$ 的祖先，$dep_i$ 为 $i$ 的深度。

继续推式子：
$$
dp_j+P_i(dep_i-dep_j)+Q_i\\
=Q_i+P_i\times dep_i+dp_j-dep_j\times P_i
$$
后面的两项显然要斜率优化（斜率 $-dep_j$，截距 $dp_j$）。一个常见的思路是李超树，但这里每个节点只要储存这个节点到根的直线，因此要可持久化一下。

直接动态开点的空间大概要 $650MB$，会炸。但我们可以离散化 $P_i$，这样此题就能卡过去了。

吗？

随便随机一个 $n=10^6$ 的链数据都能把这份代码卡掉。我们发现直线只有 $O(n)$ 条，因此李超树中我们不储存直线的具体信息，只储存直线编号。这样可持久化的部分只有 $240MB$ 左右，加上其他数组也是能过的。

时空复杂度 $O(n\log n)$。

~~所以我们成功忽略 $P_i\ge P_j$ 做出了这道题。~~
:::success[code]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1e6+5,LG=22;
const ll inf=LLONG_MAX;
int n,rt[N],p[N],q[N],tot;
ll dp[N],dep[N];
int u[N],utot;
vector<pair<int,int>>g[N];
struct Node{int ls,rs,l;}tr[N*LG];
ll val(int l,int x){return dp[l]-dep[l]*u[x];}
int f(int x){return lower_bound(u+1,u+utot+1,x)-u;}
int newNode(int k){tr[++tot]=tr[k];return tot;}
int update(int k,int L,int R,int oth){
    if(!k){k=++tot,tr[k].l=oth;return k;}
    k=newNode(k);
    int &lst=tr[k].l,mid=(L+R)>>1;
    if(val(oth,mid)<val(lst,mid)) swap(oth,lst);
    if(val(oth,L)<val(lst,L)) tr[k].ls=update(tr[k].ls,L,mid,oth);
    if(val(oth,R)<val(lst,R)) tr[k].rs=update(tr[k].rs,mid+1,R,oth);
    return k;
}
ll query(int k,int L,int R,int x){
    if(!k) return inf;
    int mid=(L+R)>>1;
    return min(val(tr[k].l,x),x<=mid?query(tr[k].ls,L,mid,x):query(tr[k].rs,mid+1,R,x));
}
void dfs(int x,int fa){
    if(x>1) dp[x]=query(rt[fa],1,utot,f(p[x]))+p[x]*dep[x]+q[x];
    rt[x]=update(rt[fa],1,utot,x);
    for(auto [y,w]:g[x]) dep[y]=dep[x]+w,dfs(y,x);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n;
    for(int i=2;i<=n;i++){
        int fa;ll w;
        cin>>fa>>w>>p[i]>>q[i],u[i]=p[i];
        g[fa].push_back(make_pair(i,w));
    }
    sort(u+1,u+n+1),utot=unique(u+1,u+n+1)-u-1;
    dfs(1,0);
    for(int i=2;i<=n;i++) cout<<dp[i]<<'\n';
    return 0;
}
```
:::
