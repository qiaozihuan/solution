给一个较为简洁的做法。

设 $ans_i$ 为 第 $1 \sim i$ 个质数都出现过的集合个数，最后随便容斥一下可以还原出答案序列。

对于 $\sqrt n$ 为界，两半的质数分开考虑。

### 小质数

小质数最多有 $14$ 个，支持一些复杂度很大的做法。

注意到对于一个小质数集合 $S$，计算有多少个数集合 $T$ 包含它是不简单的，但是不包含它是简单的，设 $p(S)$ 为 $1 \sim n$ 中有多少个数不包含 $S$ 中的质因子，那么容斥一下可以得到：

$$ans_i = \sum_{S \in \{1, 2, ..., i\}}(-1)^{|S|} 2^{p(S)}$$

其中 $p(S)$ 可以用高维前缀和得到。

### 大质数

容易发现最多只有一个大质数 $x$ 能够出现在一个数上，此时我们更近一步，对于小质数集合 $S$ 设 $g_x(S)$ 为 $p(S)$ 所代表的数中又有多少个数是能被 $x$ 整除的，由于 $g_x(S)$ 所代表的数一定不交，利用一样的手法，我们对小质数容斥，大质数直接乘上贡献，得到：

$$ans_{i + lim} = \sum_{S \in \{1, 2, ..., n\}}(-1)^{S} 2^{p(S) - \sum_{j = 1}^i g_{v_j}(S)} \prod_{j = 1}^i(2^{g_{v_j}(S)} - 1)$$

其中 $-1$ 是因为不能不选，$g_x(S)$ 可以通过对前缀暴力扫描得到。

---

复杂度容易发现是正确的，将两部分合在一起写即可。

Code：

```cpp
#include <bits/stdc++.h>

using namespace std;

#define int long long
#define fir first
#define sec second
#define mkp make_pair 
#define pb push_back
#define lep( i, l, r ) for ( int i = ( l ); i <= ( r ); ++ i )
#define rep( i, r, l ) for ( int i = ( r ); i >= ( l ); -- i )

typedef unsigned long long ull;
typedef long long ll;
typedef long double ld;
typedef pair < int, int > pii;
typedef __int128 i128;

template < class type > inline void chkmin ( type &x, type y ) { x = ( x <= y ? x : y ); }
template < class type > inline void chkmax ( type &x, type y ) { x = ( x >= y ? x : y ); }

const int N = 2005;
const int mod = 998244353;

int n;
int ans[N], cnt[1 << 14], c[1 << 14], c2[1 << 14][305], pw[N], d[N], pre[1 << 14][45], pre2[1 << 14][305], pre3[1 << 14][305];
vector < int > sp, p;

inline bool check ( int x ) {
  if ( x == 1 ) {
    return false;
  }
  for ( int i = 2; i * i <= x; i ++ ) {
    if ( x % i == 0 ) {
      return false;
    }
  }
  return true;
}

void Solve () {
  cin >> n;
  if ( n == 1 ) {
    cout << 2;
    return ;
  }
  if ( n == 2 ) {
    cout << 10;
    return ;
  }
  if ( n == 3 ) {
    cout << 24;
    return ;
  }
  pw[0] = 1;
  for ( int i = 1; i <= n; i ++ ) {
    pw[i] = pw[i - 1] * 2 % mod;
    if ( check ( i ) ) {
      p.push_back ( i );
      if ( i * i <= n ) {
        sp.push_back ( i );
      }
    }
  }
  for ( int i = n + 1; i; i ++ ) {
    if ( check ( i ) ) {
      p.push_back ( i );
      break;
    }
  }
  for ( int i = 1; i <= n; i ++ ) {
    int st = 0;
    for ( int j = 0; j < sp.size (); j ++ ) {
      if ( i % sp[j] == 0 ) {
        st |= ( 1 << j );
      }
    }
    cnt[st] ++, d[i] = st;
  }
  for ( int i = 0; i < sp.size (); i ++ ) {
    for ( int j = 0; j < ( 1 << sp.size () ); j ++ ) {
      if ( j & ( 1 << i ) ) {
        cnt[j] += cnt[j ^ ( 1 << i )];
      }
    }
  }
  for ( int s = 0; s < ( 1 << sp.size () ); s ++ ) {
    c[s] = cnt[( 1 << sp.size () ) - 1 - s];
  }
  for ( int i = 0; i < sp.size (); i ++ ) {
    for ( int s = 0; s < ( 1 << i + 1 ); s ++ ) {
      if ( __builtin_popcount ( s ) & 1 ) {
        ans[i] -= pw[c[s]];
        ans[i] %= mod;
      }
      else {
        ans[i] += pw[c[s]];
        ans[i] %= mod;
      }
    }
  }
  for ( int s = 0; s < ( 1 << sp.size () ); s ++ ) {
    for ( int i = 1; i <= 44; i ++ ) {
      pre[s][i] = pre[s][i - 1] + ( ( d[i] & s ) == 0 );
      pre[s][i] %= mod;
    }
  }
  for ( int i = sp.size (); i < p.size (); i ++ ) {
    for ( int s = 0; s < ( 1 << sp.size () ); s ++ ) {
      c2[s][i] = pre[s][n / p[i]];
    }
  }
  for ( int s = 0; s < ( 1 << sp.size () ); s ++ ) {
    for ( int i = sp.size (); i < p.size (); i ++ ) {
      pre2[s][i] = pre2[s][i - 1] + c2[s][i];
      pre2[s][i] %= mod;
    }
    pre3[s][sp.size () - 1] = 1;
    for ( int i = sp.size (); i < p.size (); i ++ ) {
      pre3[s][i] = pre3[s][i - 1] * ( pw[c2[s][i]] - 1 ) % mod;
    }
  }
  for ( int i = sp.size (); i < p.size (); i ++ ) {
    for ( int s = 0; s < ( 1 << sp.size () ); s ++ ) {
      if ( __builtin_popcount ( s ) & 1 ) {
        ans[i] -= pw[c[s] - pre2[s][i]] * pre3[s][i] % mod;
        ans[i] %= mod;
      }
      else {
        ans[i] += pw[c[s] - pre2[s][i]] * pre3[s][i] % mod;
        ans[i] %= mod;
      }
    }
  }
  int out = ( pw[n] - ans[0] ) * 2 % mod;
  for ( int i = p.size () - 1; i >= 0; i -- ) {
    for ( int j = i + 1; j < p.size (); j ++ ) {
      ans[i] -= ans[j];
      ans[i] %= mod;
    }
    if ( i + 1 < p.size () ) {
      out += ans[i] * p[i + 1] % mod;
      out %= mod;
    }
  }
  cout << ( out + mod ) % mod << endl;
}

signed main () {
#ifdef judge
  freopen ( "Code.in", "r", stdin );
  freopen ( "Code.out", "w", stdout );
  freopen ( "Code.err", "w", stderr );
#endif
  Solve ();
  return 0;
}
```
