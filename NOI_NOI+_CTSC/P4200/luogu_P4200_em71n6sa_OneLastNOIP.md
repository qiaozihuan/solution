非常直觉的线段树。

首先把操作离线下来， 维护团结值是简单的，什么数据结构都能做。

因此我们着重考虑怎么维护士气值。因为一个位置的鸟士气值是相同的，所以可以用维护每个位置的士气值来做。对于每个位置，每只鸟都是时间轴上的一个区间，求某只鸟在这一段内的士气值时，我们求的是与这一段有交集的鸟的威武值最大值。然后一个似乎很经典的做法就是把鸟按照威武值从小到大排序，每处理一只鸟都在它对应的区间上做一次区间拍平操作，最终某点点值就是所有覆盖到它的区间的权值最大者。每个点开一颗动态开点线段树，维护区间拍平区间最大值即可。

维护士气值可以用类似的做法，只不过是区间加区间最大值。

因此第一种实现就是每个点开两颗线段树，修改完之后每个点再做查询即可。但是容易发现内存就炸了，可以获得[比暴力还低的分数](https://www.luogu.com.cn/record/276553275)。

于是只能把操作再次离线下来，按每个点处理，线段树用完之后直接释放。

代码：取得了 900ms+ 极速：

```cpp
# include <bits/extc++.h>
# define rep(i, a, b) for(int i = (a);i <= (b);i ++)
# define lop(i, a, b) for(int i = (a);i <  (b);i ++)
# define dwn(i, a, b) for(int i = (a);i >= (b);i --)
# define int64 long long
# define ___main signed main()
# define f64 double
# define f32 float
# define f128 long double
# define int128 __int128
# define i128 ((__int128)1)
# define int32 signed
# define un unsigned
# define int16 short
# define int8 char
# define ret return
# define inl inline
# define reg register
# define fn void
# define elif else if
# define pb push_back
# define pp pop_back
using std::cout;
using std::cin;
# define CASES() int T;cin >> T;while(T--)
# define FaILurEg(s) freopen(s".in","r",stdin);freopen(s".out","w",stdout)
#if defined(_MSC_VER)
#  define FORCE_INLINE __forceinline
#else
#  define FORCE_INLINE __attribute__((always_inline)) inline
#endif
namespace packin {
template<typename T>struct _Arr {T *arr;int size;
FORCE_INLINE T& operator [](int i) {ret arr[i];}};
template<typename T>FORCE_INLINE fn read(T &x) {cin >> x;}
template<typename T>FORCE_INLINE fn read(_Arr<T>a) {rep(i, 1, a.size) cin >> a.arr[i];}
template<typename T>FORCE_INLINE fn read(T *a, int siz) {rep(i, 1, siz) cin >> a[i];}
template<typename T, typename... Args>FORCE_INLINE void read(T &x, Args&... args) {read(x);read(args...);}
inline void print_impl(const char* s) {while (*s) {cout << *s++;}}
template<typename T, typename... Args>inline void print_impl(const char* s, const T& x, const Args&... args) {while (*s) {if (s[0] == '{' && s[1] == '}') {cout << x;print_impl(s + 2, args...);return;}cout << *s++;}}
template<typename... Args>inline void print(const char* s, const Args&... args) {print_impl(s, args...);}
inline void error_impl(const char*s){while(*s)std::cerr<<*s++;}template<class T,class...A>inline void error_impl(const char*s,const T&x,const A&...a){while(*s){if(s[0]=='{'&&s[1]=='}'){std::cerr<<x;error_impl(s+2,a...);return;}std::cerr<<*s++;}}template<class...A>inline void error(const char*s,const A&...a){error_impl(s,a...);}
}
template<typename T>FORCE_INLINE T min(T a, T b) {ret (a < b)?a:b;}
template<typename T>FORCE_INLINE T max(T a, T b) {ret (a > b)?a:b;}
using namespace packin;

template<typename T, typename tg>struct node {
   int lc, rc;
   T res;tg tag;
   node () {}
   node (T _, tg __) {lc = rc = 0; res = _, tag = __;};
   constexpr node(int lc_, int rc_, T res_, tg tag_)
        : lc(lc_), rc(rc_), res(res_), tag(tag_) {}
};

template<typename T, T ept> struct pool {
   T *pl;int top = 0;int Sz;
   FORCE_INLINE void init(int siz) {pl = (T*)malloc(sizeof(T) * siz);Sz = siz;}
   T& operator[](int x){ret pl[x];}
   FORCE_INLINE int newt() {
      if(top == Sz - 1)
         pl = (T*)realloc(pl, sizeof(T) * Sz * 2),
         Sz *= 2;
      pl[++top] = ept; ret top;
   }
};

template<typename T, typename tg, T ept, tg etg, T adt(T a, tg b), tg adtg(tg a, tg b), T add(T a, T b), node<T,tg> end, pool<node<T,tg>, end > &nd > struct Tree {
   int rt;
   FORCE_INLINE node<T,tg>&ls(int p) {ret nd[nd[p].lc];}
   FORCE_INLINE node<T,tg>&rs(int p) {ret nd[nd[p].rc];}
   FORCE_INLINE void pushup(int p) {nd[p].res = add(ls(p).res, rs(p).res);}
   FORCE_INLINE void pushdown(int p) {
      if(!nd[p].lc)  nd[p].lc = nd.newt();
      if(!nd[p].rc)  nd[p].rc = nd.newt();
      ls(p).res = adt(ls(p).res, nd[p].tag);
      ls(p).tag = adtg(ls(p).tag, nd[p].tag);
      rs(p).res = adt(rs(p).res, nd[p].tag);
      rs(p).tag = adtg(rs(p).tag, nd[p].tag);
      nd[p].tag = etg;
   }
   void chg(int &p, int l, int r, int ql, int qr, tg Q) {
      if(!p) p = nd.newt();
      if(ql > r||qr < l) ret;
      if(ql <= l && r <= qr) {
         nd[p].tag = adtg(nd[p].tag, Q);
         nd[p].res = adt(nd[p].res, Q);
         ret;
      }
      pushdown(p);
      int mid = (l + r) >> 1;
      chg(nd[p].lc, l, mid, ql, qr, Q);
      chg(nd[p].rc, mid+1, r, ql, qr, Q);
      nd[p].res = add(ls(p).res, rs(p).res);
   }
   T qry(int p, int l, int r, int ql, int qr) {
      if(!p || ql > r || qr < l) ret ept;
      if(ql <= l && r <= qr)
         ret nd[p].res;
      pushdown(p);
      int mid = (l + r) >> 1;
      ret 
      add(qry(nd[p].lc, l, mid, ql, qr),
      qry(nd[p].rc, mid+1, r, ql, qr));
   }
};

template<typename T> class mmx {
   public:
   T _mmx, _mx;
      FORCE_INLINE void init(T x) {
         _mmx = _mx = x;
      }
      FORCE_INLINE mmx<T>operator +(const T b) const {
         mmx<T> reet = *this;
         if(b > reet._mx)
            reet._mmx = _mx,
            reet._mx =b;
         elif(b > reet._mmx && b != reet._mx)
            reet._mmx = b;
         ret reet;
      }
      T max() {ret _mx;}
      T mmax() {ret _mmx;}
};

template<typename T> FORCE_INLINE mmx<T> mxad(mmx<T> a, mmx<T> b) {
   a = a + b.max();
   a = a + b.mmax();
   ret a;
}

template<typename T> FORCE_INLINE mmx<T> mxad(mmx<T> a, int b) {
   a = a + b;
   ret a;
}


FORCE_INLINE int add(int a, int b){ret a + b;}
constexpr node<int, int> _____ = {0, 0, 0, 0};
pool<node<int,int>, _____ > pl;
__gnu_pbds::gp_hash_table<un int64, Tree<int, int, 0, 0, add, add, max, _____, pl> > t1;

FORCE_INLINE int eq(int a, int b){ret (b == -1?a:b);}

constexpr node<mmx<int>, int> ______ = {0, 0, {0,0}, -1};
pool<node<mmx<int>,int>, ______ > pll;

__gnu_pbds::gp_hash_table<un int64, Tree<mmx<int>, int, (mmx<int>){0, 0}, -1, mxad, eq, mxad, ______, pll> > t2;

__gnu_pbds::gp_hash_table<un int64, std::vector<std::pair<int, int> > > t1c;
__gnu_pbds::gp_hash_table<un int64, std::vector<std::pair<std::pair<int, int>, int> > > t1q;

__gnu_pbds::gp_hash_table<un int64, std::vector<std::pair<std::pair<int, int>, int> > > t2c;
__gnu_pbds::gp_hash_table<un int64, std::vector<std::pair<std::pair<int, int>, int> > > t2q;

std::vector<std::pair<std::pair<int, int>, int> >bd[30005];
int n, t, w[30005], W[300005];
# define chk error("LINE {}\n", __LINE__)
int mx[30005], mx2[30005];
___main {
   int st = clock();
   std::ios::sync_with_stdio(0);cin.tie(0);
   cin >> n;
   pl.init(20 + 100);
   pll.init(20 + 100);
   std::vector<std::pair<int ,int> >G;
   rep(i, 1, n) {
      int x, y;
      read(w[i], x, y);
      bd[i].pb({{x, y}, 0});
      G.pb({w[i], i});
   }
   std::sort(G.begin(), G.end());
   read(t);
   chk;
   rep(i, 1, t) {
      int v, x, y;
      read(v, x, y);
      int x$ = bd[v].back().first.first, y$ = bd[v].back().first.second, t$ = bd[v].back().second;
# define H(x, y) ((un int64)((unsigned int)x))<<32 | ((un int64)((unsigned int)y))
      t1c[H(x$,y$)].pb({t$, i - 1});
      bd[v].pb({{x, y}, i});
   }
   rep(v, 1, n) {
      int i = t + 1;
      int x$ = bd[v].back().first.first, y$ = bd[v].back().first.second, t$ = bd[v].back().second;
      t1c[H(x$,y$)].pb({t$, i - 1});
   }
   rep(I, 0, n - 1) {
      int i = G[I].second, lt = t;
      W[i] = I;
      dwn(J, bd[i].size() - 1, 0) {
         int x$ = bd[i][J].first.first, y$ = bd[i][J].first.second, t$ = bd[i][J].second;
         t2c[H(x$, y$)].pb({{t$, lt}, I});
         t2q[H(x$, y$)].pb({{t$, lt}, i});
         t1q[H(x$, y$)].pb({{t$, lt}, i});
         lt = t$ - 1;
      }
   }
   for(auto &[__, G] : t1q) {
      auto &T = t1[__];
      for(auto [l, r] : t1c[__])
         T.chg(T.rt, 0, t, l, r, 1);
      for(auto [__p, x] : t1q[__]) {
         auto [l, r] = __p;
         mx[x] = max(mx[x], T.qry(T.rt, 0, t, l, r));
      }
      pl.top = 0;
   }
   for(auto &[__, gG] : t2q) {
      auto &T = t2[__];
      for(auto [__p, x] : t2c[__]){
         auto [l, r] = __p;
         T.chg(T.rt, 0, t, l, r, x);}
      for(auto [__p, x] : t2q[__]) {
         auto [l, r] = __p;
         auto Res = T.qry(T.rt, 0, t, l, r);
         mx2[x] = max(mx2[x], Res.max() == W[x] ? G[Res.mmax()].first : G[Res.max()].first);
      }
      pll.top = 0;
   }
   chk;
   rep(i, 1, n) 
      print("{}\n",(mx[i] - 1) * 1ll *mx2[i]);
   std::cerr << (clock() - st) * 1.0 / CLOCKS_PER_SEC << "\n";
   ret 0;}
```
