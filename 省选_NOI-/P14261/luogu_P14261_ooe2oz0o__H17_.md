## 前言

有[弱化版](/problem/P14259)和[题解](/article/ia4sxxti)，~~关联不算特别大~~，本篇题解和弱化版还是有关联，可以参考。

很困难的一个题，这里提供一个新奇的~~随机化~~做法。~~正确率略低~~，如果有优化方案可以联系我。如果单纯学习普通 DP 做法可以移步其它题解。

上述删除线内容已经过时，找到稳定通过做法。

## 题目分析

首先考虑如果没有两个人应该怎么做。

如果必须回到起点：我们发现最短恰好都走两边（去和回退）。我们考虑不回起点，那最后一定会留在一个端点不退回，剩下的肯定按顺序走最优。假设这次是 $0\sim R$ 有书，要停在 $x$。相比必须回起点我们可以少走 $a_x-(R-x)$，因为回去也需要时间。由于 $R$ 是个常数，所以 $a_x+x$ 最大的一定先选。

我们假设 $a_x+x$ 是数列中最大的（即 $x$ 最优），那 $x$ 一定被两个人中的一个选取。但是我们发现另一个结束点也很麻烦，因为当前这一个人可以不仅包含 $x$ 还包含次大、次次大等等。我们不妨枚举另一个，并分类讨论这是与 $R$ 同一人还是不同人。

这确定之后我们发现仍然可以进行 DP 来划分，同弱化版（可以去前言的链接题解看）。

加入 `bitset` 优化之后是 $O(T\times\frac{ r^3\times c}{\omega})$，这只能获得 $90$ 分。

一种优化方案是把状态扔到值里，不进行可行性 DP，但是非常麻烦。于是我使用了另一种乱搞做法。

经过调整发现大约能完成完整 DP 的一半，如果手写一个可以实现 `_Find_prev()` 的 `bitset` 是可以的，但是作者当时不会。

于是作者随机打乱枚举顺序并 DP 前一半，这样正确率是 $\frac{1}{2}$，期望得分 $96$。满分概率 $\frac{1}{16}$。

## 代码

```cpp
#include<bits/stdc++.h>
//#define int long long
#define ALL(x) x.begin(),x.end()
#ifdef ONLINE_JUDGE
#define getchar getchar_unlocked
#define putchar putchar_unlocked
#endif
using namespace std;
constexpr int N=501,Inf=0x3f3f3f3f;
int T,n,maxr,maxid,a[501],sum[501],val[501],vis[1001],ans,st,perm[501];
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
inline void read(int&x){
    x=0;
    int f=1;
    char ch=getchar();
    while(!isdigit(ch))
        ch=getchar();
    while(isdigit(ch))
        x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
    x*=f;
    return;
}
inline void write(int val){
    if(val>=10)
        write(val/10);
    putchar((val%10)^48);
    return;
}
inline void writeln(int x){
	write(x);
	putchar('\n');
	return;
}
void Main(){
    memset(a,0,sizeof(a));
    ans=Inf,maxr=0;
    read(n);
    for(int i=1,r,c;i<=n;i++){
        read(r),read(c);
        a[r]=max(a[r],c),maxr=max(maxr,r);
    }
    n=maxr;
    for(int i=1;i<=n;i++)
        sum[i]=sum[i-1]+a[i],val[i]=a[i]+i;
    for(int i=1;i<=n;i++)
        sum[i]<<=1,a[i]<<=1;
    maxid=([]()->int{
        int maxv=0,id=0;
        for(int i=1;i<=n;i++)
            if(val[i]>maxv)
                maxv=val[i],id=i;
        return id;
    }());
    //n,maxid together
    auto dp1=[=](int id)->int{
        int ret=Inf;
        //(maxid,n),(id,i)
        static bitset<(N*N<<1)>f,g;//g is f's mirror
        f.reset(),g.reset();
        f[(N*N)+n+(n-maxid)]=1,
        g[(N*N)-n-(n-maxid)]=1;
        for(int i=1,res;i<n;i++){
            res=Inf;
            if(val[i]>val[id]){
                if(i==maxid)[[unlikely]]
                    f<<=(a[i]>>1),g>>=(a[i]>>1);
                else
                    f<<=a[i],g>>=a[i];
                continue;
            }
            if(i==id)[[unlikely]]
                f>>=(a[i]>>1),g<<=(a[i]>>1);
            else
                f=(f<<a[i])|(f>>a[i]),
                g=(g<<a[i])|(g>>a[i]);
            if(i>=id)[[unlikely]]{
                int val=(i+(i-id))-((sum[n]-sum[i])-(a[maxid]>>1)*(i<maxid));
//                tmp=(f<<((sum[n]-sum[i])-(a[maxid]>>1)*(i<maxid)))>>(i+(i-id));
                res=min(res,int((val>0?(f>>val):(f<<(-val)))._Find_next((N*N)-1))-(N*N));
//                tmp=(g>>((sum[n]-sum[i])-(a[maxid]>>1)*(i<maxid)))<<(i+(i-id));
                res=min(res,int((val>0?(g<<val):(g>>(-val)))._Find_next((N*N)-1))-(N*N));
                if(res!=(N*N))
                    ret=min(ret,((sum[n]-((a[maxid]+a[id])>>1)+(n-maxid)+(i-id)+n+i)+res)>>1);
            }
        }
        return ret;
    };
    auto dp2=[=](int id)->int{
        int ret=Inf;
        //(id,n),(maxid,i)
        static bitset<(N*N<<1)>f,g;//g is f's mirror
        f.reset(),g.reset();
        f[(N*N)+n+(n-id)]=1,
        g[(N*N)-n-(n-id)]=1;
        for(int i=1,res;i<n;i++){
            res=Inf;
            if(i==id)[[unlikely]]{
                f<<=(a[i]>>1),g>>=(a[i]>>1);
                continue;
            }
            if(val[i]>val[id]){
                if(i==maxid)[[unlikely]]
                    f>>=(a[i]>>1),g<<=(a[i]>>1);
                else
                    f>>=a[i],g<<=a[i];
            }
            else[[likely]]
                f=(f<<a[i])|(f>>a[i]),
                g=(g<<a[i])|(g>>a[i]);
            if(i>=maxid)[[unlikely]]{
                int val=(i+(i-id))-((sum[n]-sum[i])-(a[id]>>1)*(i<id));
//                tmp=(f<<((sum[n]-sum[i])-(a[id]>>1)*(i<id)))>>(i+(i-id));
                res=min(res,int((val>0?(f>>val):(f<<(-val)))._Find_next((N*N)-1))-(N*N));
//                tmp=(g>>((sum[n]-sum[i])-(a[id]>>1)*(i<id)))<<(i+(i-id));
                res=min(res,int((val>0?(g<<val):(g>>(-val)))._Find_next((N*N)-1))-(N*N));
                if(res!=(N*N))
                    ret=min(ret,((sum[n]-((a[maxid]+a[id])>>1)+(n-maxid)+(i-id)+n+i)+res)>>1);
            }
        }
        return ret;
    };
    for(int i=1;i<=n;i++)
        perm[i]=i;
    shuffle(perm+1,perm+n+1,rng);
    memset(vis,0,sizeof(vis));
    for(int i=1,id;i<=n&&1.0*(clock()-st)/CLOCKS_PER_SEC<4.96;i++){
        id=(n>100?perm[i]:i);
        if(id==maxid||vis[val[id]])
            continue;
        vis[val[id]]=1;
        ans=min({ans,dp1(id),dp2(id)});
    }
    writeln(ans);
    return;
}
signed main(){
    st=clock();
    for(read(T);T;--T)
        Main();
    return 0;
}
```

## 非随机正解

作者找到了手写 `bitset` 板子，如果有需要可以[参考](/discuss/1177823)。

于是常数减半，时间复杂度仍然是 $O(T\times \frac{r^3\times c}{\omega})$，**可以稳定通过**。

## 代码

```cpp
#include<bits/stdc++.h>
//#define int long long
#define ALL(x) x.begin(),x.end()
#ifdef ONLINE_JUDGE
#define getchar getchar_unlocked
#define putchar putchar_unlocked
#endif
using namespace std;
constexpr int N=501,Inf=0x3f3f3f3f;
int T,n,maxr,maxid,a[501],sum[501],val[501],vis[1001],ans,st,perm[501];
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
inline void read(int&x){
    x=0;
    int f=1;
    char ch=getchar();
    while(!isdigit(ch))
        ch=getchar();
    while(isdigit(ch))
        x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
    x*=f;
    return;
}
inline void write(int val){
    if(val>=10)
        write(val/10);
    putchar((val%10)^48);
    return;
}
inline void writeln(int x){
	write(x);
	putchar('\n');
	return;
}
//copy from https://www.luogu.com.cn/discuss/1177823?page=2
//I edit a bit thing on line 101,115,109,312(313)
template <std :: size_t size_> class Bitset {
    #define bitset Bitset
    static constexpr uint64_t Bsize_ = (size_ + 63) >> 6, Extrabits_ = size_ & 63;
    uint64_t array_[Bsize_];
    public:
    class reference {
        friend class bitset;
        uint64_t *x, p;
        public:
        constexpr reference(Bitset& B, size_t pos) {
            x = B.array_ + (pos >> 6);
            p = pos & 63;
        }
        constexpr reference(const reference&) = default;
        ~reference() noexcept {  }
        constexpr reference & operator = (bool t) noexcept {
            if (t) *x |= (1ull << p);
            else *x &= ~(1ull << p);
            return *this;
        }
        constexpr reference & operator = (const reference& t) noexcept {
            if (*(t.x) & (1ull << p)) *x |= (1ull << p);
            else *x &= ~(1ull << p);
            return *this;
        }
        constexpr bool operator ~ () const noexcept { return !(*x & (1ull << p)); }
        constexpr operator bool () const noexcept { return *x & (1ull << p); }
        constexpr reference & flip() noexcept { *x ^= (1ull << p); return *this; }
    };
    constexpr Bitset() : array_() {  }
    uint64_t to_ullong() const noexcept { return array_[0]; }
    uint64_t to_ulong() const noexcept { return array_[0]; }
    constexpr Bitset(const uint64_t val) noexcept {
        if constexpr (Bsize_) {
            __builtin_memset(array_, 0, Bsize_ * sizeof(uint64_t));
            array_[0] = val; 
            if constexpr (Extrabits_ and Bsize_ == 1) array_[0] &= ~(-1ull << Extrabits_);
        }
    }
    explicit Bitset(const std :: string s, std :: size_t pos = 0, std :: size_t n = -1, char a = '0', char b = '1') noexcept {
        __builtin_memset(array_, 0, Bsize_ * sizeof(uint64_t));
        if (__builtin_expect(pos >= 0 and pos < s.size() and n, 1)) {
            uint64_t t = (n == -1ull or s.size() - 1 < pos + n - 1) ? s.size() - 1 : pos + n - 1;
            for (uint64_t i = 0; i <= t - pos; i++)  {
                if (s[t - i] != a) array_[i >> 6] |= (1ull << (i & 63));
            }
        }
    }
    explicit Bitset(const char* c, std :: size_t n = -1, char a = '0', char b = '1') noexcept {
        __builtin_memset(array_, 0, Bsize_ * sizeof(uint64_t));
        if (__builtin_expect(n, 1)) {
            std :: size_t len = std :: strlen(c);
            uint64_t t = (len < n) ? len - 1 : n - 1;
            for (uint64_t i = 0; i <= t; i++) {
                if (c[t - i] != a) array_[i >> 6] |= (1ull << (i & 63));
            }
        }
    }
    static constexpr std :: size_t size() noexcept { return size_; }
    std :: size_t _Find_last() const noexcept {
        if constexpr (Bsize_ == 0) return size_;
        for (uint64_t i = Bsize_ - 1; i >= 0; i--) {
            if (array_[i]) return __lg(array_[i]) + (i << 6);
            if (i == 0) break;
        }
        return -1;
    }
    std :: size_t _Find_prev(std :: size_t pos) const noexcept {
        if (__builtin_expect(pos > 0 and pos < size_, 1)) {
            --pos;
            for (uint64_t i = pos >> 6; i >= 0; i--) {
                if (i == pos >> 6) {
                    uint64_t tmp = array_[i] << (63 - (pos & 63));
                    if (tmp) return (i << 6) + (pos & 63) - __builtin_clzll(tmp);
                }
                else { if (array_[i]) return __lg(array_[i]) + (i << 6); }
                if (i == 0) break;
            }
        }
        return -1;
    }
    std :: size_t _Find_first() const noexcept {
        for (uint64_t i = 0; i < Bsize_; i++) {
            if (array_[i]) return __builtin_ctzll(array_[i]) + (i << 6);
        }
        return size_;
    }
    std :: size_t _Find_next(std :: size_t pos) const noexcept {
        ++pos;
        if (__builtin_expect(pos < size_, 1)) {
            for (uint64_t i = pos >> 6; i < Bsize_; i++) {
                if (i == pos >> 6) {
                    uint64_t tmp = array_[i] >> (pos & 63);
                    if (tmp) return __builtin_ctzll(tmp) + (pos & 63) + (i << 6);
                }
                else { if (array_[i]) return __builtin_ctzll(array_[i]) + (i << 6); }
            }
        }
        return size_;
    }
    std :: string to_string(char a = '0', char b = '1') const noexcept {
        std :: string res;
        res.assign(size_, a);
        for (uint64_t i = _Find_first(); i < size_; i = _Find_next(i)) res[size_ - i - 1] = b;
        return res;
    }
    constexpr Bitset & reset() noexcept { 
        if (__builtin_is_constant_evaluated()) { for (uint64_t& x : array_) x = 0; }
        else __builtin_memset(array_, 0, Bsize_ * sizeof(uint64_t));
        return *this; 
    }
    constexpr Bitset & set() noexcept { 
        if (__builtin_is_constant_evaluated()) { for (uint64_t& x : array_) x = -1; }
        else __builtin_memset(array_, 255, Bsize_ * sizeof(uint64_t));
        if constexpr (Bsize_ and Extrabits_) array_[Bsize_ - 1] = ~(-1ull << Extrabits_);
        return *this; 
    }
    std :: size_t count() const noexcept {
        std :: size_t res = 0;
        for (uint64_t i = 0; i < Bsize_; i++) res += __builtin_popcountll(array_[i]);
        return res;
    }
    bool any() const noexcept { 
        for (uint64_t i = 0; i < Bsize_; i++) { if (array_[i]) return 1; }
        return 0;
    }
    bool none() const noexcept { return !any(); }
    bool all() const noexcept {
        if (Bsize_ == 0) return 1;
        for (uint64_t i = 0; i < Bsize_ - 1; i++) {
            if (array_[i] != -1ull) return 0;
        }
        return array_[Bsize_ - 1] == ~(-1ull << Extrabits_);
    }
    Bitset & set(const std :: size_t pos, const bool val = 1) noexcept { 
        if (val) array_[pos >> 6] |= (1ull << (pos & 63));
        else array_[pos >> 6] &= ~(1ull << (pos & 63));
        return *this;
    }
    Bitset & set(const std :: size_t l, const std :: size_t r, const bool val) noexcept {
        if (__builtin_expect(l <= r and l >= 0 and r < size_, 1)) {
            std :: size_t L = l >> 6, R = r >> 6;
            if (val) {
                if (L == R) {
                    if ((r & 63)) array_[L] |= (-1ull << (l & 63));
                    else array_[L] |= (((1ull << ((r & 63) + 1)) - 1)) ^ ((1ull << (l & 63)) - 1);
                }
                else {
                    array_[L] |= ~((1ull << (l & 63)) - 1);
                    if ((r & 63) == 63) array_[R] = -1;
                    else array_[R] |= (1ull << ((r & 63) + 1)) - 1;
                }
                if (R - L >= 2) std :: fill(array_ + L + 1, array_ + R , -1);
            }
            else {
                if (L == R) {
                    if ((r & 63) == 63) array_[L] &= ~(-1ull << (l & 63));
                    else array_[L] &= ~((((1ull << ((r & 63) + 1)) - 1)) ^ ((1ull << (l & 63)) - 1));
                }
                else {
                    array_[L] &= (1ull << (l & 63)) - 1;
                    if ((r & 63) == 63) array_[R] = 0;
                    else array_[R] &= ~((1ull << ((r & 63) + 1)) - 1);
                }
                if (R - L >= 2) std :: fill(array_ + L + 1, array_ + R, 0);
            }
        }
        return *this;
    }
    Bitset & reset(const std :: size_t pos) noexcept { array_[pos >> 6] &= ~(1ull << (pos & 63)); return *this; }
    Bitset & reset(const std :: size_t l, const std :: size_t r) noexcept {
        if (__builtin_expect(l <= r and l >= 0 and r < size_, 1)) {
            std :: size_t L = l >> 6, R = r >> 6;
            if (L == R) {
                if ((r & 63) == 63) array_[L] &= ~(-1ull << (l & 63));
                else array_[L] &= ~((((1ull << ((r & 63) + 1)) - 1)) ^ ((1ull << (l & 63)) - 1));
            }
            else {
                array_[L] &= (1ull << (l & 63)) - 1;
                if ((r & 63) == 63) array_[R] = 0;
                else array_[R] &= ~((1ull << ((r & 63) + 1)) - 1);
            }
            if (R - L >= 2) std :: fill(array_ + L + 1, array_ + R, 0);
        }
        return *this;
    }
    Bitset & flip() noexcept {
        for (uint64_t i = 0; i < Bsize_; i++) array_[i] = ~array_[i];
        if constexpr (Extrabits_) array_[Bsize_ - 1] &= ~(-1ull << Extrabits_);
        return *this;
    }
    Bitset operator ~ () const noexcept {
        Bitset res = *this;
        for (uint64_t i = 0; i < res.Bsize_; i++) res.array_[i] = ~res.array_[i];
        if constexpr (Extrabits_) res.array_[Bsize_ - 1] &= ~(-1ull << Extrabits_);
        return res;
    }
    Bitset & flip(const std :: size_t pos) noexcept { array_[pos >> 6] ^= (1ull << (pos & 63)); return *this; }
    bool test(const std :: size_t pos) const noexcept { return (array_[pos >> 6] >> (pos & 63)) & 1; }
    Bitset & operator &= (const Bitset& x) noexcept {
        for (uint64_t i = 0; i < Bsize_; i++) array_[i] &= x.array_[i];
        return *this;
    }
    Bitset & operator |= (const Bitset& x) noexcept {
        for (uint64_t i = 0; i < Bsize_; i++) array_[i] |= x.array_[i];
        return *this;
    }
    Bitset & operator ^= (const Bitset& x) noexcept {
        for (uint64_t i = 0; i < Bsize_; i++) array_[i] ^= x.array_[i];
        return *this;
    }
    Bitset operator & (const Bitset& x) const noexcept { Bitset Tmp = *this; Tmp &= x; return Tmp; }
    Bitset operator | (const Bitset& x) const noexcept { Bitset Tmp = *this; Tmp |= x; return Tmp; }
    Bitset operator ^ (const Bitset& x) const noexcept { Bitset Tmp = *this; Tmp ^= x; return Tmp; }
    Bitset & operator <<= (std :: size_t siz_) noexcept { 
        if (siz_ == 0) return *this;
        if (__builtin_expect(siz_ < size_, 1)) {
            const uint64_t tmp = siz_ >> 6; siz_ &= 63;
            if (__builtin_expect(siz_, 1)) {
                for (uint64_t i = Bsize_ - 1; i > tmp; i--) array_[i] = (array_[i - tmp] << siz_) | (array_[i - tmp - 1] >> (63 ^ (siz_ - 1)));
                array_[tmp] = array_[0] << siz_;
            }
            else { 
                for (uint64_t i = Bsize_ - 1; i >= tmp; i--) array_[i] = array_[i - tmp];
            }
            if constexpr (Extrabits_) array_[Bsize_ - 1] &= ~(-1ull << Extrabits_);
            std :: fill(array_, array_ + tmp, 0);
        }
        else __builtin_memset(array_, 0, Bsize_ * sizeof(uint64_t));
        return *this; 
    }
    Bitset operator << (const std :: size_t siz_) const noexcept { Bitset Tmp = *this; Tmp <<= siz_; return Tmp; }
    Bitset & operator >>= (std :: size_t siz_) noexcept {
        if (siz_ == 0) return *this;
        if (__builtin_expect(siz_ < size_, 1)) {
            const uint64_t tmp = siz_ >> 6; siz_ &= 63;
            if (__builtin_expect(siz_, 1)) {
                for (uint64_t i = 0; i < Bsize_ - tmp - 1; i++) array_[i] = (array_[i + tmp] >> siz_) | (array_[i + tmp + 1] << (63 ^ (siz_ - 1)));
                array_[Bsize_ - tmp - 1] = array_[Bsize_ - 1] >> siz_;
            }
            else {
                for (uint64_t i = 0; i < Bsize_ - tmp; i++) array_[i] = array_[i + tmp];
            }
            std :: fill(array_ + Bsize_ - tmp, array_ + Bsize_, 0);
        }
        else __builtin_memset(array_, 0, Bsize_ * sizeof(uint64_t));
        return *this;
    }
    Bitset operator >> (const std :: size_t siz_) const noexcept { Bitset Tmp = *this; Tmp >>= siz_; return Tmp; }
    bool operator != (const Bitset& x) const noexcept { return std :: memcmp(array_, x.array_, Bsize_ * sizeof(uint64_t)); }
    bool operator == (const Bitset& x) const noexcept { return !std :: memcmp(array_, x.array_, Bsize_ * sizeof(uint64_t)); }
    bool operator [] (const std :: size_t pos) const noexcept { return (array_[pos >> 6] >> (pos & 63)) & 1; }
    reference operator [] (std :: size_t pos) noexcept { return reference(*this, pos); }
    friend std :: ostream& operator << (std :: ostream& os, const Bitset& x) { return os << x.to_string(); }
    friend std :: istream& operator >> (std :: istream& is, Bitset& x) {
        char ch; uint64_t p = 0, S = size_; 
        std :: string s;
        while (p < S) {
            if (p == 0) is >> ch;
            else ch = is.get();
            if (ch == 48 or ch == 49) s += ch, ++p;
            else {
                if (p) {
                    x.reset();
                    for (uint64_t i = 0; i < p; i++) {
                        if (s[p - i - 1] == 49) x.array_[i >> 6] |= 1ull << (i & 63);
                    }
                }
                if (is.eof()) return is.clear(), is;
                is.putback(ch);
                if (!p) is.setstate(std :: ios_base :: failbit);
                return is;
            }
        }
        return is;
    }
    #undef bitset
};
//copying ends here
void Main(){
    memset(a,0,sizeof(a));
    ans=Inf,maxr=0;
    read(n);
    for(int i=1,r,c;i<=n;i++){
        read(r),read(c);
        a[r]=max(a[r],c),maxr=max(maxr,r);
    }
    n=maxr;
    for(int i=1;i<=n;i++)
        sum[i]=sum[i-1]+a[i],val[i]=a[i]+i;
    for(int i=1;i<=n;i++)
        sum[i]<<=1,a[i]<<=1;
    maxid=([]()->int{
        int maxv=0,id=0;
        for(int i=1;i<=n;i++)
            if(val[i]>maxv)
                maxv=val[i],id=i;
        return id;
    }());
    //n,maxid together
    auto dp1=[=](int id)->int{
        int ret=Inf;
        //(maxid,n),(id,i)
        static Bitset<(N*N<<1)>f;
        f.reset()/*,g.reset()*/;
        f[(N*N)+n+(n-maxid)]=1/*,
        g[(N*N)-n-(n-maxid)]=1*/;
        for(int i=1,res;i<n;i++){
            res=Inf;
            if(val[i]>val[id]){
                if(i==maxid)[[unlikely]]
                    f<<=(a[i]>>1)/*,g>>=(a[i]>>1)*/;
                else
                    f<<=a[i]/*,g>>=a[i]*/;
                continue;
            }
            if(i==id)[[unlikely]]
                f>>=(a[i]>>1)/*,g<<=(a[i]>>1)*/;
            else
                f=(f<<a[i])|(f>>a[i])/*,
                g=(g<<a[i])|(g>>a[i])*/;
            if(i>=id)[[unlikely]]{
                int val=(i+(i-id))-((sum[n]-sum[i])-(a[maxid]>>1)*(i<maxid));
//                tmp=(f<<((sum[n]-sum[i])-(a[maxid]>>1)*(i<maxid)))>>(i+(i-id));
                res=min(res,int((val>0?(f>>val):(f<<(-val)))._Find_next((N*N)-1))-(N*N));
                if(res==N*N)
                    res=Inf;
                res=min(res,int((N*N)-(val>0?(f>>val):(f<<(-val)))._Find_prev((N*N)+1)));
                if(res==N*N+1)
                    res=Inf;
                if(res!=Inf)
                    ret=min(ret,((sum[n]-((a[maxid]+a[id])>>1)+(n-maxid)+(i-id)+n+i)+res)>>1);
            }
        }
        return ret;
    };
    auto dp2=[=](int id)->int{
        int ret=Inf;
        //(id,n),(maxid,i)
        static Bitset<(N*N<<1)>f;
        f.reset()/*,g.reset()*/;
        f[(N*N)+n+(n-id)]=1/*,
        g[(N*N)-n-(n-id)]=1*/;
        for(int i=1,res;i<n;i++){
            res=Inf;
            if(i==id)[[unlikely]]{
                f<<=(a[i]>>1)/*,g>>=(a[i]>>1)*/;
                continue;
            }
            if(val[i]>val[id]){
                if(i==maxid)[[unlikely]]
                    f>>=(a[i]>>1)/*,g<<=(a[i]>>1)*/;
                else
                    f>>=a[i]/*,g<<=a[i]*/;
            }
            else[[likely]]
                f=(f<<a[i])|(f>>a[i])/*,
                g=(g<<a[i])|(g>>a[i])*/;
            if(i>=maxid)[[unlikely]]{
                int val=(i+(i-id))-((sum[n]-sum[i])-(a[id]>>1)*(i<id));
//                tmp=(f<<((sum[n]-sum[i])-(a[id]>>1)*(i<id)))>>(i+(i-id));
                res=min(res,int((val>0?(f>>val):(f<<(-val)))._Find_next((N*N)-1))-(N*N));
                if(res==N*N)
                    res=Inf;
                res=min(res,int((N*N)-(val>0?(f>>val):(f<<(-val)))._Find_prev((N*N)+1)));
                if(res==N*N+1)
                    res=Inf;
                if(res!=Inf)
                    ret=min(ret,((sum[n]-((a[maxid]+a[id])>>1)+(n-maxid)+(i-id)+n+i)+res)>>1);
            }
        }
        return ret;
    };/*
    for(int i=1;i<=n;i++)
        perm[i]=i;*/
//    shuffle(perm+1,perm+n+1,rng);
    memset(vis,0,sizeof(vis));
    for(int i=1,id;i<=n;i++){
//        id=(n>100?perm[i]:i);
        id=i;
        if(id==maxid||vis[val[id]])
            continue;
        vis[val[id]]=1;
        ans=min({ans,dp1(id),dp2(id)});
    }
    writeln(ans);
    return;
}
signed main(){
//    st=clock();
    for(read(T);T;--T)
        Main();
    return 0;
}
```
