我们先求出凸包，然后考虑构造凹多边形。

因为凹多边形面积需要最大，因此只需要在凸包内选择一个点 $P$ 和凸包的一条边 $AB$，把多边形的边 $AB$ 变成 $AP$ 和 $PB$ 即可。

另外，如果不存在这个点报告无解即可。

可以看出问题转化为最小化三角形 $PAB$ 的面积，显然靠内侧的点面积更大，**因此 $P$ 点在凸包内侧点的凸包上。**

于是做法就是先求一次凸包然后对凸包里面的点再求一次凸包，接着对大凸包做旋转卡壳，对于边 $P_iP_{i+1}$ 维护点 $Q$ 满足 $\overrightarrow{QP_i}\times \overrightarrow{QP_{i+1}}$ 最小即可。

:::success[code]{open}
```cpp
# include <bits/stdc++.h>
# define max(a,b) ((a)>(b) ? (a) : (b))
# define min(a,b) ((a)<(b) ? (a) : (b))
# define abs(a) ((a)> 0  ? (a) : -(a))
# define space ' '
# define endl '\n'
# define int long long
using namespace std;
const int maxn = 1e5 + 5;

struct vec{
	int x, y, id;
};

vec operator - (const vec &a, const vec &b) {
	return {a.x - b.x, a.y - b.y, a.id};
}

int operator * (const vec &a, const vec &b) {
	return a.x * b.y - b.x * a.y;	
}

bool operator < (const vec &a, const vec &b) {
	return (a.x == b.x ? a.y < b.y : a.x < b.x);
}

vec p[maxn], q[maxn], s[maxn], t[maxn];
//所有点、去除大凸包后的点、大凸包、小凸包 

bool vis[maxn];
int n, ss, st;
void solve() {
	cin >> n;
	ss = st = 0;
	for (int i = 1; i <= n; i ++) {
		cin >> p[i].x >> p[i].y;
		p[i].id = i;
		vis[i] = false; 
	}
	sort(p + 1, p + 1 + n);
	s[++ss] = p[1];
	for (int i = 2; i <= n; i ++) {
		while (ss >= 2 && (s[ss] - s[ss-1]) * (p[i] - s[ss]) <= 0) ss --;
		s[++ss] = p[i]; 
	}
	int tmp = ss;
	for (int i = n - 1; i >= 1; i --) {
		while (ss >= tmp + 1 && (s[ss] - s[ss-1]) * (p[i] - s[ss]) <= 0) ss --;		
		s[++ss] = p[i];
	}
	
	for (int i = 1; i < ss; i ++) vis[s[i].id] = true;
	
	int m = 0;
	for (int i = 1; i <= n; i ++) {
		if (!vis[p[i].id]) {
			q[++m] = p[i];
		}
	}
	
	if (!m) {
		cout << -1 << endl;
		return ;
	}
	
	
	
	t[++st] = q[1];
	for (int i = 2; i <= m; i ++) {
		while (st >= 2 && (t[st] - t[st - 1]) * (q[i] - t[st]) <= 0) st --;
		t[++st] = q[i];
	}
	tmp = st;
	for (int i = m - 1; i >= 1; i --) {
		while (st >= tmp + 1 && (t[st] - t[st - 1]) * (q[i] - t[st]) <= 0) st --;
		t[++st] = q[i];
	}
	
	int ans = LLONG_MAX;
	if (m > 1) {
		int ptr = -1, minx = LLONG_MAX;
		for (int i = 1; i < st; i ++) {
			if (abs((s[1] - t[i]) * (s[2] - t[i])) < minx) {
				minx = abs((s[1] - t[i]) * (s[2] - t[i]));
				ptr = i;
			}
		}	
		for (int i = 1; i < ss; i ++) {
			while (abs((s[i] - t[ptr]) * (s[i+1] - t[ptr])) > abs((s[i] - t[ptr + 1]) * (s[i+1] - t[ptr + 1]))) {
				ptr ++;
				if (ptr == st) ptr = 1;
			}
			ans = min(ans, abs((s[i] - t[ptr]) * (s[i+1] - t[ptr])));
		}
	} else {
		for (int i = 1; i < ss; i ++) {
			ans = min(ans, abs((s[i] - t[1]) * (s[i+1] - t[1])));
		}
	}

	int res = 0;
	for (int i = 1; i < ss; i ++) {
		res += (s[i] * s[i+1]);
	}
	cout << abs(res) - ans << endl;
}


signed main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	int T;
	cin >> T;
	while (T --) solve();
	
	
	return 0;
}
```
:::
