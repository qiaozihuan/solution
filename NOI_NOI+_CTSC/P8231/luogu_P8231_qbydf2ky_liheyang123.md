整体二分好题，二分天数，然后对于每一天，用 BIT 维护状态，问题变成了二维平面上的的单点加，区间和，此处可以二分枚举最后一个盈利的天，代码很板。
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef long double ld;
typedef pair<int, int> PII;
#define int ll

namespace IO {
	const int BUF_SIZE = 1 << 20;
	char inbuf[BUF_SIZE], outbuf[BUF_SIZE];
	char *p1 = inbuf, *p2 = inbuf;
	int outpos = 0;
	inline char getchar() {
		if (p1 == p2) {
			p1 = inbuf;
			p2 = inbuf + fread(inbuf, 1, BUF_SIZE, stdin);
			if (p1 == p2) return EOF;
		}return *p1++;
	}
	inline int read() {
		int x = 0, f = 1;
		char ch = getchar();
		while (ch < '0' || ch > '9') { if (ch == '-') f = -1; ch = getchar(); }
		while (ch >= '0' && ch <= '9') { x = (x << 1) + (x << 3) + (ch - '0'); ch = getchar(); }
		return x * f;
	}
	inline void write(int x) {
		if (outpos >= BUF_SIZE - 32) { fwrite(outbuf, 1, outpos, stdout); outpos = 0;}
		if (x < 0) { outbuf[outpos++] = '-'; x = -x; }
		char temp[12];
		int len = 0;
		do { temp[len++] = x % 10 + '0'; x /= 10; } while (x);
		while (len--) outbuf[outpos++] = temp[len];
		outbuf[outpos++] = ' ';
	}
	inline void flush() {if (outpos) fwrite(outbuf, 1, outpos, stdout); outpos = 0;}
}using namespace IO;

const int N = 510;
const int Q = 5e5 + 10;
int n, m, q, t, ans[Q];
struct farm{
	int l, r, L, R, b, pos;
}F[Q];
struct evt{
	struct P{int x, y, z;};
	int p;
	vector<P> v;
}e[Q];

ll tr[N][N];
void add(int x, int _y, int v){ 
	for(; x <= n; x += (x & -x)) 
		for(int y = _y; y <= m; y += (y & -y)) tr[x][y] += v; 
}
ll query(int x, int _y){
	ll res = 0; 
	for(; x; x -= (x & -x)) 
		for(int y = _y; y; y -= (y & -y))
			res += tr[x][y]; 
	return res;
}
// 此处笔者直接传入了需要被处理的农场，你当然可以传入编号，或者调整原本农场的顺序然后传入下标范围
void solve(int L, int R, vector<farm> f){
	if(L == R) {
		for(auto ev : e[L].v) add(ev.x, ev.y, -ev.z);
		for(auto c : f) ans[c.pos] = L;
		return;
	}
	int mid = L + R >> 1;
	for(int i = L; i <= mid + 1; i++) 
		for(auto ev : e[i].v) add(ev.x, ev.y, -ev.z);
		
	vector<farm> f1, f2;
	for(auto c : f){
		ll sum = 0;
		int l = c.l, r = c.r, L = c.L, R = c.R, p = c.b;
		sum = query(L, R) - query(l - 1, R) - query(L, r - 1) + query(l - 1, r - 1);
		if(sum < p) f1.push_back(c);
		else f2.push_back(c);
	}
	for(int i = L; i <= mid + 1; i++) 
		for(auto ev : e[i].v) add(ev.x, ev.y, +ev.z);
	solve(L, mid, f1), solve(mid + 1, R, f2);
}

signed main(){
	n = read(), m = read(); vector<farm> ini;
	for(int i = 1; i <= n; i++){
		for(int j = 1; j <= m; j++){
			int a = read();
			add(i, j, a);
		}
	} memset(ans, -1, sizeof ans);
	q = read();
	for(int i = 1; i <= q; i++){
		int l = read(), r = read(), L = read();
		int R = read(), d = read();
		F[i] = {l, r, L, R, d, i};
		ini.push_back(F[i]);
	}
	t = read();
	for(int i = 1; i <= t; i++){
		e[i].p = read();
		for(int j = 1; j <= e[i].p; j++){
			int x = read(), y = read(), z = read();
			e[i].v.push_back({x, y, z});
		}
	} 
	solve(0, t, ini);
	for(int i = 1; i <= q; i++) write(ans[i] == t ? -1 : ans[i]);
	flush();
	return 0;
}
```
