显然有一种方法，可以暴力枚举“?”是“$1$”还是“$0$”，然后统计上每一种结果，复杂度：$O(q2^{\operatorname{number\_of“?”}(S)})=O(q2^l)$。

但还有一种方法，预处理高位前缀和。对于一次只有“$0$”和“?”的询问，将“?”改为“$1$”，查询该位置的前缀和即可。如果同时有“$0$”、“$1$”、“?”可以把“$1$”当作“?”统计结果，此时多统计了很多为“$0$”的情况，通过容斥原理把“$0$”的情况都减去即可，复杂度：$O(l2^l+q2^{\operatorname{builtin\_popcount}(S)})=O(l2^l+q2^l)$。

以此类推还有一种方法，预处理高维后缀和。把“$0$”当作“$?$”……第二种方法反过来即可，复杂度：$O(l2^l+q2^{\operatorname{builtin\_popcount}(\overline{S})})=O(l2^l+q2^l)$。

可以发现上面三种做法都通过不了这道题，怎么办呢？平衡一下它们。

显然有：

$$\min\{\operatorname{number\_of“?”}(S),\operatorname{builtin\_popcount}(S),\operatorname{builtin\_popcount}(\overline{S})\} \le \lfloor\dfrac{l}{3}\rfloor=6$$

哪个方法最小用哪种方法，复杂度：$O(l2^l+q2^{\lfloor\dfrac{l}{3}\rfloor})$。

代码（粘一个火车头跑飞快）：

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace __FastIO
{
    static constexpr size_t BUFFER_SIZE = 1 << 18;
    struct InputHelper
    {
        char buf[BUFFER_SIZE];
        char *end, *cursor;
        bool ok;
        explicit InputHelper() : end(buf + BUFFER_SIZE), cursor(buf + BUFFER_SIZE), ok(true) {}
        static bool is_blank(char c) { return c == ' ' || c == '\t' || c == '\n' || c == '\r'; }
        static bool is_endline(char c) { return c == '\n' || c == EOF; }
        static InputHelper &get_instance()
        {
            static InputHelper in;
            return in;
        }
        void next() { cursor++; }
        InputHelper &set_bad() { return ok = false, *this; }
        template <class T, typename BinaryOperation>
        InputHelper &fill_integer(T &res, BinaryOperation op)
        {
            if (!isdigit(*cursor))
                return set_bad();
            res = op(T(0), *cursor - '0');
            size_t len = 1;
            while (isdigit(*(cursor + len)))
                res = op(res * 10, *(cursor + len++) - '0');
            cursor += len;
            return *this;
        }
        template <size_t BlockSize>
        void reserve()
        {
            size_t a = end - cursor;
            if (a >= BlockSize)
                return;
            if (a > 0)
                memmove(buf, cursor, a);
            cursor = buf;
            size_t b = a + fread(buf + a, 1, BUFFER_SIZE - a, stdin);
            if (b < BUFFER_SIZE)
            {
                end = buf + b;
                *end = EOF;
            }
        }
        const char &getchar_checked() { return reserve<1>(), *cursor; }
        const char &getchar_unchecked() const { return *cursor; }
        template <class T, typename enable_if<is_same<T, __int128_t>::value | (is_signed<T>::value & is_integral<T>::value)>::type * = nullptr>
        InputHelper &operator>>(T &num)
        {
            while (is_blank(getchar_checked()))
                next();
            reserve<40>();
            if (getchar_unchecked() != '-')
                return fill_integer(num, plus<T>());
            next();
            return fill_integer(num, minus<T>());
        }
        template <class T, typename enable_if<is_same<T, __uint128_t>::value | (is_unsigned<T>::value & is_integral<T>::value)>::type * = nullptr>
        InputHelper &operator>>(T &num)
        {
            while (is_blank(getchar_checked()))
                next();
            reserve<40>();
            return fill_integer(num, plus<T>());
        }
        template <class T, typename enable_if<is_same<T, __float128>::value | is_floating_point<T>::value>::type * = nullptr>
        InputHelper &operator>>(T &num)
        {
            bool neg = false, integer = false, decimal = false;
            while (is_blank(getchar_checked()))
                next();
            reserve<50>();
            if (getchar_unchecked() == '-')
            {
                neg = true;
                next();
            }
            if (!isdigit(getchar_unchecked()) && getchar_unchecked() != '.')
                return set_bad();
            if (isdigit(getchar_unchecked()))
            {
                integer = true;
                num = getchar_unchecked() - '0';
                while (next(), isdigit(getchar_unchecked()))
                    num = num * 10 + (getchar_unchecked() - '0');
            }
            if (getchar_unchecked() == '.')
            {
                if (next(), isdigit(getchar_unchecked()))
                {
                    if (!integer)
                        num = 0;
                    decimal = true;
                    T unit = 0.1;
                    num += unit * (getchar_unchecked() - '0');
                    while (next(), isdigit(getchar_unchecked()))
                        num += (unit *= 0.1) * (getchar_unchecked() - '0');
                }
            }
            if (!integer && !decimal)
                return set_bad();
            if (neg)
                num = -num;
            return *this;
        }
        InputHelper &operator>>(char &c)
        {
            while (is_blank(getchar_checked()))
                next();
            if (getchar_checked() == EOF)
                return set_bad();
            c = getchar_checked(), next();
            return *this;
        }
        InputHelper &operator>>(string &s)
        {
            while (is_blank(getchar_checked()))
                next();
            if (getchar_checked() == EOF)
                return set_bad();
            s.clear();
            do
            {
                s += getchar_checked();
                next();
            } while (!is_blank(getchar_checked()) && getchar_checked() != EOF);
            return *this;
        }
        explicit operator bool() { return ok; }
    };
    struct OutputHelper
    {
        char buf[BUFFER_SIZE], temp_buf[50];
        char *end, *cursor, *temp_dot, *temp_cursor;
        uint64_t float_reserve, float_ratio;
        explicit OutputHelper() : end(buf + BUFFER_SIZE), cursor(buf), temp_cursor(temp_buf)
        {
            set_precision(6);
        }
        ~OutputHelper() { flush(); }
        OutputHelper &flush() { return write(), fflush(stdout), *this; }
        static OutputHelper &get_instance()
        {
            static OutputHelper out;
            return out;
        }
        void set_precision(size_t prec)
        {
            float_reserve = prec;
            float_ratio = uint64_t(pow(10, prec));
            temp_dot = temp_buf + prec;
        }
        void putchar(const char &c)
        {
            if (cursor == end)
                write();
            *cursor++ = c;
        }
        void write() { fwrite(buf, 1, cursor - buf, stdout), cursor = buf; }
        template <size_t BlockSize>
        void reserve()
        {
            size_t a = end - cursor;
            if (a >= BlockSize)
                return;
            write();
        }
        template <class T, typename enable_if<is_same<T, __int128_t>::value | (is_signed<T>::value & is_integral<T>::value)>::type * = nullptr>
        OutputHelper &operator<<(T res)
        {
            reserve<40>();
            size_t len = 0;
            if (res >= 0)
            {
                do
                {
                    *(cursor + len++) = '0' + res % 10;
                    res /= 10;
                } while (res);
            }
            else
            {
                putchar('-');
                do
                {
                    *(cursor + len++) = '0' - res % 10;
                    res /= 10;
                } while (res);
            }
            for (int i = 0, j = len - 1; i < j;)
            {
                swap(*(cursor + i++), *(cursor + j--));
            }
            cursor += len;
            return *this;
        }
        template <class T, typename enable_if<is_same<T, __uint128_t>::value | (is_unsigned<T>::value & is_integral<T>::value)>::type * = nullptr>
        OutputHelper &operator<<(T res)
        {
            reserve<40>();
            size_t len = 0;
            do
            {
                *(cursor + len++) = '0' + res % 10;
                res /= 10;
            } while (res);
            for (int i = 0, j = len - 1; i < j;)
            {
                swap(*(cursor + i++), *(cursor + j--));
            }
            cursor += len;
            return *this;
        }
        template <class T, typename enable_if<is_same<T, __float128>::value | is_floating_point<T>::value>::type * = nullptr>
        OutputHelper &operator<<(T res)
        {
            if (res < 0)
            {
                putchar('-');
                return *this << -res;
            }
            res *= float_ratio;
            uint64_t integer = res;
            if (res - integer >= 0.5 - 1e-10)
                integer++;
            do
            {
                *temp_cursor++ = '0' + integer % 10;
                integer /= 10;
            } while (integer);
            if (temp_cursor > temp_dot)
            {
                do
                {
                    putchar(*--temp_cursor);
                } while (temp_cursor > temp_dot);
                putchar('.');
            }
            else
            {
                putchar('0');
                putchar('.');
                for (int i = temp_dot - temp_cursor; i--;)
                {
                    putchar('0');
                }
            }
            do
            {
                putchar(*--temp_cursor);
            } while (temp_cursor > temp_buf);
            return *this;
        }
        OutputHelper &operator<<(const char &res)
        {
            putchar(res);
            return *this;
        }
        OutputHelper &operator<<(const char *res)
        {
            while (res && *res)
                putchar(*res++);
            return *this;
        }
        OutputHelper &operator<<(const string &res) { return *this << res.data(); }
    };
}
template <typename T>
inline void _db(T x) { cerr << " [" << x << "]"; }
template <typename T, typename... Args>
inline void _db(T x, Args... temps) { _db(x), _db(temps...); }
#define de(...) cerr << " " << __FUNCTION__ << "(): line " << __LINE__ << " >  " << #__VA_ARGS__ << " =", _db(__VA_ARGS__), cerr << endl
// #define ONLINE_JUDGE
#ifdef ONLINE_JUDGE
#define cin __FastIO::InputHelper::get_instance()
#define cout __FastIO::OutputHelper::get_instance()
#define endl '\n'
#endif
#include <bits/stdc++.h>
using namespace std;
const int N = 2e6;
int n, q, a[N], top, sum[N], fsum[N];
string s;

int main() {
    cin >> top >> q;
    n  = 1 << top;
    cin >> s;
    
    for (int i = 0; i < n; i++) fsum[i] = sum[i] = a[i] = s[i] - '0';
    for (int i = 0; i < top; i++) {
        for (int S = 0; S < n; S++) {
            if ((S >> i) & 1) sum[S] += sum[S ^ (1 << i)];
        }
    }
    for (int i = 0; i < top; i++) {
        for (int S = n - 1; S >= 0; S--) {
            if (!((S >> i) & 1)) fsum[S] += fsum[S ^ (1 << i)];
        }
    }
    while (q--) {
        cin >> s;
        int cnt = 0, cnt1 = 0, cnt0 = 0;
        for (int i = 0; i < top; i++) {
            cnt <<= 1; cnt1 <<= 1; cnt0 <<= 1;
            if (s[i] == '?') cnt |= 1;
            else if (s[i] == '0') cnt0 |= 1;
            else cnt1 |= 1;
        }
        int ans = 0, x = __builtin_popcount(cnt), y = __builtin_popcount(cnt1), z = __builtin_popcount(cnt0);
        if (x <= y && x <= z) {
            for (int S = cnt; ; S = (S - 1) & cnt) {
                ans += a[S | cnt1];
                if (S == 0) break;
            }
        } else if (y < x && y < z) {
            ans = sum[cnt |= cnt1];
            for (int S = cnt1; S; S = (S - 1) & cnt1) {
                ans += (__builtin_popcount(S) & 1 ? -1 : 1) * sum[~S & cnt];
            }
        } else {
            ans = fsum[cnt1];
            for (int S = cnt0; S; S = (S - 1) & cnt0) {
                ans += (__builtin_popcount(S) & 1 ? -1 : 1) * fsum[S |  cnt1];
            }
        }
        cout << ans << endl;
    }
    return 0;
}
```
