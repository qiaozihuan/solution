[题目链接](https://www.luogu.com.cn/problem/P6782)

对于一次询问 $l,r,x$，设 $cnt_v$ 表示 $v$ 子树中编号合法的节点个数，那么此次询问答案就是 $cnt_u\times\sum_{v\in son_u}{cnt_v}-\sum{{cnt_v}^2}$ 除以二。因为 $cnt_u$ 与 $\sum{cnt_v}$ 最多相差一，所以可以不额外记录 $cnt_u$ 直接在最后特判，答案形式就变成了和的平方减去平方的和。

子节点数量较少时可以直接枚举 $v$ 计算答案，所以考虑根号分治

若 $deg_u\leqslant\sqrt{n}$，暴力枚举子节点计算 $cnt_v$。容易发现这是一个二维数点问题，但因为询问次数是 $O(m\sqrt{n})$ 级别的，所以要求 $O(1)$ 查询，用分块前缀和实现即可，时间复杂度 $O(n\sqrt{n}+m\sqrt{n})$。同时，不能把 $O(m\sqrt{n})$ 个询问都存下来，考虑 $v\in son_u$ 的查询区间 $[l,r]$ 是相同的，所以可以将询问存在其父节点 $u$ 上，空间复杂度为 $O(m)$

若 $deg_u>\sqrt{n}$，考虑用莫队统计 $\sum cnt_v,\sum{{cnt_v}^2}$。给所有 $v$ 的子树染色并给节点编号离散化后查询就是 [P2709 小B的询问](https://www.luogu.com.cn/problem/P2709) 了。但这样做的节点数量可以高达 $O(n)$ 个，每次都全部跑莫队复杂度会变得极劣；考虑将最大的 $\sqrt{n}$ 个子树用第一种二维数点的方式计算，莫队只统计剩下的轻儿子。复杂度证明可以参考树剖的证明，从叶节点到根最多有一个轻儿子，即全树的轻边数量是 $O(n)$ 的，莫队跑的总点数也是 $O(n)$ 的，复杂度为 $O(n\sqrt{n})$

因为莫队是跑不满的，所以将阙值调小一些跑得更快。感觉这题不是很需要卡常哎（虽然我的程序还是跑得很慢吧）

```
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define fst first
#define scd second
#define mkp make_pair
using namespace std;
const int N=2e5+5;
const int B=500;
int n,m,rt;
vector <int> tr[N];
struct node { int l,r,id,tmp; };
vector <node> q[N];
int son[N],siz[N],fa[N];
int f[N],tmp[N],pos[N],r[N];
int num[N],nn,ans1,ans2;
int sum[500],cnt[N],ans[N],tol[N];
pii a[N];

void dfs1(int x,int _fa)
{
    siz[x]=1; fa[x]=_fa;
    int _size=tr[x].size(); 
    for (int i=0,v;i<_size;i++)
    {
        if ((v=tr[x][i])==_fa) continue;
        dfs1(v,x); siz[x]+=siz[v];
    }
}
void dfs0(int x,int ffa)
{
    a[++nn]=mkp(x,ffa),num[nn]=x;
    int _size=tr[x].size();
    for (int i=0;i<_size;i++)
    {
        int v=tr[x][i];
        if (v==fa[x]) continue;
        dfs0(v,ffa);
    }
}
bool cmp(int x,int y) { return siz[x]>siz[y]; }
bool cmp2(node x,node y) { return (pos[x.l]==pos[y.l]?x.r<y.r:x.l<y.l); }
void add(int x,int op)
{
    ans1+=1+cnt[x]*2*op;
    cnt[x]+=op; ans2+=op;
}
node qq[N];
void solve(int x)
{
    if (!q[x].size()) return ;
    int cnt=0,_size=tr[x].size();
    for (int i=0,v;i<_size;i++) if ((v=tr[x][i])!=fa[x]) tmp[++cnt]=v;
    sort(tmp+1,tmp+1+cnt,cmp);
    nn=0; _size=q[x].size();
    for (int i=51;i<=cnt;i++) { dfs0(tmp[i],tmp[i]); f[tmp[i]]=1; }
    sort(a+1,a+1+nn); sort(num+1,num+1+nn);
    for (int i=0;i<_size;i++)
    {
        int ll=lower_bound(num+1,num+1+nn,q[x][i].l)-num,rr=upper_bound(num+1,num+1+nn,q[x][i].r)-num-1;
        qq[i+1]={ll,rr,q[x][i].id};
    }

    int l=1,r=0,bl=nn/sqrt(_size)+1;
    for (int i=1;i<=nn;i++) pos[i]=(i+bl-1)/bl;
    sort(qq+1,qq+1+_size,cmp2); ans1=ans2=0;
    for (int i=1;i<=_size;i++)
    {
        if (qq[i].l>nn||qq[i].r<1) continue;
        while (l<qq[i].l) add(a[l++].scd,-1);
        while (l>qq[i].l) add(a[--l].scd,1);
        while (r<qq[i].r) add(a[++r].scd,1);
        while (r>qq[i].r) add(a[r--].scd,-1);

        ans[qq[i].id]-=ans1,tol[qq[i].id]+=ans2;
    }    
}
int qry(int x) { return (x?(r[x]==x?sum[pos[x]]:sum[pos[x]-1]+cnt[x]):0); }
void upd(int x)
{
    for (int i=pos[x];i<=pos[n];i++) sum[i]++;
    for (int i=x;i<=r[x];i++) cnt[i]++;
}
void calc(int x)
{
    int _size;
    if (!f[x]&&(_size=q[fa[x]].size())>0) for (int i=0;i<_size;i++) q[fa[x]][i].tmp=qry(q[fa[x]][i].r)-qry(q[fa[x]][i].l-1);

    upd(x); _size=tr[x].size();
    for (int i=0,v;i<_size;i++) if ((v=tr[x][i])!=fa[x]) calc(v);

    if (!f[x]&&(_size=q[fa[x]].size())>0)
    for (int i=0;i<_size;i++)
    {
        int ea=qry(q[fa[x]][i].r)-qry(q[fa[x]][i].l-1)-q[fa[x]][i].tmp;
        ans[q[fa[x]][i].id]-=ea*ea,tol[q[fa[x]][i].id]+=ea;
    }
    
    _size=q[x].size();
    for (int i=0;i<_size;i++) if (q[x][i].l<=x&&x<=q[x][i].r) ans[q[x][i].id]+=tol[q[x][i].id]<<1;
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);

    cin>>n>>m>>rt;
    for (int i=1,u,v;i<n;i++)
    {
        cin>>u>>v;
        son[u]++,son[v]++;
        tr[u].push_back(v);
        tr[v].push_back(u);
    }
    for (int i=1,l,r,x;i<=m;i++)
    {
        cin>>l>>r>>x;
        q[x].push_back({l,r,i,0});
    }

    dfs1(rt,0);
    for (int i=1;i<=n;i++)
    {
        son[i]=(i==rt?son[i]:son[i]-1);
        if (son[i]>50) solve(i);
    }
    for (int i=1;i<=n;i++) pos[i]=(i+B-1)/B,r[i]=min(n,pos[i]*B);
    memset(cnt,0,sizeof cnt); calc(rt);

    for (int i=1;i<=m;i++) cout<<((tol[i]*tol[i]+ans[i])>>1)<<"\n";
    return 0;
}
```
