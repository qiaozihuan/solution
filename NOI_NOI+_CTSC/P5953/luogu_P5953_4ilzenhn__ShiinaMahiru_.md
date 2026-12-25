一个题解区似乎没有的做法。

考虑如何算出每个点被覆盖的次数，发现可以通过求出每种颜色的矩形并，然后通过差分求出。详细地，我们求出每个颜色的矩形并在 $y$ 方向从 $0$ 变成 $1$ 和从 $1$ 变成 $0$ 的位置，然后在 $x$ 方向扫描线求出次数。发现矩形并可以通过扫描线求出，且由于所有操作的长度都是 $x$，所以每个矩形最多贡献 $2$ 段，所以总段数是 $\mathrm O(nm)$ 的。

然后次数其实可以通过二维差分求出，于是总的复杂度为 $\mathrm O(nm \log m)$。由于我的问题，常数写大了，导致卡了一段时间。

```cpp
#include <bits/stdc++.h>
#define llong long long
#define N 3005
#define M 20000007
using namespace std;

namespace IO{
    #define bs (1<<26)
    char buf1[bs], buf2[bs], *p1 = buf1, *p2 = buf1, *p3 = buf2;
    #define gc() (p1==p2&&(p2=(p1=buf1)+fread(buf1,1,bs,stdin),p1==p2)?EOF:*p1++)
    #define pc(x) (p3==buf2+bs?(fwrite(buf2,1,bs,stdout),*(p3=buf2)++=x):*p3++=x)
    struct F{~F(){fwrite(buf2,1,p3-buf2,stdout);}} f;
    template<typename T>
    inline void read(T& x){
        x = 0; char ch = gc();
        while(ch < '0' || ch > '9') ch = gc();
        while(ch >= '0' && ch <= '9')
            x = (x<<3)+(x<<1)+(ch^48), ch = gc();
    }
    template<typename T, typename... Args>
    inline void read(T& x, Args&... y){
        return read(x), read(y...);
    }
    template<typename T>
    inline void write(T x){
        if(x == 0) return pc(48), void();
        int s[32], top = 0;
        while(x) s[++top] = x%10, x /= 10;
        while(top) pc(s[top--]^48);
        return;
    }
    inline void write(char x){
        return pc(x), void();
    }
    template<typename T, typename... Args>
    inline void write(T x, Args... y){
        return write(x), write(y...);
    }
}
using IO::read;
using IO::write;

int n, m, k, maxa;
int a[N][N], b[N][N];
int maxn; llong sum;

namespace Seg1{
    struct{int minn, tag;} seg[N<<2];
    #define ls(x) (x<<1)
    #define rs(x) (x<<1|1)
    #define mid ((l+r)>>1)
    __always_inline void pushup(int x){
        seg[x].minn = min(seg[ls(x)].minn, seg[rs(x)].minn);
        return;
    }
    __always_inline void addtag(int x, int k){
        return seg[x].minn += k, seg[x].tag += k, void();
    }
    __always_inline void pushdown(int x){
        if(!seg[x].tag) return;
        addtag(ls(x), seg[x].tag);
        addtag(rs(x), seg[x].tag);
        return seg[x].tag = 0, void();
    }
    inline void add(int L, int R, int d, int x = 1, int l = 1, int r = m-k+1){
        if(L <= l && R >= r) return addtag(x, d);
        pushdown(x);
        int orix = x;
        while(R <= mid || L > mid){
            if(R <= mid) x = ls(x), r = mid  ;
            else         x = rs(x), l = mid+1;
            if(L <= l && R >= r){
                addtag(x, d), x >>= 1;
                while(x >= orix) pushup(x), x >>= 1;
                return;
            }
            pushdown(x);
        }
        add(L, R, d, ls(x), l, mid), add(L, R, d, rs(x), mid+1, r);
        while(x >= orix) pushup(x), x >>= 1;
        return;
    }
    inline int findzero0(int L, int R, int x = 1, int l = 1, int r = m-k+1){
        if(seg[x].minn > 0) return -1;
        if(l == r) return l;
        pushdown(x);
        while(R <= mid || L > mid){
            if(R <= mid) x = ls(x), r = mid  ;
            else         x = rs(x), l = mid+1;
            if(seg[x].minn > 0) return -1;
            if(l == r) return l;
            pushdown(x);
        }
        if(l == r) return l;
        int res = findzero0(L, R, ls(x), l, mid);
        return res != -1 ? res : findzero0(L, R, rs(x), mid+1, r);
    }
    inline int findzero1(int L, int R, int x = 1, int l = 1, int r = m-k+1){
        if(seg[x].minn > 0) return -1;
        if(l == r) return r;
        pushdown(x);
        while(R <= mid || L > mid){
            if(R <= mid) x = ls(x), r = mid  ;
            else         x = rs(x), l = mid+1;
            if(seg[x].minn > 0) return -1;
            if(l == r) return l;
            pushdown(x);
        }
        int res = findzero1(L, R, rs(x), mid+1, r);
        return res != -1 ? res : findzero1(L, R, ls(x), l, mid);
    }
    #undef ls
    #undef rs
    #undef mid
}

struct Seg{int x, l, r, k; Seg() = default; Seg(int x, int l, int r, int k): x(x), l(l), r(r), k(k){}};
vector<int> col[100005];
Seg s1[M]; int cnt1;

#define min(x,y) (x<y?x:y)
#define max(x,y) (x>y?x:y)

int main(){
    read(n, m, k);
    for(int i = 1; i <= n; ++i)
        for(int j = 1; j <= m; ++j) read(a[i][j]);
    for(int i = 1; i <= n; ++i){
        for(int j = 1; j <= m; ++j){
            col[a[i][j]].push_back((i-1)*m+j);
            maxa = max(maxa, a[i][j]);
        }
    }
    for(int i = 1; i <= maxa; ++i){
        cnt1 = 0;
        for(int pos : col[i]){
            int x = (pos-1)/m+1, y = (pos-1)%m+1;
            s1[++cnt1] = {max(1, x-k+1),   max(1, y-k+1), min(m-k+1, y),  1};
            s1[++cnt1] = {min(n-k+2, x+1), max(1, y-k+1), min(m-k+1, y), -1};
        }
        assert(cnt1 < M);
        sort(s1+1, s1+cnt1+1, [&](const Seg& o1, const Seg& o2){return o1.x < o2.x || (o1.x==o2.x && o1.k>o2.k);});
        auto it = 1;
        for(int j = s1[it].x; j <= n-k+2; j = s1[it].x){
            while(it <= cnt1 && s1[it].x == j){
                if(s1[it].k == 1){
                    int lp = Seg1::findzero0(s1[it].l, s1[it].r);
                    if(lp != -1){
                        int rp = Seg1::findzero1(s1[it].l, s1[it].r);
                        ++b[j][lp], --b[j][rp+1];
                    }
                }
                Seg1::add(s1[it].l, s1[it].r, s1[it].k);
                if(s1[it].k == -1){
                    int lp = Seg1::findzero0(s1[it].l, s1[it].r);
                    if(lp != -1){
                        int rp = Seg1::findzero1(s1[it].l, s1[it].r);
                        --b[j][lp], ++b[j][rp+1];
                    }
                }
                ++it;
            }
            if(it > cnt1) break;
        }
    }
    for(int i = 1; i <= n; ++i){
        for(int j = 1; j <= m; ++j) b[i][j] += b[i][j-1];
        for(int j = 1; j <= m; ++j) b[i][j] += b[i-1][j], maxn = max(maxn, b[i][j]), sum += b[i][j];
    }
    write(maxn, ' ', sum);
    return 0;
}

```
