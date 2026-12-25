$O((n+m)q/w+q\sqrt{q})$ 非常简单。

对时间轴分块，所有涉及修改操作的点先不管，我们来看看怎么做。

考虑维护 $f(x,i)$ 表示图上的点 $x$ 是否能从询问 $x_i$ 到达，且 $l_i\le a_x\le r_i$。这个 bitset 轻松维护：在 DAG 上递推出第一类限制，扫描线维护第二类限制，然后按位与。

然后按照 $b_x$ 从大到小枚举，每次把 $f(x,i)$ 为真且之前没有填答案的答案填成当前结点。

然后我们发现交换 $a$ 很容易，你把 $a_x$ 每个被修改的版本都放进扫描线里就完了。

交换 $b$ 的话，你对于每个询问，枚举所有被修改过的 $b_x$ 检查可达性即可。这部分由于时间轴分块是 $O(q\sqrt{q})$。

感觉不太能过，洛谷都 7s 多了。

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int Spp{1<<20};
char buf[Spp],*p1,*p2,buf1[Spp],*p3{buf1},_st[22];
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,Spp,stdin),p1==p2)?EOF:*p1++)
#define putchar(c) ((p3==buf1+Spp&&(fwrite(buf1,1,Spp,stdout),p3=buf1)),*p3++=(c))
template <typename T>
void read(T &x) {
    char c;int f{1};
    do x=((c=getchar())-'0');
    while (!isdigit(c)&&c!='-');
    if (c=='-') f=-1,x=0;
    while (isdigit(c=getchar()))
        x=x*10+(c-'0');
    x*=f;
}
template <typename T,typename ...Args>
void read(T &x,Args &...args) { read(x);read(args...); }
template <typename T>
inline void write(T x,char c='\n') {
    if (x<0) putchar('-'),x=-x;
    if (!x) putchar('0');
    else {
        int tp{0};
        while (x) _st[tp++]=x%10+'0',x/=10;
        while (tp--) putchar(_st[tp]);
    }
    putchar(c);
}
struct OI { ~OI(){ fwrite(buf1,1,p3-buf1,stdout); } } IO;
constexpr int N(1e5),M(2e5),B{317*10},O{(B+31)/32};
constexpr unsigned Z(UINT_MAX);
vector<int> e[N+5];
int a[N+5],b[N+5],lst[N+5];
struct oper {
    int op,x,y,z;
} Q[B+5];
bool chg[N+5];
int nn=O;
using bits=bitset<B+5>;
bits t[N+5],cv[N+5],pr[B+5],sf[B+5];
vector<tuple<int,int,int>> o[N+5];
vector<int> sw[N+5],swt[B+5];
int ib[N+5],ans[B+5];
int main() {
    freopen("recall.in","r",stdin);
    freopen("recall.out","w",stdout);
    pr[0].set();
    sf[B+1].set();
    for (int i{1};i<=B;++i) pr[i]=pr[i-1],pr[i].reset(i);
    for (int i{B};i>=1;--i) sf[i]=sf[i+1],sf[i].reset(i);
    int T;read(T,T);
    while (T--) {
        int n,m,q;read(n,m,q);
        while (m--) {
            int u,v;read(u,v);
            e[v].push_back(u);
        }
        for (int i{1};i<=n;++i) read(a[i]);
        for (int i{1};i<=n;++i) read(b[i]);
        int bls(B);
        for (int i{1};i<=q;i+=bls) {
            int bl{min(bls,q-i+1)};
            for (int j{1};j<=n;++j) o[j].clear(),sw[j].clear(),t[j].reset(),cv[j].reset();
            fill_n(lst+1,n,0);
            fill_n(chg+1,n,0);
            for (int j{1};j<=bl;++j) {
                read(Q[j].op,Q[j].x,Q[j].y);
                if (Q[j].op==3) {
                    read(Q[j].z);
                    sw[Q[j].y].push_back(j);
                    sw[Q[j].z+1].push_back(j);
                    t[Q[j].x].set(j);
                } else if (Q[j].op==2) chg[Q[j].x]=chg[Q[j].y]=true;
                else {
                    auto [op,x,y,z]{Q[j]};
                    o[a[x]].emplace_back(x,lst[x]+1,j);
                    o[a[y]].emplace_back(y,lst[y]+1,j);
                    lst[x]=lst[y]=j;
                    swap(a[x],a[y]);
                }
            }
            for (int j{1};j<=n;++j)
                if (lst[j]!=bl) o[a[j]].emplace_back(j,lst[j]+1,bl);
            bits cur;cur.reset();
            for (int j{1};j<=n;++j) {
                for (auto v:sw[j]) cur.flip(v);
                for (auto [id,l,r]:o[j])
                    cv[id]|=cur&pr[l-1]&sf[r+1];
            }
            int cnt{0};
            for (int j{1};j<=n;++j) {
                for (auto k:e[j]) t[j]|=t[k],++cnt;
                ib[b[j]]=j;
            }
            for (int j{1};j<=n;++j) {
                for (int k:e[j]) {
                    t[j]|=t[k],++cnt;
                    if (cnt==2e5) break;
                }
            }
            cur=~pr[bl];
            fill_n(ans+1,bl,0);
            for (int j{n};j>=1;--j) {
                int u{ib[j]};
                t[u]&=cv[u];
                if (!chg[u]) {
                    t[u]&=cur;
                    for (int k{t[u]._Find_first()};k<t[u].size();k=t[u]._Find_next(k))
                        ans[k]=j;
                    cur^=t[u];
                } else {
                    for (int k{t[u]._Find_first()};k<t[u].size();k=t[u]._Find_next(k))
                        swt[k].push_back(u);
                }
            }
            for (int j{1};j<=bl;++j) {
                if (Q[j].op==2) swap(b[Q[j].x],b[Q[j].y]);
                else if (Q[j].op==3) {
                    for (auto v:swt[j])
                        ans[j]=max(ans[j],b[v]);
                }
            }
            for (int j{1};j<=bl;++j)
                if (Q[j].op==3) write(ans[j]),swt[j].clear();
        }
        for (int i{1};i<=n;++i) e[i].clear();
    }
    return 0;
}
```
