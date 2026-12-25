题意：一个酒店有无穷多个房间，编号为 $0,1,2, \cdots$。每个房间只能住一个人。若一个人数为无穷的团体要入住酒店，则原先住在 $i$ 号酒店的人挪到 $2i$ 号酒店，新团体的人一次住在奇数号房间里。若一个人数为有限数 $m$ 的团体要入住，则原先住在 $i$ 号房间的人挪到 $i + m$ 号房间。给定 $q$ 次操作。```1 k``` 若 $k = 0$ 表示入住人数为无穷的团体，否则入住人数为 $k$ 的团体。```2 g x```  查询编号为 $g$ 的团体占据的房间中第 $x$ 小的房间编号，对 $10^9 + 7$ 取模。```3 x``` 查询第 $x$ 号房间的客人来自哪个团体。$q \le 3 \times 10^5$。

手动模拟一下小样例可以发现一个团体的所有房间编号为一个一次函数 $ax+b$。当入住一个人数为 $m$ 的团体后 $b \gets b + m$，入住一个人数为无穷的团体后，$a \gets 2a$。可以通过打全局 tag 来完成操作1、2。关键在于操作 3，可以采用反向回溯的方法。对于一次入住，若人数为 $k$ 那么如果 $x < k$ 则 $x$ 属于当前团体，否则入住前是 $x - k$，继续回溯。若入住人数无限，那么如果 $x$ 为奇数，则属于当前团体，否则入住前为 $\frac{x}{2}$，继续回溯。朴素的暴力会导致如果有限入住次数非常多会超时，而一次无限入住会导致 $x \gets \frac{x}{2}$，因此至多进行 $O(\log x)$ 次无限入住。所以可以一次处理所有连续的有限入住，一个连续段内用二分处理即可。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef __int128 i128;
typedef complex<double> cplx;
typedef unordered_map < int, int > umpii;
typedef unordered_map < ll, ll > umpll;
typedef pair < int, int > pii;
typedef pair < ll, ll > pll;
typedef priority_queue < int, vector< int >, greater< int > > pqi;
typedef priority_queue < ll, vector< ll >, greater< ll > > pql;
#define mpr make_pair
#define FT first
#define SD second
#define isd isdigit
#define pb push_back
#define gcd __gcd
#define vc vector
#define lowbit(p) (p & (-p))
#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)
#define unmp unordered_map
const int inf = 0x3f3f3f3f;
const double eps = 1e-6;
const double pi = acos(-1);
void cpy(int *a, int *b, int n) {
    memcpy(a,b,sizeof(int)*(n));
}
void clr(int *a, int n) {
    memset(a,0,sizeof(int)*(n));
}
inline int read(){
    char ch=getchar();
    int x=0,f=1;
    while(ch>'9'||ch<'0'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
inline void print(ll num){
    if(num<0){putchar('-');num*=-1;}
    if(num>9) print(num/10);
    putchar(num%10+'0');
}
const int md = 1e9 + 7;
const int N = 3e5+ 5;
struct opt{
	int tp, k, b, z, id, pos;
} a[N]; 
struct seg{
	int st;
	vc < ll > prx;
}b[N];
ll A = 1, B, pw[N], q, totb = 1, Z, tot;
vc < int > v;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin >> q;
    pw[0] = 1;
	for (int i = 1; i <= q; i++)
		pw[i] = 1ll * pw[i - 1] * 2 % md; 
	for (int i = 1, op, x, y, ans, tmp, idx; i <= q; i++) {
		cin >> op;
		if (op == 1) {
			++tot;
			cin >> a[tot].k;
			if (a[tot].k > 0) {
				B = (B + a[tot].k) % md;
				a[tot].tp = 1;
				if (b[totb].prx.empty()) {
					b[totb].st = tot;
					b[totb].prx.pb(0);
				}
				b[totb].prx.pb(b[totb].prx.back() + a[tot].k);
				a[tot].id = totb;
				a[tot].pos = b[totb].prx.size() - 1;
				v.pb(tot);
			}
			else {
				A = 2ll * A % md;
				B = 2ll * B % md;
				Z++;
				a[tot].tp = 0;
				totb++;
			} 
			a[tot].z = Z;
			a[tot].b = B;
		}
		else if (op == 2) {
			cin >> x >> y;
			if (x == 0) 
				ans = (pw[Z] * (y - 1) % md + B + md) % md;
			else 
				ans = (1ll * pw[Z - a[x].z] * (a[x].tp == 1 ? y - 1 : 2ll * y - 1) % md + B - 1ll * pw[Z - a[x].z] * a[x].b % md + md) % md;
			cout << ans << '\n';
		}
		else {
			cin >> x;
			idx = tot;
			bool flag = 0;
			while (idx >= 1) {
				if (x == 0) {
					if (a[idx].tp == 1) 
						ans = idx;
					else {
						auto it = upper_bound(v.begin(), v.end(), idx);
						ans = (it == v.begin() ? 0 : *(--it));
					}
					flag = 1;
					break;
				}
				if (a[idx].tp == 0) {
					if (x % 2 == 1) {
						ans = idx;
						flag = 1;
						break;
					}
					else {
						x >>= 1;
						idx--;
					}
				}
				else {
					int id = a[idx].id, pos = a[idx].pos;
					int l = 1, r = pos, res = 0, mid;
					if (b[id].prx[pos] <= x) {
						x -= b[id].prx[pos];
						idx = b[id].st - 1;
						continue;
					}
					while (l <= r) {
						mid = (l + r) >> 1;
						if (b[id].prx[pos] - b[id].prx[mid - 1] > x) {
							res = mid;
							l = mid + 1;
						}
						else 
							r = mid - 1;
					}
					ans = b[id].st + res - 1;
					flag = 1;
				 	break;
				}
			}
			if (!flag)
				ans = 0;
			cout << ans << '\n';
		}
	} 
    return 0;
}
```
