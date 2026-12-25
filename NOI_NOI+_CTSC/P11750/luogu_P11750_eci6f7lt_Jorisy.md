大力卡常 ooo。

下面令 $m$ 个给定的区间为「关键区间」，$q$ 个询问的区间为「询问区间」。

看到出现次数，考虑根号分治。设 $c_k=\sum\limits_{i=1}^n[a_i=k]$。

- $c_k>\sqrt n$，此时最多只有 $\sqrt n$ 个 $k$ 满足这样的要求。

  对于这种情况，将每个询问 $(l,r,k)$ 挂在 $k$ 上，枚举所有符合要求的 $k$，直接前缀和处理每个关键区间内 $k$ 的出现次数，然后 $O(m)$ 分块预处理每个块内的最大值，这样每次询问可以做到 $O(\sqrt m)$。总时间复杂度为 $O((n+m)\sqrt n+q\sqrt m)$。

- $c_k\le\sqrt n$，这种情况比较难处理。

  考虑将每个询问 $(l,r,k)$ 挂在 $k$ 出现的所有位置上。然后从 $1$ 到 $n$ 扫描线，设当前扫到 $i$。

  考虑维护一个激活关键区间的序列 $b$，初始全 $0$。若一个关键区间满足 $i\in[l_j,r_j]$，则将这个区间激活，在 $b$ 上体现为执行 $b_j\gets r_j$。然后处理每个挂在 $i$ 上的询问区间 $[l,r]$，查询 $r_{\max}=\max\limits_{j=l}^r\{b_j\}$。若 $r_{\max}\ge i$，那么代表着该询问的答案至少可以更新为 $[i,r_{\max}]$ 中 $k$ 的出现次数。

  然后得到的这个 $r_{\max}$ 再在 $k$ 出现的所有位置构成的序列上二分一下就可以的得到当前询问得到的 $k$ 的出现次数，就可以更新答案。可以发现我们这样更新答案一定是可以取到最终答案的。

  对于每种 $k$ 来说，其每个位置都要询问。如果用线段树维护 $b$，那么可以做到的时间复杂度为 $O(m\log m+q\sqrt n(\log m+\log\sqrt n))$，这不太能要。

  $b_j\gets r_j$ 可以看作 $b_j\gets\max(b_j,r_j)$，所以考虑维护 st 表进行更新。但直接暴力更新肯定没道理。
  将 $b$ 分块，维护块内以及块间的 st 表。那么对于块内，如果需要修改维护 $[p,p+2^d)$ 的最大值的位置，则必然满足 $p\le j<p+2^d$，即 $j-2^d<p\le j$。也就是一种 $d$ 的贡献至多为 $2^d$，所以总贡献为 $O(\sum 2^d)=O(2^{\log\sqrt m})=O(\sqrt m)$。块间是同理的。这样就是修改 $O(\sqrt m)$，查询 $O(1)$。

  那么这样时间复杂度就变成 $O(m\sqrt m+q\sqrt n\log\sqrt n)$。

剩余的工夫就是大力卡常了。可以详见代码。

```cpp
#include<bits/stdc++.h>
#define N 200005
#define B 500
#define ll long long
#define mod 
using namespace std;

namespace FastIO {
    char buf[1 << 21], buf2[1 << 21], a[20], *p1 = buf, *p2 = buf, hh = '\n';
    int p, p3 = -1; 
    void read() {}
    void print() {} 
    inline int getc() { 
        return p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++;
    }
    inline void flush() {
        fwrite(buf2, 1, p3 + 1, stdout), p3 = -1;
    }
    template <typename T, typename... T2>
    inline void read(T &x, T2 &...oth) {
        int f = 0;
        x = 0;
        char ch = getc();
        while (!isdigit(ch)) {
            if (ch == '-') f = 1;
            ch = getc();
        }
        while (isdigit(ch)) {
            x = x * 10 + ch - 48;
            ch = getc();
        }
        x = f ? -x : x;
        read(oth...);
    }
    template <typename T, typename... T2>
    inline void print(T x, T2... oth) { 
        if (p3 > 1 << 20)            
            flush();
        if (x < 0)
            buf2[++p3] = 45, x = -x;
        do {
            a[++p] = x % 10 + 48;
        } while (x /= 10);
        do {
            buf2[++p3] = a[p];
        } while (--p);
        buf2[++p3] = hh;
        print(oth...);
    }
}
#define read FastIO::read
#define print FastIO::print

struct sqrtech{
    int n,bel[N],posl[N/B+5],posr[N/B+5],a[N],pre[N],suf[N];

    void build(int n0,int *a0)
    {
        n=n0;
        for(int i=1;i<=n;i++)
        {
            a[i]=a0[i];
            bel[i]=(i-1)/B+1;
            if(bel[i]!=bel[i-1]) posl[bel[i]]=i;
            posr[bel[i]]=i;
        }
        for(int i=1;i<=n;i++) pre[i]=i>1&&bel[i]==bel[i-1]?max(pre[i-1],a[i]):a[i];
        for(int i=n;i;i--) suf[i]=i<n&&bel[i]==bel[i+1]?max(suf[i+1],a[i]):a[i];
    }

    int qry(int l,int r)
    {
        if(bel[l]==bel[r])
        {
            int res=0;
            for(int i=l;i<=r;i++) res=max(res,a[i]);
            return res;
        }
        int res=suf[l];
        for(int i=bel[l]+1;i<bel[r];i++) res=max(res,pre[posr[i]]);
        res=max(res,pre[r]);
        return res;
    }
}sqt;
struct sqrtb{
    #define K 10
    int n,m,a[N],bel[N],lg[N],posl[N/B+5],posr[N/B+5],maxb[N/B+5],sto[K][N/B+5],sti[N/B+5][K][B+5];

    void init(int n0)
    {
        n=n0;
        for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
        for(int i=1;i<=n;i++)
        {
            bel[i]=(i-1)/B+1;
            if(!posl[bel[i]]) posl[bel[i]]=i;
            posr[bel[i]]=i;
        }
        m=bel[n];
    }

    void mdf(int x,int d)
    {
        a[x]=d;
        int b=bel[x];
        x-=posl[b];
        int len=posr[b]-posl[b]+1;
        for(int j=0;j<K;j++)
        {
            for(int i=max(0,x-(1<<j)+1);i<=x&&i+(1<<j)-1<len;i++)
            {
                sti[b][j][i]=max(sti[b][j][i],d);
            }
        }
        if(maxb[b]<d)
        {
            maxb[b]=d;
            for(int j=0;j<K;j++)
            {
                for(int i=max(1,b-(1<<j)+1);i<=b&&i+(1<<j)-1<=m;i++)
                {
                    sto[j][i]=max(sto[j][i],d);
                }
            }
        }
    }

    int qryi(int b,int l,int r)
    {
        if(l>r) return 0;
        int x=l-posl[b],y=x+r-l,p=lg[r-l+1];
        return max(sti[b][p][x],sti[b][p][y-(1<<p)+1]);
    }

    int qry(int l,int r)
    {
        if(bel[l]==bel[r]) return qryi(bel[l],l,r);
        int res=max(qryi(bel[l],l,posr[bel[l]]),qryi(bel[r],posl[bel[r]],r));
        int x=bel[l]+1,y=bel[r]-1;
        if(x<=y)
        {
            int p=lg[y-x+1];
            res=max({res,sto[p][x],sto[p][y-(1<<p)+1]});
        }
        return res;
    }
}st;
struct node{
    int l,r,id;
}ivl[N];
struct edge{
    int to,nxt;
}e[N];
int tot,hd[N];
void add(int u,int v){e[++tot]={v,hd[u]};hd[u]=tot;}
vector<node>veco[N],veci[N];
vector<int>vec[N];
int n,m,q,a[N],ans[N],pos[N],sum[N],cnto[N];

int main()
{
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    read(n,m,q);
    for(int i=1;i<=n;i++)
    {
        read(a[i]);
        vec[a[i]].push_back(i);
    }
    for(int i=1;i<=m;i++)
    {
        int l,r;
        read(l,r);
        ivl[i]={l,r,i};
        add(l,i);
    }
    for(int i=1;i<=q;i++)
    {
        int l,r,k;
        read(l,r,k);
        if(vec[k].size()>B) veco[k].push_back({l,r,i});
        else veci[k].push_back({l,r,i});
    }
    for(int i=1;i<=n;i++)
    {
        if(vec[i].size()<=B) continue;
        fill(sum+1,sum+n+1,0);
        for(auto j:vec[i]) sum[j]=1;
        for(int j=1;j<=n;j++) sum[j]+=sum[j-1];
        for(int j=1;j<=m;j++)
        {
            auto [l,r,id]=ivl[j];
            cnto[j]=sum[r]-sum[l-1];
        }
        sqt.build(m,cnto);
        for(auto [l,r,id]:veco[i]) ans[id]=sqt.qry(l,r);
    }
    st.init(m);
    for(int i=1;i<=n;i++)
    {
        for(int j=hd[i];j;j=e[j].nxt) st.mdf(e[j].to,ivl[e[j].to].r);
        int x=a[i];
        if(vec[x].size()>B||vec[x].empty()) continue;
        while(pos[x]<vec[x].size()&&vec[x][pos[x]]<i) pos[x]++;
        for(auto [l,r,id]:veci[x])
        {
            int maxr=st.qry(l,r);
            // cerr<<i<<':'<<l<<','<<r<<' '<<maxr<<'\n';
            if(maxr<i) continue;
            ans[id]=max(ans[id],(int)(upper_bound(vec[x].begin()+pos[x],vec[x].end(),maxr)-vec[x].begin())-pos[x]);
        }
    }
    for(int i=1;i<=q;i++) print(ans[i]);
    FastIO::flush();
    return 0;
}
```
