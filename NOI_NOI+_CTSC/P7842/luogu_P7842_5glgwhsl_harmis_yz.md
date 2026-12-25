## 分析

记 $c_i = \sum\limits_{k=1}^{sum_i}b_{a_{i_{k}}}$，$d_i = \{i_1,i_2,\dots, i_{sum_i}\}$。

那么 $i$ 能转移给 $j$ 的条件就是：

1. $i < j$。
2. $c_i + w\ge c_j$。
3. $d_i \subseteq d_j$。

定义状态函数 $f_i$ 为最后获得成就 $i$ 时最大分数。上 CDQ 分治优化，$d_i\subseteq d_j$ 可以直接折半。时间复杂度 $O(2^{\frac{n}{2}}m\log m)$。


## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
// #define int long long
#define re register
#define U(i, x, y) for(re int i = (x); i <= (y); ++ i)
#define D(i, x, y) for(re int i = (x); i >= (y); -- i)
#define UU(i, x, y) for(re int i = (x); i < (y); ++ i)
#define DD(i, x, y) for(re int i = (x); i > (y); -- i)
#define il inline
#define pii pair<int, int>
#define x first
#define y second
#define gc getchar()
#define rd read()
#define debug() puts("------------")

namespace yzqwq{
	il int read(){
		int x = 0, f = 1; char ch = gc;
		while(ch < '0' || ch > '9'){ if(ch == '-') f = -1; ch = gc;}
		while(ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = gc;
		return x * f;
	}
	il int qmi(int a, int b, int p){
		if(a == 0) return 0;
		int ans = 1;
		while(b){
			if(b & 1) ans = ans * a % p;
			a = a * a % p, b >>= 1;
		}
		return ans;
	}
	il int gcd(int a, int b){
		if(!b) return a;
		return gcd(b, a % b);
	}
	il int lcm(int a, int b){
		return a / gcd(a, b) * b;
	}
	il void exgcd(int a, int b, int &x, int &y){
		if(! b) return x=1, y=0, void(0);
		exgcd(b, a % b, x, y);
		int t = x;
		x = y, y = t - a / b * x;
		return ;
	}
	struct lb{
        int d[65];
        il void print(){
            for(re int i=0;i<63;++i)
            if(d[i]) printf("%lld:%lld\n",i,d[i]);
            return ;
        }
        lb(){memset(d,0,sizeof(d));}
		il void cle(){
			memset(d,0,sizeof(d));
		}
        il bool operator +=(int x){
            for(re int i=62;i>=0;--i){
                if(!(x&(1ll<<i))) continue;
                if(d[i]) x^=d[i];
                else return d[i]=x, 0;
            }
            return 1;
        }
		il bool insert(int x){
			D(i, 63, 0){
                if(!((x >> i) & 1)) ;
				else{
               	 	if(d[i]) x^=d[i];
               	 	else return d[i]=x, 0;
				}
            }
            return 1;
		}
        int& operator [](int x){
            return d[x];
        }
        il void operator +=(lb &x){
            for(re int i=62;i>=0;--i)
            if(x[i]) *this+=x[i];
            return ;
        }
        il friend lb operator +(lb &x,lb &y){
            lb z=x;
            for(re int i=62;i>=0;--i)
            if(y[i]) z+=y[i];
            return z;
        }
        il int Max_calc(){
            int ans=0;
            for(re int i=62;i>=0;--i)
            if((ans^d[i])>ans) ans^=d[i];
            return ans;
        }
    };
	mt19937 rnd(time(0));
}
namespace fwt{
	const int M = 3;
	int C0[M][M], G0[M];
	il void FWT(int *f, int C, int n){
		for(re int len = 1; len < n; len *= C){
			for(re int l = 0; l < n; l += len * C){
				for(re int i = l; i < l + len; ++ i){
					for(re int k = 0; k < C; ++ k){
						G0[k] = f[i + k * len];
						f[i + k * len] = 0;
					}
					for(re int i0 = 0; i0 < C; ++ i0)
					for(re int k = 0; k < C; ++ k){
						f[i + i0 * len] += G0[k] * C0[i0][k];
					}
				}
			}
		}
		return ;
	}
}
using namespace yzqwq;
// using namespace fwt;

const int N = 1e5 + 10;
int n, m, w;
struct node{
    int v, i, b, c;
} p[N];
int f[N], b[N];
int g[1 << 9][1 << 9];

il void cdq(int l, int r){
    if(l >= r) return ;
    int mid = l + r >> 1;
    cdq(l, mid);
    sort(p + l, p + mid + 1, [](node x, node y){
        return x.b > y.b;
    });
    sort(p + mid + 1, p + r + 1, [](node x, node y){
        return x.b > y.b;
    });
    int i = mid + 1, j = l - 1;
    for(; i <= r; ++ i){
        while(j + 1 <= mid && p[j + 1].b + w >= p[i].b){
            ++ j;
            int X = (p[j].c >> 9), Y = (p[j].c & ((1 << 9) - 1));
            U(y, 0, (1 << 9) - 1) if((y & Y) == Y) g[X][y] = max(g[X][y], f[p[j].i]);
        }
        {
            int X = (p[i].c >> 9), Y = (p[i].c & ((1 << 9) - 1));
            U(x, 0, (1 << 9) - 1) if((x & X) == x) f[p[i].i] = max(f[p[i].i], g[x][Y] + p[i].v);
        }   
    }
    while(j >= l){
        int X = (p[j].c >> 9), Y = (p[j].c & ((1 << 9) - 1));
        U(y, 0, (1 << 9) - 1) if((y & Y) == Y) g[X][y] = 0;
        -- j;
    }
    sort(p + mid + 1, p + r + 1, [](node x, node y){
        return x.i < y.i;
    });   
    cdq(mid + 1, r);
    return ;
}

il void solve(){ 
    n = rd, m = rd, w = rd;
    U(i, 1, n) b[i] = rd;
    U(i, 1, m){
        p[i].v = rd, p[i].i = i;
        int c = rd;
        while(c --){
            int x = rd;
            p[i].c += (1 << (x - 1));
            p[i].b += b[x];
        }
    }
    U(i, 1, m) f[i] = p[i].v;
    cdq(1, m);
    int res = 0;
    U(i, 1, m) res = max(res, f[i]);
    cout << res << "\n";
	return ;
}

signed main(){
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
	int t = 1; while(t--)
	solve();
	return 0;
}
```
