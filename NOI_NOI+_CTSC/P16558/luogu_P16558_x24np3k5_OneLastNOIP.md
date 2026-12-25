啥子做法。

题面等于求某一时刻最大的空隙是否大于等于 $C$，然后根据 $N\le 1000$，可以猜测这个和总共可能出现的本质不同空隙数量只有 $\mathcal O(N^2)$ 个有关，然后处理每个“相遇时刻”的每个“相遇位置”造成的空隙变化，到就可以得到每个可能的空隙的出现时间段，然后长度方程是容易的。

具体地，考察相遇之前 $\varepsilon$ 时间，发现人的位置顺序相当于速度倒序，越大的速度离相遇点越远。然后相遇之后可知顺序全部颠倒。所以维护所有人的相对顺序，一次相遇，将所有相遇者的相对顺序反转，相当于区间翻转，这个直接暴力处理。

借此同时我们维护相邻空隙的出现与消失，如果两个端点都落在 $[0,L]$ 内，其对答案的贡献就是其长度函数在开始时间-结束时间的线段。

注意在 $0$ 和 $L$ 维护速度为 $0$ 的两个人可以少写若干细节。

现在问题转化成求若干线段的凸壳，在询问的时间序列上分治，这样可以直接维护每个询问的答案，把线段拆成 $\log n$ 段，然后每个分治区间，把覆盖这一整个区间的线段当成直线求凸壳，然后和子问题的答案取 $\max$ 即可。

复杂度 $\mathcal O((N^2+T)\log n)$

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
# define CASES() int T;cin >> T;while(T--)
# define FaILurEg(s) freopen(s".in","r",stdin);freopen(s".out","w",stdout)
#if defined(_MSC_VER)
#  define FORCE_INLINE __forceinline
#else
#  define FORCE_INLINE __attribute__((always_inline)) inline
#endif
namespace packin {
using std::cout;
using std::cin;
template<typename T>FORCE_INLINE fn read(T &x) {cin >> x;}
template<typename T, typename... Args>FORCE_INLINE void read(T &x, Args&... args) {read(x);read(args...);}
#if __cplusplus >= 202000L
template<typename T>fn read(std::span<T> X) {for(auto &x : X) read(x);}
template<typename T>fn print(std::span<const T> X, std::string empt = " "){for(auto x : X) print(x, empt);}
template<typename T>fn error(std::span<const T> X, std::string empt = " "){for(auto x : X) error(x, empt);}
#endif
inline void print_impl(const char* s) {while (*s) {cout << *s++;}}
template<typename T, typename... Args>inline void print_impl(const char* s, const T& x, const Args&... args) {while (*s) {if (s[0] == '{' && s[1] == '}') {cout << x;print_impl(s + 2, args...);return;}cout << *s++;}}
template<typename... Args>inline void print(const char* s, const Args&... args) {print_impl(s, args...);}
inline void error_impl(const char*s){while(*s)std::cerr<<*s++;}template<class T,class...A>inline void error_impl(const char*s,const T&x,const A&...a){while(*s){if(s[0]=='{'&&s[1]=='}'){std::cerr<<x;error_impl(s+2,a...);return;}std::cerr<<*s++;}}template<class...A>inline void error(const char*s,const A&...a){error_impl(s,a...);}
void IOS() {std::ios::sync_with_stdio(0);std::cin.tie(0);}}
template<typename T>FORCE_INLINE T min(T a, T b) {ret (a < b)?a:b;}
template<typename T>FORCE_INLINE T max(T a, T b) {ret (a > b)?a:b;}
using packin::read;
using packin::print;
using packin::error;
using std::pair;
using std::vector;using packin::IOS;
#define DEFp(a, A, b, B) typedef pair<a, b> p##A##B;
#define DEFM(a, A, b, B) typedef std::map<a, b> $m##A##B;
#define DEFMu(a, A, b, B) typedef std::unordered_map<a, b> $um##A##B;
#define DEFG(a, A, b, B) typedef __gnu_pbds::gp_hash_table<a, b> $g##A##B;
#define FOR_EACH_LEFT(m)  \
    m(int, i)             \
    m(long long, l)      \
    m(double, d)          \
    m(long double, ld)         
#define FOR_EACH_RIGHT(m, T1, S1) \
    m(T1, S1, int, i)             \
    m(T1, S1, long long, l)      \
    m(T1, S1, double, d)          \
    m(T1, S1, long double, ld)  

// 笛卡尔积展开
#define EXPAND_LEFT(T1, S1) FOR_EACH_RIGHT(DEFp, T1, S1)

// 一句触发
FOR_EACH_LEFT(EXPAND_LEFT)
#undef EXPAND_LEFT

#define EXPAND_LEFT(T1, S1) FOR_EACH_RIGHT(DEFM, T1, S1)
FOR_EACH_LEFT(EXPAND_LEFT)
#undef EXPAND_LEFT

#define EXPAND_LEFT(T1, S1) FOR_EACH_RIGHT(DEFMu, T1, S1)
FOR_EACH_LEFT(EXPAND_LEFT)
#undef EXPAND_LEFT

#define EXPAND_LEFT(T1, S1) FOR_EACH_RIGHT(DEFG, T1, S1)
FOR_EACH_LEFT(EXPAND_LEFT)
#undef EXPAND_LEFT

#define DEFX(TYPE, TY, X, x) typedef TYPE<X> TY##x;

#define MAKELIST(m, TYPE, TY) m(TYPE, TY, int, i)m(TYPE, TY, long long, l)m(TYPE, TY, double, d)m(TYPE, TY, long double, ld)  

MAKELIST(DEFX, vector, $v);MAKELIST(DEFX, std::basic_string, $bs);MAKELIST(DEFX, std::set, $S);
//w: word d Dword q qword
typedef short $w;typedef int $d;typedef int64 $q;typedef int128 $o;
typedef un short u$w;typedef un int u$d;typedef un int64 u$q;typedef un int128 u$o;
typedef float $fd;typedef double $fq;typedef long double $fqu;/*Quint* */typedef __float128 $fo;
#if __cplusplus>=202300
typedef _Float16 $fw;typedef __bf16 $fbw;
#endif
typedef std::string _Str;

template <typename T, typename Provider>
class arr_ptr {
public:
   using element_type    = T;
   using pointer         = const T*;
   using reference       = const T&;
   using difference_type = std::ptrdiff_t;
   using size_type       = std::size_t;

private:
   size_type idx_ = 0;                       // 唯一状态：下标

   static constexpr pointer base() noexcept {          // 数组首地址由 Provider 给出
      return Provider::get();
   }

public:
   constexpr arr_ptr() noexcept = default;
   constexpr explicit arr_ptr(size_type i) noexcept : idx_(i) {}

   // ---------- 指针式访问 ----------
   reference operator*()  const noexcept { return base()[idx_]; }
   pointer   operator->() const noexcept { return base() + idx_; }
   reference operator[](difference_type n) const noexcept {
      return base()[idx_ + n];
   }

   pointer   get()   const noexcept { return base() + idx_; }  // 转成原生指针
   size_type index() const noexcept { return idx_; }           // 取下标
   void  set_index(size_type i) noexcept { idx_ = i; }         // 设置下标

   // ---------- 算术 ----------
   arr_ptr& operator+=(difference_type n) noexcept { idx_ += n; return *this; }
   arr_ptr& operator-=(difference_type n) noexcept { idx_ -= n; return *this; }

   friend arr_ptr operator+(arr_ptr p, difference_type n) noexcept { p += n; return p; }
   friend arr_ptr operator+(difference_type n, arr_ptr p) noexcept { p += n; return p; }
   friend arr_ptr operator-(arr_ptr p, difference_type n) noexcept { p -= n; return p; }
   friend difference_type operator-(arr_ptr a, arr_ptr b) noexcept {
      return static_cast<difference_type>(a.idx_)
          - static_cast<difference_type>(b.idx_);
   }

   // ---------- 自增 / 自减 ----------
   arr_ptr& operator++()    noexcept { ++idx_; return *this; }
   arr_ptr  operator++(int) noexcept { auto t = *this; ++idx_; return t; }
   arr_ptr& operator--()    noexcept { --idx_; return *this; }
   arr_ptr  operator--(int) noexcept { auto t = *this; --idx_; return t; }

   // ---------- 比较 ----------
   friend bool operator==(arr_ptr a, arr_ptr b) noexcept { return a.idx_ == b.idx_; }
   friend bool operator!=(arr_ptr a, arr_ptr b) noexcept { return a.idx_ != b.idx_; }
   friend bool operator< (arr_ptr a, arr_ptr b) noexcept { return a.idx_ <  b.idx_; }
   friend bool operator<=(arr_ptr a, arr_ptr b) noexcept { return a.idx_ <= b.idx_; }
   friend bool operator> (arr_ptr a, arr_ptr b) noexcept { return a.idx_ >  b.idx_; }
   friend bool operator>=(arr_ptr a, arr_ptr b) noexcept { return a.idx_ >= b.idx_; }

   // ---------- 显式转换为原生指针 ----------
   explicit operator pointer() const noexcept { return get(); }
};
constexpr $d N = 1005;
$d s, n, c, l;
$d x[N], v[N], T[2000005];

pii stm[1005];

struct comp{
   bool operator()($d a, $d b) {
      ret (stm[a] == stm[b])?a<b:stm[a] < stm[b];
   }
};

static inline std::string s128(int128 x) {
    if (!x) ret _Str("0");
    std::string s; if (x < 0) s += '-', x = -x;
    std::string t; while (x) t += char('0' + (int)(x % 10)), x /= 10;
    std::reverse(t.begin(), t.end()); ret s + t;
}

struct frac {
    $q p, q;                       // p/q, 恒有 q > 0 且 gcd(|p|,q) = 1
    frac(int128 a, int128 b = 1) : p(a), q(b) {
        if (q < 0) p = -p, q = -q;
         $q x = p < 0 ? -p : p, y = q;
        while (y) { int128 t = x % y; x = y, y = t; }      // x = gcd(|p|,q)
        if (x > 1) p /= x, q /= x;
    }frac() : p(0), q(1) {}
    bool operator< (const frac& o) const { ret p * ($o)o.q < ($o)o.p * q; }
    bool operator> (const frac& o) const { ret o < *this; }
    bool operator<=(const frac& o) const { ret !(o < *this); }
    bool operator>=(const frac& o) const { ret !(*this < o); }
    bool operator==(const frac& o) const { ret p == o.p && q == o.q; }
    bool operator!=(const frac& o) const { ret !(*this == o); }
    frac operator-() const { ret frac(-p, q); }
    frac operator+(const frac& o) const { ret frac(p * o.q + o.p * q, q * o.q); }
    frac operator-(const frac& o) const { ret frac(p * o.q - o.p * q, q * o.q); }
    frac operator*(const frac& o) const { ret frac(p * o.p, q * o.q); }
    frac operator/(const frac& o) const { ret frac(p * o.q, q * o.p); }
    int128 ceil()  const { ret p >= 0 ? (p + q - 1) / q : p / q; }
    int128 floor() const { ret p >= 0 ? p / q : -((-p + q - 1) / q); }
    long double ld() const { ret (long double)p / (long double)q; }
    std::string str() const { ret q == 1 ? s128(p) : s128(p) + "/" + s128(q); }
};
struct frac_hash {
    size_t operator()(const frac& f) const { ret (size_t)(f.p * (int128)1000003 + f.q); }
};

std::map<frac, __gnu_pbds::gp_hash_table<frac, $vi, frac_hash> > G;
__gnu_pbds::tree<$d, __gnu_pbds::null_type, comp, __gnu_pbds::rb_tree_tag>tr;


frac tim[1005][1005];
std::optional<frac> met($d U, $d V) {
   if (x[U] == x[V]) ret frac(0);          // t = 0
   if (x[U] < x[V]) std::swap(U, V);       // 保证 x[U] > x[V]
   if (!(v[U] < v[V])) ret std::nullopt;   // 右边那个不更慢 → t > 0 不会相遇
   ret frac(x[U] - x[V], v[V] - v[U]);
}
frac pos($d u, frac T) { ret frac(x[u]) + T * v[u]; }

struct seg {
   $d l, r;
   $q K, B;
   $q operator()($q x) {ret K * x + B;} 
};
vector<seg>segs;

fn add($d i, $d j, frac _st, frac _et) {
   $d st = _st.ceil();
   $d et = _et.floor();
   if(et < st) ret ;
   int128 q1 = _st.q, p1 = _st.p, q2 = _et.q, p2 = _et.p;
   if((int128)x[i] * q1 + (int128)v[i] * p1 <  0) ret ;   // i 在段起点还在 0 左边
   if((int128)x[i] * q2 + (int128)v[i] * p2 <  0) ret ;   // i 在段终点已经出了 0
   if((int128)x[j] * q1 + (int128)v[j] * p1 > (int128)l * q1) ret ;  // j 在起点已过 L
   if((int128)x[j] * q2 + (int128)v[j] * p2 > (int128)l * q2) ret ;  // j 在终点已过 L
   segs.pb({st, et, v[j] - v[i], x[j] - x[i]});
}
$q Ans[2000005];
struct line {
   $q k, b;
   $q operator()($q x) { ret k * x + b;}
};
$fq pt(line a, line b) {   ret (a.b - b.b) * 1.0L / (b.k - a.k);}
vector<pair<$fq, line> >V;
fn Ins(line x) {
   if(V.empty()) {
      V.pb({-114514, x});
      ret ;
   }
   while(!V.empty() && V.back().second.k == x.k && V.back().second.b < x.b)
      V.pp();
   if(!V.empty() && V.back().second.k == x.k)
      ret;
   while(!V.empty() && pt(V.back().second, x) < V.back().first)
      V.pp();
   if(V.empty()) 
      V.pb({-114514, x});
   else
      V.pb({pt(x, V.back().second), x});
} 

fn solve($d l, $d r, vector<seg> sgs) {
   if(l == r) {
      for(auto s : sgs)
         Ans[l] = max(Ans[l], s(T[l]));
      ret ;
   }
   $d mid= (l + r) >> 1;
   vector<seg> L, R, A;
   for(auto s :sgs) {
      if(s.r< s.l) continue;
      if(s.l == T[l] && s.r == T[r]) 
         {A.pb(s);continue;}
      if(s.l <= T[mid])
         L.pb({s.l, min(T[mid], s.r), s.K, s.B});
      if(s.r >= T[mid + 1])
         R.pb({max(T[mid + 1], s.l), s.r, s.K, s.B});
   }
   solve(l, mid, L);solve(mid + 1, r, R);
   V.clear();
   for(auto v : A)
      Ins({v.K, v.B});
   $d j = 0;
   rep(i, l, r) {
      while(j + 1 < ($d)V.size() && V[j + 1].second(T[i]) >= V[j].second(T[i])) j ++;
      if(V.size())
            Ans[i] = max(Ans[i], V[j].second(T[i]));
   }
}
$d trr[N], gtrr[N];
___main {
//   FaILurEg("late"); 
   IOS();
   read(s);
   read(n, c, l);
   rep(i, 1, n) 
      read(x[i], v[i]);
   x[n + 1] = 0, v[n + 1] = 0;
   x[n + 2] = l, v[n + 2] = 0;
   n += 2;
   $d Q;read(Q);rep(i, 1, Q)read(T[i]);

   rep(i, 1, n)
      stm[i] = {x[i], -v[i]}, 
      trr[i] = i;
   std::sort(trr + 1, trr + 1 + n, [&]($d x, $d y){ret stm[x] < stm[y];});
   rep(i, 1, n)
      gtrr[trr[i]] = i;

   typedef pair<frac, frac> key;
   vector<key>bas;static $vi vecs[N * N];
   vector<pair<key, $d> >kys;
   rep(i, 1, n - 1) 
      tim[trr[i]][trr[i + 1]]  = 0;     
   rep(i, 1, n) {
      rep(j, 1, n) if(j != i) {
         auto m = met(i, j);
         if(!m.has_value())continue;
         //G[m.value()][pos(i, m.value())].pb(i);
         bas.pb({m.value(), pos(i, m.value())});
         kys.pb({bas.back(), i});
      }
   }   
   std::sort(kys.begin(), kys.end());
   std::sort(bas.begin(), bas.end());
   auto itt = std::unique(bas.begin(), bas.end());
   while(itt != bas.end()) bas.pp();
   $d ptr = 0;   
   rep(i, 0, ($d)bas.size() - 1)  {
      while(ptr < kys.size() && kys[ptr].first == bas[i])
         vecs[i].pb(kys[ptr ++].second);
   }

   rep(i,0,($d)bas.size() - 1){
         $vi &_v = vecs[i];auto t = bas[i].first, x = bas[i].second;
         std::sort(_v.begin(), _v.end(), [&]($d x, $d y) {ret v[x] > v[y];});
         auto it = std::unique(_v.begin(), _v.end());
         while(it != _v.end()) _v.pp();

         $d pre = trr[gtrr[_v[0]] - 1];
         if(_v[0] != trr[1]) {
            add(pre, _v[0], tim[min(pre, _v[0])][max(pre, _v[0])], t);
         }
         $d suf = trr[gtrr[_v.back()] + 1];
         if(_v.back() != trr[n]) {
            add(_v.back(), suf, tim[min(suf, _v.back())][max(suf, _v.back())], t);
         }
         rep(i, 0, ($d)_v.size() - 2) 
            add(_v[i], _v[i + 1], tim[min(_v[i], _v[i + 1])][max(_v[i], _v[i + 1])], t);

         pre = gtrr[_v[0]] - 1;
         suf = gtrr[_v.back()] + 1;
         std::reverse(_v.begin(), _v.end());
         rep(i, pre + 1, pre + (suf - pre) / 2)
            std::swap(gtrr[trr[i]], gtrr[trr[suf - (i- pre)]]),
            std::swap(trr[i], trr[suf - (i - pre)]);
         
         pre = trr[gtrr[_v[0]] - 1];
         if(_v[0] != trr[1]) {
            tim[min(pre, _v[0])][max(pre, _v[0])] = t;
         }
         suf = trr[gtrr[_v.back()] + 1];
         if(_v.back() != trr[n]) 
            tim[min(suf, _v.back())][max(suf, _v.back())] = t;
         rep(i, 0, ($d)_v.size() - 2) 
            tim[min(_v[i], _v[i + 1])][max(_v[i], _v[i + 1])] = t;
      }

   rep(i, 1, n - 1) {
      add(trr[i], trr[i + 1], tim[trr[i]][trr[i + 1]], 0x3f3f3f3f);
   }

   vector<seg> real;
   for(auto &s : segs) {
      if(std::lower_bound(T + 1, T + 1 + Q, s.l) != T + 1 + Q && std::upper_bound(T + 1, T + 1 + Q, s.r) != T + 1)
         s.l = *std::lower_bound(T + 1, T + 1 + Q, s.l),
         s.r = *(std::upper_bound(T + 1, T + 1 + Q, s.r) - 1),
         real.pb(s);
   }
   std::sort(real.begin(), real.end(), [&](seg a, seg b) {ret (a.K == b.K ? a.B < b.B : a.K < b.K);});
   solve(1, Q, real);
   rep(i, 1, Q)print("{}\n", Ans[i] >= c ? 'Y' : 'N');
   ret 0;
}
/*

*/
```
