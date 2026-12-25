$(n^2+q) \log n$ 非常简单。

首先我们先用摩尔投票将问题转化为矩形加上一个交换半群信息，最后查询每个位置的信息。

我们直接照搬 [rprmq1](/problem/P6109) 的思路，对行做一个猫树分治，将每个矩形挂到它被首次切开的地方。因为它被切开了，它肯定经过此次分治的中间，然后从两侧向中间分别做一个扫描线，它的存在时间肯定是一个后缀，所以直接用线段树做区间修改就行。

扫的时候，因为要查询所有位置的值，直接将线段树所有标记下传到叶子，然后把叶子处的值贡献到答案上即可。

验证答案是否是绝对众数可以对每种颜色分别扫描线。

没卡常轻松最优解。

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int Spp{1<<20},S2{1<<20};
char buf[Spp],*p1,*p2,buf2[S2],*l2=buf2,_st[22];
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,Spp,stdin),p1==p2)?EOF:*p1++)
#define putchar(c) (l2==buf2+S2&&(fwrite(buf2,1,S2,stdout),l2=buf2),*l2++=(c))
template <typename T>
void read(T &x) {
    char c;int f{1};
    do x=(c=getchar())^48;
    while (!isdigit(c)&&c!='-');
    if (x==29) f=-1,x=0;
    while (isdigit(c=getchar()))
        x=(x*10)+(c^48);
    x*=f;
}
template <typename T,typename ...Args>
void read(T& x,Args&... args) {read(x);read(args...);}
template<typename T>
void write(T x,char c='\n') {
    if (x<0) putchar('-'),x*=-1;
    int tp=0;
    do _st[++tp]=x%10; while (x/=10);
    while (tp) putchar(_st[tp--]+'0');
    putchar(c);
}
struct OI{~OI(){fwrite(buf2,1,l2-buf2,stdout);}}oi;
constexpr int N(5e5),M{1000};
struct rect {
    int l,r,u,d;
} a[N+5];
int n,k;
using LL=long long;
struct info {
    int c;LL k,k2;
    info &operator+=(info b) {
        if (c==b.c) k+=b.k;
        else if (b.k>k) c=b.c,k=b.k-k;
        else k-=b.k;
        k2+=b.k2;
        return *this;
    }
} b[N+5],w[M+5][M+5],T[M*2+5];
vector<int> rec[N+5];
void solve(int L,int R,vector<int> &v) {
    if (L>R||v.empty()) return;
    int mid{L+R>>1};
    vector<int> ll,rr;
    for (int i{L};i<=R;++i) rec[i].clear();
    for (auto w:v)
        if (a[w].r>=mid&&a[w].l<=mid+1) {
            if (a[w].l<=mid) rec[a[w].l].push_back(w);
            if (a[w].r>mid) rec[a[w].r].push_back(w);
        } else if (a[w].r>=mid) rr.push_back(w);
        else ll.push_back(w);
    v.clear();v.shrink_to_fit();
    for (int i{1};i<2*n;++i) T[i]={0,0,0};
    for (int i{L};i<=mid;++i) {
        for (auto j:rec[i]) {
            for (int l{a[j].u+n-1},r{a[j].d+n-1};l<=r;l>>=1,r>>=1) {
                if (l&1) T[l++]+=b[j];
                if (~r&1) T[r--]+=b[j];
            }
        }
        for (int j{1};j<n;++j) T[j<<1]+=T[j],T[j<<1|1]+=T[j],T[j]={0,0,0};
        for (int j{n};j<2*n;++j) w[i][j-n+1]+=T[j];
    }
    for (int i{1};i<2*n;++i) T[i]={0,0,0};
    for (int i{R};i>mid;--i) {
        for (auto j:rec[i]) {
            for (int l{a[j].u+n-1},r{a[j].d+n-1};l<=r;l>>=1,r>>=1) {
                if (l&1) T[l++]+=b[j];
                if (~r&1) T[r--]+=b[j];
            }
        }
        for (int j{1};j<n;++j) T[j<<1]+=T[j],T[j<<1|1]+=T[j],T[j]={0,0,0};
        for (int j{n};j<2*n;++j) w[i][j-n+1]+=T[j];
    }
    solve(L,mid,ll);
    solve(mid+1,R,rr);
}
LL t[N+5];
void add(int x,LL k) {
    while (x<=n) {
        t[x]+=k;
        x+=x&-x;
    }
}
LL qry(int x) {
    LL ans{0};
    while (x) {
        ans+=t[x];
        x&=x-1;
    }
    return ans;
}
void mod(int l,int r,LL k) {
    add(l,k);
    add(r+1,-k);
}
vector<tuple<int,int,int>> ms[N+5];
LL ret[M+5][M+5];
int main() {
    read(n,k);
    vector<int> v(k);
    for (int i{1};i<=k;++i) {
        read(a[i].l,a[i].u,a[i].r,a[i].d);
        read(b[i].c,b[i].k);
        b[i].k2=b[i].k;
        v[i-1]=i;
    }
    solve(1,n,v);
    for (int i{1};i<=k;++i) {
        ms[b[i].c].emplace_back(a[i].l,0,i);
        ms[b[i].c].emplace_back(a[i].r+1,0,i);
    }
    for (int i{1};i<=n;++i)
        for (int j{1};j<=n;++j)
            if (w[i][j].k)
                ms[w[i][j].c].emplace_back(i,1,j);
    for (int i{1};i<=k;++i) {
        sort(ms[i].begin(),ms[i].end());
        for (auto [x,op,y]:ms[i])
            if (!op) mod(a[y].u,a[y].d,b[y].k),b[y].k*=-1;
            else ret[x][y]=qry(y);
    }
    for (int i{1};i<=n;++i) {
        for (int j{1};j<=n;++j)
            if (w[i][j].k&&ret[i][j]*2>w[i][j].k2) write(w[i][j].c,' ');
            else write(-1,' ');
        putchar('\n');
    }
    return 0;
}
```
