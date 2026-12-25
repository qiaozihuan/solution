出题人题解。

大型套皮诈骗题。~~其实字符串的皮是方便给一些抽象的部分分~~

观察到和一个前缀的所有 border 相关，考虑建立 fail 树。对 $nxt_i\to i$ 连有向边得到一棵以 $0$ 为根的外向树。那么操作二就可以转化为：

- 花费 $w_i$ 选中一个人 $v$，需要满足 $v$ 在 $i$ 子树内。
- 若 $j$ 在 $v$ 子树内且 $j$ **未被控制**，则 $j$ 变为**被控制**，他的 $a_j$ 票都花费 $w_j$ 投给 $i$。

接下来需要注意到的是总统是可能不止一位的，因为交叉票可以分裂。但是我们只需要让我们选中的人成为其中一位就行了。

考虑干涉完之后剩下的人会干什么。可以发现，由于所有人都不希望别人成为总统，且都绝顶聪明，那么在所有“不希望别人好”的决策下，最后这些人都一定会做二操作或者把全部票投给自己，总之你一开始找的 $x$ 根本得不到任何票。所以为了让 $x$ 成为总统，必须一来就锁定胜局，否则总统就会是其他人或者没有总统。

所以拆掉这个“博弈”皮，可以发现本质上就是要找一个人 $x$，满足他进行一次选择之后一定可以得到**严格**超过总票数一半的票。

考虑找的 $x$ 的票数。如果就他一个人都能占完所有票数的一半以上，那么考虑使用 $w_i$ 的花费让他自己投自己就行了。

否则就要在它子树内拿一个子子树，把那里面的票全部收集起来，然后占到所有票数的一半以上。注意此时 $x$ 的票可能并没有给自己。

考虑这样一个办法：我们把每个人的 $a_i$ 票展开成 $a_i$ 个 $1$，然后按照 fail 树上的 DFS 序进行展开，那么此时任何一个子树，如果包含严格大于一半的票数，就必然需要取到中间或中间两边的 $1$，因为子树在 DFS 序上是连续的，不取到，就一定不包含超过一半的票数。

使用线段树上二分就能在对 $a$ 带修的同时快速找出这一个或两个 $1$，并反推包含它们的那一个或两个点。如果需要同时包含两个点，我们可以取出它们的 LCA 看成是包含一个点（只需要包含 LCA）。

现在确定了关键点，那么我们所选的子子树就必须包含关键点，并且子树内要包含超过一半的票数。那么我们从关键点向上倍增到子树内包含一半以上票数的深度最低点，让这个点变成新的关键点。

那么子子树的根就一定是关键点的祖先或者本身。

所以问题转化为：已知关键点 $u$，求 $0\to u$ 的链上所有点 $v$，$v$ 子树 $w$ 和（这是 $v$ 子树的贡献）加上 $0\to v$ 最小 $w$ 的和的最小值（这是被找的人 $x$ 的贡献，显然 $x$ 的花费应当是 $0\to v$ 上的最小值最好）。

我们考虑一个树剖做法：

在线段树每个点上维护这三个值：该点的子树内 $w$ 和（下文称作 $v_1$ 变量），该点 $0$ 到自己的链上 $w$ 的最小值（下文称作 $v_2$ 变量），前两者的和（下文称作 $s$ 变量）。然后在表示区间的节点上维护三个东西的最小值。

每次修改一个点的 $w$ 时（注意修改单调不递增），对于它的所有祖先和自己而言，相当于给 $v_1$ 进行一个区间减（树剖后）。那么在线段树区间上，$s$ 也肯定都会相应地区间减。

而对于它的所有后代和自己（也就是自己的子树内）而言，相当于给 $v_2$ 进行一个区间 $\min$，那么我们可以直接在区间上进行区间 $\min$，然后修改掉两者的和即可。

然而这个做法直接写还不太对，问题出在区间 $\min$ 上。当 $v_2$ `pushup` 时，可能会出现不能享受到这个最小值的点享受到这个最小值了。所以线段树上任何一个区间的 $s$ 都必须来自于 `pushup`，不能用该区间上的 $v_1+v_2$ 重算，这就让我们很难受。

所以我们考虑如何能不维护线段树节点上的 $v_2$，但是维护 $s$。考虑对 $v_1$ 的区间减是可以直接维护的，主要问题就是对 $v_2$ 的区间 $\min$。我们注意到，由于修改单调不递增，所以每次修改都是一部分 $v_2$ 较大的会被推平，一部分 $v_2$ 较小的不变，$v_1$ 始终不变。

对于 $v_2$ 较大的部分，它们的 $v_2$ 最后都会变成一样的，那么对 $s$ 做贡献的就只有 $v_1$ 最小的那个数。

对于 $v_2$ 较小的部分，它们的 $s$ 不会变，并且如果把 $v_2$ 换成现在这个数答案会变大。换句话说，这一部分就贡献原 $s$。

那么我们容易考虑一个不合法不优。还是在线段树区间上维护最小 $v_1$ 和最小 $s$，假设将 $v_2$ 和 $x$ 取 $\min$，我们直接操作 $s\gets \min(s,v_1+x)$ 就是对的。

考虑分类讨论 $s$ 最小值和 $v_1$ 最小值所在的位置的 $v_2$ 与 $x$ 的大小关系可以发现确实做到不合法贡献不优了：

- 若最小 $s$ 所在位置的 $v_2\geq x$：
	- 若最小 $v_1$ 所在位置的 $v_2\geq x$，那么 $v_2\geq x$ 部分的贡献就是最小 $v_1$（$v_2$ 全部相同了），最小 $s$ 变为 $x+v_1$。易证明 $x+v_1$ 肯定小于等于原最小 $s$。 
   - 若最小 $v_1$ 所在位置的 $v_2<x$，那么整个 $v_2\geq x$ 部分的 $v_2$ 无论新旧都比那个位置的 $v_2$ 大，$v_1$ 也肯定比那个位置大。从而原来的最小 $s$ 一定在 $v_2<x$ 的部分。这与假设矛盾，所以不存在这种情况。
- 若最小 $s$ 所在位置的 $v_2<x$：
	- 若最小 $v_1$ 所在位置的 $v_2\geq x$，那么 $v_2\geq x$ 部分新的最小 $s$ 本来就是 $x+v_1$，$v_2<x$ 部分新的最小 $s$ 本来就是原来的最小 $s$，直接两者取 $\min$ 得到整个东西新的最小 $s$ 完全合理。
	- 若最小 $v_1$ 所在位置的 $v_2<x$，那么整个 $v_2\geq x$ 部分的 $v_2$ 无论新旧都比那个位置的 $v_2$ 大，$v_1$ 也肯定比那个位置大。从而原来的最小 $s$ 和现在的最小 $s$ 都一定在 $v_2<x$ 的部分，且 $v_1+x$ 一定不比原来的最小 $s$ 小。又由于 $v_2<x$ 的部分 $s$ 没有变化，所以最小 $s$ 仍然是原来的最小 $s$，并且直接取 $\min$ 没有问题。
    
结论得证。我们直接在线段树上维护区间最小 $v_1$，区间最小 $s$ 和区间推平标记即可。

容易做到单组数据复杂度 $\mathcal O(q\log ^2n)$，就是略微有点难写。下面是长达 8.5K 的 std：

```cpp
#include <bits/stdc++.h>
#define ET return 0
#define fi first
#define se second
#define mp make_pair
#define pb emplace_back
#define ll long long
#define ull unsigned long long
#define inf INT_MAX
#define uinf INT_MIN
#define pii pair<int,int>
#define pll pair<ll,ll>
#define debug puts("--------Chery AK IOI--------");
#define Yes cout<<"Yes"<<endl;
#define No cout<<"No"<<endl;
#define pt puts("")
#define fr1(i,a,b) for(int i=a;i<=b;i++)
#define fr2(i,a,b) for(int i=a;i>=b;i--)
#define fv(i,p) for(int i=0;i<p.size();i++)
#define ld long double
#define il inline
#define ptc putchar
// #define int ll
using namespace std;
const int N=1e5+10;
namespace Shun{
    int lowbit(int x){
        return x&-x;
    }
    template <typename T>
    inline void read(T &x){
       T s=0,w=1;
       char ch=getchar();
       while(ch<'0'||ch>'9'){
            if(ch=='-'){
                w=-1;
            }
            ch=getchar();
        }
       while(ch>='0'&&ch<='9'){
            s=s*10+ch-'0';
            ch=getchar();
       }
       x=s*w;
    }
    template <typename T>
    inline void write(T x){
        if(x<0){
            putchar('-');
            x=-x;
        }
        if(x>9){
            write(x/10);
        }
        putchar(x%10+'0');
    }
}
using namespace Shun;
int n,q;
char s[N];
int a[N],w[N];
ll sw[N];
ll minw[N];
int kmp[N];
int dfn[N],bac[N];
ll val[N];
int top[N],dep[N],siz[N],hson[N];//heavy-light link
int ft[N][20];
vector <int> p[N];
int tot;
ll all;
ll lst;
void dfs1(int x,int fa){
    minw[x]=min(minw[fa],(ll)w[x]);
    ft[x][0]=fa;
    siz[x]=1;
    dep[x]=dep[fa]+1;
    sw[x]=w[x];
    int idx=0;
    for(auto y:p[x]){
        if(y==fa) continue;
        dfs1(y,x);
        siz[x]+=siz[y];
        if(siz[y]>siz[idx]) idx=y;
        sw[x]+=sw[y];
    }
    hson[x]=idx;
}
void dfs2(int x,int tp,int fa){
    tot++;
    val[tot]=w[x];
    dfn[x]=tot,bac[tot]=x;
    top[x]=tp;
    if(hson[x]) dfs2(hson[x],tp,x);
    for(auto y:p[x]){
        if(y==fa||y==hson[x]) continue;
        dfs2(y,y,x);
    }
}
#define mid (l+r>>1)
struct sgtfora{
    ll sum[N<<2];
    il void pushup(int p){
        sum[p]=sum[p<<1]+sum[p<<1|1];
    }
    il void build(int p,int l,int r){
        if(l==r) return sum[p]=a[bac[l]],void();
        build(p<<1,l,mid);
        build(p<<1|1,mid+1,r);
        pushup(p);
    }
    il void insert(int p,int l,int r,int d,ll x){
        if(l==r) return sum[p]=x,void();
        if(d<=mid) insert(p<<1,l,mid,d,x);
        else insert(p<<1|1,mid+1,r,d,x);
        pushup(p);    
    }
    il int binary(int p,int l,int r,ll d){
        // cout<<p<<" "<<l<<" "<<r<<" "<<d<<" "<<sum[p]<<endl;
        if(l==r) return l;
        if(d<=sum[p<<1]) return binary(p<<1,l,mid,d);
        else return binary(p<<1|1,mid+1,r,d-sum[p<<1]);
    }
    il ll query(int p,int l,int r,int ml,int mr){
        // cout<<p<<" "<<l<<" "<<r<<" "<<ml<<" "<<mr<<endl;
        // system("pause");
        if(ml<=l&&r<=mr) return sum[p];
        ll ans=0;
        if(ml<=mid) ans+=query(p<<1,l,mid,ml,mr);
        if(mid<mr) ans+=query(p<<1|1,mid+1,r,ml,mr);
        return ans;
    }
} TA;
struct sgtforw{
    ll minn[N<<2],sumw[N<<2],sum[N<<2];
    ll lzy[N<<2][2];
    il void pushup(int p){
        // minn[p]=min(minn[p<<1],minn[p<<1|1]);
        sumw[p]=min(sumw[p<<1],sumw[p<<1|1]);
        sum[p]=min(sum[p<<1],sum[p<<1|1]);
    }
    il void pushdown(int p){
        if(lzy[p][0]){
            sumw[p<<1]-=lzy[p][0];
            sumw[p<<1|1]-=lzy[p][0];
            sum[p<<1]-=lzy[p][0];
            sum[p<<1|1]-=lzy[p][0];
            lzy[p<<1][0]+=lzy[p][0];
            lzy[p<<1|1][0]+=lzy[p][0];
            lzy[p][0]=0;
        }
        if(lzy[p][1]!=8e18){
            // minn[p<<1]=min(minn[p<<1],lzy[p][1]);
            // minn[p<<1|1]=min(minn[p<<1|1],lzy[p][1]);
            sum[p<<1]=min(sum[p<<1],sumw[p<<1]+lzy[p][1]);
            sum[p<<1|1]=min(sum[p<<1|1],sumw[p<<1|1]+lzy[p][1]);
            lzy[p<<1][1]=min(lzy[p<<1][1],lzy[p][1]);
            lzy[p<<1|1][1]=min(lzy[p<<1|1][1],lzy[p][1]);
            lzy[p][1]=8e18;
        }
    }
    il void build(int p,int l,int r){
        lzy[p][0]=0;
        lzy[p][1]=8e18;
        if(l==r){
            minn[p]=minw[bac[l]],sumw[p]=sw[bac[l]];
            sum[p]=minn[p]+sumw[p];
            // cout<<l<<":"<<sum[p]<<endl;
            return;
        }
        build(p<<1,l,mid);
        build(p<<1|1,mid+1,r);
        pushup(p);
    }
    il void modify(int p,int l,int r,int ml,int mr,int op,ll x){
        if(ml<=l&&r<=mr){
            if(op) sum[p]=min(sum[p],x+sumw[p]),lzy[p][1]=min(lzy[p][1],x);
            else sumw[p]+=x,sum[p]+=x,lzy[p][0]-=x;
            return;
        }
        pushdown(p);
        if(ml<=mid) modify(p<<1,l,mid,ml,mr,op,x);
        if(mid<mr) modify(p<<1|1,mid+1,r,ml,mr,op,x);
        pushup(p);
    }
    il ll query(int p,int l,int r,int ml,int mr){
        // cout<<l<<" "<<r<<":"<<sumw[p]<<" "<<minn[p]<<" "<<sum[p]<<endl;
        if(ml<=l&&r<=mr) return sum[p];
        ll ans=8e18;
        pushdown(p);
        if(ml<=mid) ans=min(ans,query(p<<1,l,mid,ml,mr));
        if(mid<mr) ans=min(ans,query(p<<1|1,mid+1,r,ml,mr));
        return ans;
    }
} TW;//维护(每个点的子树w和+根到自己的最小w)的最小值
#undef mid
int LCA(int u,int v){
    if(dep[u]<dep[v]) swap(u,v);
    int k=dep[u]-dep[v];
    fr2(i,17,0){
        if(k>=(1<<i)) u=ft[u][i],k-=(1<<i);
    }
    if(u==v) return u;
    fr2(i,17,0){
        if(ft[u][i]!=ft[v][i]) u=ft[u][i],v=ft[v][i];
    }
    return ft[u][0];
}
void solve(){
    int st=-1;
    ll ans=8e18;
    all=TA.sum[1];
    if(all&1) st=bac[TA.binary(1,1,n,(all+1)/2)];
    else{
        int u=bac[TA.binary(1,1,n,all/2)];
        int v=bac[TA.binary(1,1,n,(all+1)/2)];
        st=LCA(u,v);
    }
    // st=v;
    // cout<<"!"<<all<<" "<<st<<endl;
    if(TA.query(1,1,n,dfn[st],dfn[st])>all/2) ans=w[st];
    // cout<<"???"<<endl;
    if(TA.query(1,1,n,dfn[st],dfn[st]+siz[st]-1)<=all/2){
        fr2(i,17,0){
            int ff=ft[st][i];
            // cout<<ff<<" "<<TA.query(1,1,n,dfn[ff],dfn[ff]+siz[ff]-1)<<endl;
            if(TA.query(1,1,n,dfn[ff],dfn[ff]+siz[ff]-1)<=all/2) st=ff;
        }
        st=ft[st][0];
    }
    // cout<<st<<" "<<dep[st]<<endl;
    ans=min(ans,TW.query(1,1,n,dfn[1],dfn[1]));
    while(st!=1){
        // cout<<st<<" "<<top[st]<<":"<<endl;
        ans=min(ans,TW.query(1,1,n,dfn[top[st]],dfn[st]));
        st=ft[top[st]][0];
    }
    cout<<ans<<'\n';
    lst=abs(ans);
}
void solvepertc(){
    bool type;
    cin>>n>>q>>type;
    fr1(i,1,n+1) p[i].clear();
    fr1(i,1,n+1) hson[i]=0;
    tot=0;
    s[n+1]=0;
    fr1(i,1,n) cin>>s[i];
    fr1(i,0,n) cin>>a[i+1]>>w[i+1];
    int j=0;
    fr1(i,2,n){
        while(j&&s[i]!=s[j+1]) j=kmp[j];
        if(s[i]==s[j+1]) j++;
        kmp[i]=j;
    }
    fr1(i,1,n) p[kmp[i]+1].pb(i+1);
    n++;//in [1,n+1]
    minw[1]=2e9;
    dfs1(1,1);
    dfs2(1,1,1);
    // fr1(i,1,n) cout<<dfn[i]<<' ';
    // cout<<'\n';
    fr1(j,1,17){
        fr1(i,1,n) ft[i][j]=ft[ft[i][j-1]][j-1];
    }
    TA.build(1,1,n);
    TW.build(1,1,n);
    solve();
    while(q--){
        ll op,p,x;
        cin>>op>>p>>x;
        op^=(type?lst:0);
        p^=(type?lst:0);
        ll nx=abs(x);
        nx^=(type?lst:0);
        nx*=(x>0?1ll:-1ll);
        x=nx;
        // cout<<op<<' '<<p<<' '<<x<<endl;
        // assert(op==1||op==2);
        // assert(p>=0&&p<=n);
        // assert(x>=-1000000000&&x<=1000000000);
        p++;
        if(op==1) TA.insert(1,1,n,dfn[p],x);
        else{
            // assert(w[p]>=x);
            TW.modify(1,1,n,dfn[p],dfn[p]+siz[p]-1,1,x);
            ll cgd=x-w[p];
            w[p]=x;
            // cout<<"!"<<cgd<<endl;
            if(p==1) TW.modify(1,1,n,dfn[1],dfn[1],0,cgd);
            while(p!=1){
                TW.modify(1,1,n,dfn[top[p]],dfn[p],0,cgd);
                if(top[p]!=1&&ft[top[p]][0]==1) TW.modify(1,1,n,dfn[1],dfn[1],0,cgd);
                p=ft[top[p]][0];
            }
        }
        solve();
    }
}
int main(){
    ios::sync_with_stdio(false);
    int tc;
    cin>>tc;
    while(tc--) solvepertc();
    ET;
}
//ALL FOR Zhang Junhao.
```

验题人也写了 5.24K。

------------

关于第六档的不强制在线：我们在验题过程中在这部分得到了一个基于操作分块的单组数据时间复杂度为 $\mathcal O(n^{\frac{4}{3}}\log^\frac{2}{3}n)$ 的算法，所以有了这个。
