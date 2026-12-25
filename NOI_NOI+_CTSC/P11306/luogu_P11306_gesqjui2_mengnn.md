## 前言

~~没人说让写 OI 分块常数吧？~~

机构搬的第三题是这道题的加强版，把 $n$ 开到了 $10^6$，又把 $m$ 开到了 $2\times 10^6$，强制卡 $O(n\log^2n)$。

## 题意

题目的大致意思是有一颗有 $n$ 个带点权的点且根为 $1$ 的树，然后进行 $m$ 次操作，每次操作单点修改点权，且每次修改后需要输出修改后整棵树里**有几颗子树是 BST**。

:::info[关于 BST（二叉搜索树）]{open}
#### 定义

- 仅有一个点的树是 BST；
- 对于大于一个节点的树，它是 BST 当且仅当：
  - 根节点的左子树为空或为 BST，且左子树内点权最大值**不大于**根节点的点权；
  - 根节点的右子树为空或为 BST，且右子树内点权最小值**不小于**根节点的点权。

#### 性质

- BST 的任意一颗子树都是 BST（废话）。
- 对 BST 进行**中序遍历**，得到的点权序列一定是**单调不降的**。
:::

:::info[中序遍历]{open}
#### 定义

对一棵二叉树进行中序遍历指的是以“左根右”形式的递归。

#### 性质

设一棵二叉树的中序遍历所得时间戳序列为 $dfn$，一颗以 $x$ 为根的子树中最小时间戳为 $L_x$，最大时间戳为 $R_x$。

若 $x$ 的左儿子为 $y$，右儿子为 $z$，则一定有 $[L_i,R_i]$ 完全包含 $[L_y,R_y]$ 和 $[L_z,R_z]$，且 $R_y+2=dfn_x+1=L_z$。

即一颗二叉树中序遍历所得 $dfn$ 区间一定完全包含其左右子树的 $dfn$ 区间。

以下所有对于 $L_x,R_x,dfn_x$ 的指代均与本段所述一致。
:::

## 思路一

我们先不考虑中序遍历序列，仅考虑原树上的修改与询问。

不难发现，这个东西是非常好用树剖维护的，然后你就做完了。

因为树剖做法不是我要讲的重点，而且前人之述备矣，故一笔带过。

纯树剖做法时间复杂度 $O(n\log^2n)$。

## 思路二

考虑 BST 对中序遍历的这一极为特殊的性质。

设对原树进行中序遍历后的权值序列为 $val_{dfn_x}$ 表示 $x$ 点的权值，即 $val_{dfn_x}=a_x$。

再定义 $b_i=[val_i>val_{i+1}]$，其中中括号为布尔指示函数，即当 $val_i>val_{i+1}$ 时 $b_i=1$ 否则 $b_i=0$。

既然我们想要知道一颗（子）树是不是 BST，我们就可以维护 $b$ 序列。

对于一棵以 $x$ 为根的（子）树是 BST，当且仅当 $x$ 为叶子或 $(\sum_{i=L_x}^{R_x-1}{b_i})=0$。

先观察查询操作，发现如果 $x$ 被修改，则能使答案变化的仅有 $x$ 到根的那一条链，且是否 BST 的变化一定是其一段一端为 $x$ 的连通的子链，于是我们通过倍增找到离 $x$ 最远的祖先 $y$ 使得 $(\sum_{i=L_y}^{R_y-1}{b_i})=0$，答案的变化量即为 $dep_x-dep_y+1$，其中 $dep_x$ 表示以 $1$ 为根时点 $x$ 的深度。

然后观察修改操作，不难发现对于单点修改 $i$，影响的仅有 $b_{i-1}$ 和 $b_i$ 的取值，所以我们直接用普通数组维护 $val$，用树状数组维护 $b$（因为还要区间求和）。

然后你就获得了一个用倍增和树状数组实现的 $O(n\log^2n)$ 的做法。

:::success[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int n,m;//注意树状数组会用到 n，所以定义在上面
struct BIT{//树状数组
    int c[N];
    inline void add(int x,int v){
        for (;x<=n;x+=x&-x) c[x]+=v;
    }
    inline int ask(int x){
        int res=0;
        for (;x;x-=x&-x) res+=c[x];
        return res;
    }
}st;
int a[N];//原点权序列
int ls[N],rs[N],f[N][25],dep[N];
//左儿子，右儿子，多级父亲（用于倍增），深度
int L[N],R[N],dfn[N],val[N],cnt;
inline void dfs(int x=1){
    for (int j=1;j<=20;j++)
        f[x][j]=f[f[x][j-1]][j-1];
    dep[x]=dep[f[x][0]]+1;
    L[x]=cnt+1;//不要 ++cnt！
    if (ls[x]) dfs(ls[x]);
    val[dfn[x]=++cnt]=a[x];
    //注意这里是中序遍历，所以要在中间 ++cnt
    if (rs[x]) dfs(rs[x]);
    R[x]=cnt;
}
int ans=0;
inline bool check(int x){return st.ask(R[x]-1)==st.ask(L[x]-1);}
//st.ask(R[x]-1)-st.ask(L[x]-1)==0 等价于上式，即 b 的区间 [L[x],R[x]] 的和为 0。
inline void work(int x,int w){//w∈{-1,1}，表示删或增的权
    ans+=w*check(x);//注意要算上 x 自己的变化
    int y=x;
    for (int j=20;~j;j--)
        if (f[y][j]&&check(f[y][j]))//倍增找最远的 y
            y=f[y][j];
    ans+=w*(dep[x]-dep[y]);//这里是子链的贡献
    //注意不要直接把两行贡献的计算并到一起写成 ans+=w*(dep[x]-dep[y]+1)
    //因为 x 没有被 check，其不一定满足
}
inline void solve(){
    cin>>n>>m;
    for (int i=1;i<=n;i++){
        cin>>ls[i]>>rs[i];
        if (ls[i]) f[ls[i]][0]=i;
        if (rs[i]) f[rs[i]][0]=i;
    }
    for (int i=1;i<=n;i++) cin>>a[i];
    dfs();
    for (int i=1;i<n;i++)
        if (val[i]>val[i+1]) st.add(i,1);
    for (int i=1;i<=n;i++)
        if (check(i)) ++ans;//计算初始贡献
    while (m--){
        int x,v;cin>>x>>v;
        int i=dfn[x];
        work(x,-1);//删去原来 x 的贡献
        if (i>1&&val[i-1]>val[i]) st.add(i-1,-1);
        if (i<n&&val[i]>val[i+1]) st.add(i,-1);
        val[i]=v;
        if (i>1&&val[i-1]>val[i]) st.add(i-1,1);
        if (i<n&&val[i]>val[i+1]) st.add(i,1);
        work(x,1);//增加更新后 x 的贡献
        cout<<ans<<'\n';
    }
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int T=1;
    while (T--) solve();
    return 0;
}
```
:::

## 思路三

思路三本质上是对思路二时间复杂度的优化，因为 $O(n\log^2n)$ 极大概率过不了 $2\times10^6$。

我们用树状数组直接维护 $b$ 序列，实际上来讲就是维护了一个集合 $S=\{i\mid b_i=1\}$，不妨我们不再维护 $b$，转而直接维护 $S$，能不能降低复杂度呢？

由于中序遍历的包含关系性质，我们只关心哪个最长 $dfn$ 区间没有包含任何的 $i$ 使得 $b_i=1$，而这个区间又得保证包含区间 $[L_x,R_x]$，怎么办？

我们可以用 `set` 维护集合 $S$，首先如果 $x$ 自己都不是 BST，则直接跳出。否则在集合中二分找到最后一个小于 $L_x$ 的 $l$ 和最后一个大于 $R_x$ 的 $r$，如果能找到最长的被 $[l,r]$ 完全包含而又完全包含 $[L_x,R_x]$ 的区间 $[L_y,R_y]$，我们就做完了，答案变化量仍然是 $dep_x-dep_y+1$。

问题就在于我们怎么找到 $y$ 呢？

:::info[闲话]
我场上唐比地以为这玩意算是个数点问题，然后拿一个错误的主席树维护结果假完了，到比赛结束也没切出来。
:::

我们可以沿用思路二，用倍增直接硬找。由于我们已经有明确的 $l$ 和 $r$，所以这样做是单次 $O(\log n)$ 的。

最后你就写出了大常数 `set` 维护的 $O(n\log n)$ 做法了（保持思路二主干不变）。

:::success[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e6+5;
int n,m,a[N];
int ls[N],rs[N],f[N][25],dep[N];
int L[N],R[N],dfn[N],val[N],cnt;
set<int> s;
inline void dfs(int x=1){
    for (int j=1;j<=20;j++)
        f[x][j]=f[f[x][j-1]][j-1];
    dep[x]=dep[f[x][0]]+1;
    L[x]=cnt+1;
    if (ls[x]) dfs(ls[x]);
    val[dfn[x]=++cnt]=a[x];
    if (rs[x]) dfs(rs[x]);
    R[x]=cnt;
}
int ans=0;
inline void add(int x,int i,int w){
    auto it=s.lower_bound(L[x]);
    if (*it<R[x]) return;
    //二分检查合法性
    ans+=w;//加上 x 自己的贡献
    int l=*prev(it)+1;
    int r=min(n,*it);
    //直接可以通过 it 计算 l 和 r
    int y=x;
    for (int j=20;j>=0;--j){
        int z=f[y][j];
        if (z&&l<=L[z]&&R[z]<=r) y=z;
    }
    ans+=w*(dep[x]-dep[y]);
}
inline void solve(){
    cin>>n>>m;
    for (int i=1;i<=n;i++){
        cin>>ls[i]>>rs[i];
        if (ls[i]) f[ls[i]][0]=i;
        if (rs[i]) f[rs[i]][0]=i;
    }
    for (int i=1;i<=n;i++) cin>>a[i];
    dfs();
    for (int i=1;i<n;i++)
        if (val[i]>val[i+1]) s.insert(i);
    s.insert(0);s.insert(n+1);
    for (int i=1;i<=n;i++){
        auto it=s.lower_bound(L[i]);
        if (L[i]==R[i]||*it>=R[i]) ++ans;
        //二分判断合法性
    }
    while (m--){
        int x,v;cin>>x>>v;
        int i=dfn[x];
        add(x,i,-1);
        if (i>1&&val[i-1]>val[i]) s.erase(i-1);
        if (i<n&&val[i]>val[i+1]) s.erase(i);
        val[i]=v;
        if (i>1&&val[i-1]>val[i]) s.insert(i-1);
        if (i<n&&val[i]>val[i+1]) s.insert(i);
        add(x,i,1);
        cout<<ans<<'\n';
    }
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int T=1;
    while (T--) solve();
    return 0;
}
```
:::
