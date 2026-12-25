感谢铃老师教会我这道题。

地鼠一定是从左向右打的。于是可以设 $f_{i,j}$ 表示只考虑前 $i$ 个地鼠，打 $j$ 次的答案。转移时讨论第 $i$ 个地鼠什么时候被打，显然要求 $i-l<j\le i$。于是我们可以写出转移：
$$f_{i,j}\gets f_{i-1,j-k}+\frac{(2a-k+1)k}{2}$$
考虑优化。注意到 $f$ 初始值是 $0$，每次相当于卷上一个二次函数，所以 $f$ 也是凸的。那么 $f$ 和二次函数的卷积就是合并凸包，能上闵可夫斯基和。具体地，我们直接维护两个函数的差分值，然后做归并排序就能实现卷积。于是我们有了个 $O(n^2)$ 代码：
::::info[$O(n^2)$]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5010;
int n, m, dp[2][N];
signed main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> m >> n;
	for(int i = 1, x, ans = 0; i <= n; i++) {
		cin >> x;
		int lst = i & 1, nxt = lst ^ 1;
		int L = max(1ll, i - m + 1);
		for(int j = L, p = L; j <= i; j++)
			dp[nxt][j] = dp[lst][p] > x ? dp[lst][p++] : x--;
		if(i >= m) ans += dp[nxt][i - m + 1], cout << ans << ' ';
	}
	return 0;
}
```
::::
这个还能优化吗？当然是能的，把这些操作放到权值树上，你发现相当于：
* 加入 $[1,a_i]$。
* 保留最大的至多 $l$ 个点。
* $i\ge l$ 时找出最大值贡献答案并删除。

显然都能在权值树上完成，复杂度 $O(n\log V)$，有点卡常。

~注意到空间复杂度也是这个，不过没卡。~
::::info[$O(n\log V)$]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int N = 1000010, inf = 1e9;
int n, m, idx, rt;
int sk[N * 24], top;
struct pSGT { int lson, rson, siz, tag;} tr[N * 24];
#define ls(x) tr[x].lson
#define rs(x) tr[x].rson
void ck(int &x) { if(!x) x = (top ? sk[top--] : ++idx);}
void pushdown(int x, int l, int mid, int r) {
	if(tr[x].tag) {
		ck(ls(x)), ck(rs(x));
		tr[ls(x)].tag += tr[x].tag;
		tr[ls(x)].siz += tr[x].tag * (mid - l + 1);
		tr[rs(x)].tag += tr[x].tag;
		tr[rs(x)].siz += tr[x].tag * (r - mid);
		tr[x].tag = 0;
	}
}
void insert(int &x, int l, int r, int pos) {
	ck(x);
	if(r <= pos) return tr[x].siz += r - l + 1, ++tr[x].tag, void();
	int mid = (l + r) >> 1;
	pushdown(x, l, mid, r);
	insert(ls(x), l, mid, pos);
	if(mid < pos) insert(rs(x), mid + 1, r, pos);
	tr[x].siz = tr[ls(x)].siz + tr[rs(x)].siz;
}
void clear(int &x) {
	if(!x) return;
	if(ls(x)) clear(ls(x));
	if(rs(x)) clear(rs(x));
	tr[x] = {0, 0, 0, 0};
	sk[++top] = x, x = 0;
}
void del(int x, int l, int r, int k) {
	if(!x || k >= tr[x].siz) return;
	tr[x].siz = k;
	if(l == r) return;
	int mid = (l + r) >> 1;
	pushdown(x, l, mid, r);
	if(k > tr[rs(x)].siz) del(ls(x), l, mid, k - tr[rs(x)].siz);
	else clear(ls(x)), del(rs(x), mid + 1, r, k);
}
int getmx(int x, int l, int r) {
	if(!tr[x].siz) return 0;
	if(l == r) { tr[x].siz--; return l;}
	int res = 0, mid = (l + r) >> 1;
	pushdown(x, l, mid, r);
	res = getmx(rs(x), mid + 1, r);
	if(!res) res = getmx(ls(x), l, mid);
	tr[x].siz = tr[ls(x)].siz + tr[rs(x)].siz;
	return res;
}
namespace IO{
	char buff[1<<21],*P1OfFastIO=buff,*P2OfFastIO=buff;
	#define getch() (P1OfFastIO==P2OfFastIO&&(P2OfFastIO=((P1OfFastIO=buff)+fread(buff,1,1<<21,stdin)),P1OfFastIO==P2OfFastIO)?EOF:*P1OfFastIO++)
	template<typename T>
	void read(T &x){char CHOfFastIO=getch();int fl=1;x=0;while(CHOfFastIO>'9'||CHOfFastIO<'0'){if(CHOfFastIO=='-')fl=-1;CHOfFastIO=getch();}while(CHOfFastIO<='9'&&CHOfFastIO>='0'){x=x*10+CHOfFastIO-48;CHOfFastIO=getch();}x*=fl;}
	template<typename T,typename ...Args>
	void read(T &x,Args& ...args){read(x);read(args...);}
	char obuf[1<<21],*P3OfFastIO=obuf;
	inline void putch(char CHOfFastIO){if(P3OfFastIO-obuf<(1<<21))*P3OfFastIO++=CHOfFastIO;else fwrite(obuf,P3OfFastIO-obuf,1,stdout),P3OfFastIO=obuf,*P3OfFastIO++=CHOfFastIO;}
	char CHOfFastIO[100];template<typename T>
	void write(T x){if(!x)return putch('0');if(x<0)putch('-'),x*=-1;int top=0;while(x)CHOfFastIO[++top]=x%10+48,x/=10;while(top)putch(CHOfFastIO[top]),top--;}
	template<typename T,typename ...Args>
	void write(T x,Args ...args){write(x);write(args...);}
	inline void flush(){fwrite(obuf,P3OfFastIO-obuf,1,stdout);}
}using namespace IO;
signed main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	read(m), read(n);
	ll ans = 0;
	for(int i = 1, x; i <= n; i++) {
		read(x);
		if(x >= 1) insert(rt, 1, inf, x);
		int Keep = (i >= m ? m : i);
		del(rt, 1, inf, Keep);
		if(i >= m) ans += getmx(rt, 1, inf), cout << ans << ' ';
	}
	return 0;
}
```

::::
