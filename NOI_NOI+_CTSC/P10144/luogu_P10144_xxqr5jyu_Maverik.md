令 $T=2L$。

可以直观感受到 $T$ 分成 $O(n)$ 个有效段，因为我们只关心相邻两个数关于 $T$ 的相对距离，所以界点会是 $2a_i$ 或者 $a_i+a_{i+1}$。

有 $O(n^2)$ 暴力，设 $f(t,i,0/1)$ 表示 $T=t$ 时，不反转/反转 $i$ 为右端点时拓展的最大距离。

1. $a_i<a_{i+1},f(t,i,0)\to f(t,i+1,0)$
2. $a_i>a_{i+1},f(t,i,1)\to f(t,i+1,1)$
3. $a_i+a_{i+1}<T,f(t,i,0)\to f(t,i+1,1)$
4. $a_i+a_{i+1}>T,f(t,i,0)\to f(t,i+1,1)$

前面两种转移是固定的，后面两种转移关于 $T$ 只最多分成三段。

转移可以用 max-add 矩乘表示，考虑按照下标做扫描线，线段树维护每一项 $T$ 的 $f$ 矩阵。转移时区间乘矩阵就好了。

复杂度 $O(w^3 n\log n)$ 。


$w=3$ 比较好写没什么细节，有点卡常。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
inline void cmax(ll &x,const ll &y){ if(y>x) x=y; }
const int maxn=1e6+10;
const ll inf=0x3f3f3f3f3f3f3f3f;

inline namespace source {
    typedef long long int llong;
    typedef unsigned long long int ullong;
    template <typename T, enable_if_t<is_unsigned<T>::value, void**> = nullptr>
      constexpr T __lg(T const x)
      { return CHAR_BIT * sizeof(T) - 1 - __builtin_clz(x); }
    template <typename T, enable_if_t<is_unsigned<T>::value, void**> = nullptr>
      constexpr T lowbit(T const x) { return x & -x; }
    template <typename T>
      constexpr T& cmin(T &a, T const &b) { return a = min(a, b); }
    template <typename T>
      constexpr T& cmax(T &a, T const &b) { return a = max(a, b); }
    template <typename T>
      constexpr pair<T&, T&> cminmax(T &a, T &b)
      { return pair<T&, T&>(a, b) = minmax(T(a), T(b)); }
    inline namespace io {
      class Scanner {
        FILE* const stream; char buffer[BUFSIZ];
        char *head = buffer, *tail = buffer;
        void flush() {
          assert(head == tail), head = tail = buffer;
          tail += fread(buffer, sizeof(char), BUFSIZ, stream);
        }
      public:
        Scanner(FILE* const stream = stdin) : stream(stream) {}
        Scanner(const char* const filename) : stream(fopen(filename, "r")) {}
        ~Scanner() { fclose(stream); }
        char getc() {
          if (head == tail) flush();
          return head == tail ? EOF : *head++;
        }
        template <typename T, enable_if_t<is_unsigned<T>::value, void**> = nullptr>
          T get() {
            char ch;
            while (!isgraph(ch = getc()) && ch != EOF);
            assert(isdigit(ch)); T res(0);
            while (isdigit(ch)) res = res * 10 + (ch - '0'), ch = getc();
            return res;
          }
        template <typename T, enable_if_t<is_signed<T>::value, void**> = nullptr>
          T get() {
            char ch;
            while (!isgraph(ch = getc()) && ch != EOF);
            int const sign(ch == '-' ? ch = getc(), -1 : +1);
            assert(isdigit(ch)); T res(0);
            while (isdigit(ch)) res = res * 10 + sign * (ch - '0'), ch = getc();
            return res;
          }
        template <typename T>
          void read(T &value) { value = get<T>(); }
        template <typename T, typename ...U>
          void read(T &value, U &...args)
          { read(value), read(args...); }
        template <typename T>
          void read_each(T* const begin, T* const end)
          { for (T* i(begin); i != end; ++i) read(*i); }
      };
      class Printer {
        FILE* const stream; char buffer[BUFSIZ], *ptr = buffer;
        void flush() {
          uint const tmp(fwrite(buffer, sizeof(char), ptr - buffer, stream));
          assert(ptr - buffer == tmp), ptr = buffer;
        }
      public:
        Printer(FILE* const stream = stdout) : stream(stream) {}
        Printer(const char* const filename) : stream(fopen(filename, "w")) {}
        ~Printer() { flush(), fclose(stream); }
        void putc(char const ch) {
          if (ptr - buffer == BUFSIZ) flush();
          *ptr++ = ch;
        }
        void puts(const char *s) { while (*s) putc(*s++); putc('\n'); }
        template <typename T, enable_if_t<is_unsigned<T>::value, void**> = nullptr>
          void write(T value) {
            static char stk[CHAR_BIT * sizeof(T)], *top(stk);
            while (*top++ = value % 10 + '0', value /= 10);
            while (putc(*--top), top != stk);
          }
        template <typename T, enable_if_t<is_signed<T>::value, void**> = nullptr>
          void write(T value) {
            if (value < 0) putc('-');
            static char stk[CHAR_BIT * sizeof(T)], *top(stk);
            while (*top++ = abs(value % 10) + '0', value /= 10);
            while (putc(*--top), top != stk);
          }
        template <typename T>
          void writeln(T const value) { write(value), putc('\n'); }
        template <typename T, typename ...U>
          void write(T const value, U const ...args)
          { write(value), putc(' '), write(args...); }
        template <typename ...T>
          void writeln(T const ...args)
          { write(args...); putc('\n'); }
        template <typename T>
          void write_each(T* const begin, T* const end) {
            for (T* i(begin); i != end; ++i) write(*i), putc(' ');
            putc('\n');
          }
      };
    }
  }


int n;
ll a[maxn];

struct Vector{ ll c[3]; int N=1,M=3; };
struct Matrix{ ll c[3][3]; int N=3,M=3; };
inline Vector operator * (const Vector&A,const Matrix&B)
{
    Vector res; memset(res.c,0xcf,sizeof(res.c));
    cmax(res.c[0],A.c[0]+B.c[0][0]);
    cmax(res.c[0],A.c[1]+B.c[1][0]);
    cmax(res.c[0],A.c[2]+B.c[2][0]);

    cmax(res.c[1],A.c[0]+B.c[0][1]);
    cmax(res.c[1],A.c[1]+B.c[1][1]);
    cmax(res.c[1],A.c[2]+B.c[2][1]);

    cmax(res.c[2],A.c[0]+B.c[0][2]);
    cmax(res.c[2],A.c[1]+B.c[1][2]);
    cmax(res.c[2],A.c[2]+B.c[2][2]);
    return res;
}
inline Matrix operator * (const Matrix&A,const Matrix&B)
{
    Matrix res; memset(res.c,0xcf,sizeof(res.c));

    cmax(res.c[0][0],max({A.c[0][0]+B.c[0][0],A.c[0][2]+B.c[2][0],A.c[0][1]+B.c[1][0]}));
    cmax(res.c[0][1],max({A.c[0][0]+B.c[0][1],A.c[0][1]+B.c[1][1],A.c[0][2]+B.c[2][1]}));

    cmax(res.c[1][0],max({A.c[1][0]+B.c[0][0],A.c[1][1]+B.c[1][0],A.c[1][2]+B.c[2][0]}));
    cmax(res.c[1][1],max({A.c[1][0]+B.c[0][1],A.c[1][1]+B.c[1][1],A.c[1][2]+B.c[2][1]}));

    cmax(res.c[2][0],max({A.c[2][0]+B.c[0][0],A.c[2][1]+B.c[1][0],A.c[2][2]+B.c[2][0]}));
    cmax(res.c[2][1],max({A.c[2][0]+B.c[0][1],A.c[2][1]+B.c[1][1],A.c[2][2]+B.c[2][1]}));
    cmax(res.c[2][2],max({A.c[2][0]+B.c[0][2],A.c[2][1]+B.c[1][2],A.c[2][2]+B.c[2][2]}));
    return res;
}


#define ls (p<<1)
#define rs (p<<1|1)
#define mid ((t[p].l+t[p].r)>>1)
struct node{ int l,r; }t[maxn<<2];
Matrix tag[maxn<<2];
Vector mat[maxn<<2];
bool gtag[maxn<<2];
inline void pushup(int p)
{
    mat[p].c[0]=max(mat[ls].c[0],mat[rs].c[0]);
    mat[p].c[1]=max(mat[ls].c[1],mat[rs].c[1]);
    mat[p].c[2]=0;
}
inline void build(int p,int l,int r)
{
    t[p]={l,r},mat[p].c[0]=mat[p].c[1]=mat[p].c[2]=0;
    if(l==r) return;
    build(ls,l,mid),build(rs,mid+1,r);
}
inline void updata(int p,const Matrix&Mat)
{
    mat[p]=mat[p]*Mat;
    if(!gtag[p]) tag[p]=Mat; else tag[p]=tag[p]*Mat;
    gtag[p]=true;
}
inline void pushdown(int p)
{ if(gtag[p]) updata(ls,tag[p]),updata(rs,tag[p]),gtag[p]=false; }
inline void modify(int p,int l,int r,const Matrix&Mat)
{
    if(l>r) return;
    if(l<=t[p].l && t[p].r<=r) return updata(p,Mat);
    pushdown(p);
    if(l<=mid) modify(ls,l,r,Mat);
    if(r>mid) modify(rs,l,r,Mat);
    pushup(p);
}
inline ll Q(){ return max(mat[1].c[0],mat[1].c[1]); }
#undef mid

inline ll G(bool opt){ return opt?1ll:-inf; }
inline void solve()
{
    Scanner scanner; Printer printer;
    scanner.read(n);
    for(int i=1;i<=n;i++) scanner.read(a[i]),a[i]*=2;
    vector<ll>lsh;
    for(int i=1;i<=n;i++) lsh.push_back(2*a[i]-1);
    for(int i=1;i<n;i++) lsh.push_back(a[i]+a[i+1]-1);
    sort(lsh.begin(),lsh.end());
    lsh.erase(unique(lsh.begin(),lsh.end()),lsh.end());
    int Siz=lsh.size();
    ll ans=0;
    build(1,0,Siz-1);
    Matrix base;
    for(int i=1;i<n;i++)
    {
        base.c[0][0]=G(a[i]<a[i+1]),base.c[0][1]=-inf,          base.c[0][2]=-inf;
        base.c[1][0]=-inf,          base.c[1][1]=G(a[i]>a[i+1]),base.c[1][2]=-inf;
        base.c[2][0]=0,             base.c[2][1]=0,             base.c[2][2]=0;

        ll div=a[i]+a[i+1];
        int pos=lower_bound(lsh.begin(),lsh.end(),div)-lsh.begin(),v1,v2;
        if(lsh[pos]==div) modify(1,pos,pos,base),v1=pos-1,v2=pos+1;
        else v1=pos-1,v2=pos;
        base.c[0][1]=-inf,base.c[1][0]=1,modify(1,0,v1,base);
        base.c[0][1]=1,base.c[1][0]=-inf,modify(1,v2,Siz-1,base);
        ans+=Q();
    }
    printer.writeln(ans);
}
signed main()
{
    solve();
}
```
