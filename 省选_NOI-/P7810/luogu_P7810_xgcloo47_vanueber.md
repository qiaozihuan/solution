# 分析

有一个显然的 dp，设 $f_i$ 表示考虑 $[1,i]$ 段最多能分成多少合法的段，有转移方程：

$$
f_i= \max_{a_j<a_i \wedge \gcd(a_i,a_j)>1} f_{j-1}+1
$$

直接暴力转移是 $\Theta(n^2)$ 的，考虑优化。

可以预处理所有 $i$ 的决策点集合，然后上数据结构快速转移。

$a_i,a_j$ 不互质当且仅当至少有一个相同质因子，可以先把每个数的质因子求出来，不难发现数量 $\omega \le 10$，这支持我们每次暴力转移。

对于每个质因子，离散化后开值域线段树，在上面维护 $dp_{i-1}$ 的最大值，这样每次就可以暴力转移。

时间复杂度 $\Theta(n\frac{\sqrt V}{\ln V} + n\omega \log n)$。

# 代码


```cpp
#include <bits/stdc++.h>
#define umap unordered_map
#define vint vector<int>
#define ll long long
#define pii pair<int,int>
#define all(x) x.begin(),x.end()
#define ull unsigned long long
#define uint unsigned int
#define rg register
#define il inline
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define sqr(x) ((x)*(x))
using namespace std;
const int INF=0x3f3f3f3f;
inline int read()
{
    int w=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
    {
        w=(w<<1)+(w<<3)+(ch^48);
        ch=getchar();
    }
    return w*f;
}
inline void write(int x)
{
    if(x<0)
    {
        putchar('-');
        x=-x;
    }
    if(x>9) write(x/10);
    putchar(x%10+'0');
}

const int N=1e5+10;
int n,a[N],dp[N];
int np[N],prime[N],cnt;
void init(int n)
{
    np[1]=1;
    for(int i=2;i<=n;++i)
    {
        if(!np[i]) prime[++cnt]=i;
        for(int j=1;j<=cnt&&i*prime[j]<=n;++j)
        {
            np[i*prime[j]]=1;
            if(i%prime[j]==0) break;
        }
    }
}
vint dec_num(int n)
{
    vint res;
    int x=n;
    for(int i=1;1ll*prime[i]*prime[i]<=n;++i)
    {
        if(x%prime[i]==0)
        {
            res.push_back(prime[i]);
            while(x%prime[i]==0) x/=prime[i];
        }
    }
    if(x>1) res.push_back(x);
    return res;
}
vint primed[N],val[N*12];
int tmp_p[N*12],cntp;
int get_rnk(int x)
{
    return lower_bound(tmp_p+1,tmp_p+cntp+1,x)-tmp_p;
}
struct seg
{
    struct node
    {
        int l,r,maxx;
        node(int _l=0,int _r=0,int _maxx=0)
        {
            l=_l,r=_r,maxx=_maxx;
        }
    };
    vector<node> tr;
    #define ls(p) p<<1
    #define rs(p) p<<1|1
    #define l(p) tr[p].l
    #define r(p) tr[p].r
    #define maxx(p) tr[p].maxx
    seg(int n=0)
    {
        tr.resize(n<<2);
    }
    void pushup(node &res,node l,node r)
    {
        res.maxx=max(l.maxx,r.maxx);
    }
    void pushup(int p)
    {
        pushup(tr[p],tr[ls(p)],tr[rs(p)]);
    }
    void build(int p,int l,int r)
    {
        l(p)=l,r(p)=r,maxx(p)=-INF;
        if(l==r) return;
        int mid=(l+r)>>1;
        build(ls(p),l,mid),build(rs(p),mid+1,r);
        pushup(p);
    }
    void update(int p,int pos,int k)
    {
        if(l(p)==pos&&r(p)==pos)
        {
            maxx(p)=max(k,maxx(p));return;
        }
        int mid=(l(p)+r(p))>>1;
        if(mid>=pos) update(ls(p),pos,k);
        else update(rs(p),pos,k);
        pushup(p);
    }
    node query(int p,int l,int r)
    {
        if(r<l) return node(0,0,-INF);
        if(l<=l(p)&&r(p)<=r)
        {
            return tr[p];
        }
        int mid=(l(p)+r(p))>>1;
        if(mid>=r) return query(ls(p),l,r);
        else if(mid<l) return query(rs(p),l,r);
        else
        {
            node res;
            pushup(res,query(ls(p),l,r),query(rs(p),l,r));
            return res;
        }
    }
};
vector<seg> t;
signed main()
{
    #ifndef ONLINE_JUDGE
    freopen("in.txt","r",stdin);
    #endif
    init(1e5);
    n=read();
    for(int i=1;i<=n;++i) a[i]=read(),primed[i]=dec_num(a[i]);
    for(int i=1;i<=n;++i)
    {
        for(auto j:primed[i])
        {
            tmp_p[++cntp]=j;
        } 
    }
    sort(tmp_p+1,tmp_p+cntp+1);
    cntp=unique(tmp_p+1,tmp_p+cntp+1)-tmp_p-1;
    t.resize(cntp+2);
    for(int i=1;i<=n;++i)
    {
        for(auto j:primed[i])
        {
            val[get_rnk(j)].push_back(a[i]);
        }
    }
    for(int i=1;i<=cntp;++i)
    {
        sort(all(val[i]));
        val[i].erase(unique(all(val[i])),val[i].end());
        t[i]=seg(val[i].size());
        t[i].build(1,1,val[i].size());
    }
    fill(dp,dp+n+1,-INF);
    dp[0]=0;//dp[i] 考虑[1-i]最多分成几段
    for(int i=1;i<=n;++i)
    {
        for(auto j:primed[i])
        {
            int p=get_rnk(j);
            int pos=lower_bound(all(val[p]),a[i])-val[p].begin()+1;
            if(pos>1)
            {
                seg::node res=t[p].query(1,1,pos-1);
                if(res.maxx!=-INF)
                {
                    dp[i]=max(res.maxx+1,dp[i]);
                }
            }
        }
        for(auto j:primed[i])
        {
            int p=get_rnk(j);
            t[p].update(1,lower_bound(all(val[p]),a[i])-val[p].begin()+1,dp[i-1]);
        }
    }
    cout<<(max(dp[n],-1))<<endl;
    #ifndef ONLINE_JUDGE
    fprintf(stderr,"%f\n",1.0*clock()/CLOCKS_PER_SEC);
    #endif
    return 0;
}
```
