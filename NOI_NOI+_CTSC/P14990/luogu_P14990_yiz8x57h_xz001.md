这相当于一个矩形，左上角和右下角一个颜色，右上角和左下角一个颜色，但矩形中有两种颜色，我们考虑这个矩形，如果它的四条边所在直线被干掉了其中任意一条，都会使得这个矩形不复存在，所以我们可以对于这四条边容斥以下，然后高维前缀和统计，时间复杂度 $O(T(n+m)2^{n+m})$，由于此题时限很小，所以高维前缀和要加入一些常数优化，然后就过去了。

代码：

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1e6 + 5;

int T, n, m, k, sum[(1 << 24) + 1], ct[N];

int c[15][15];

unsigned long long ksm (unsigned long long a, int n) {
	unsigned long long ans = 1;
	while (n) {
		if (n & 1) ans = ans * a;
		a = a * a;
		n >>= 1;
	}
	return ans;
}

signed main() {
//	freopen("a.in","r",stdin);
	ios :: sync_with_stdio(0), cin.tie(0), cout.tie(0);
	
	cin >> T;
	
	while (T -- ) {
		memset(sum, 0, sizeof(sum));
		memset(ct, 0, sizeof(ct));
		cin >> n >> m >> k;
		for (int i = 0; i < n; ++ i )
		    for (int j = 0; j < m; ++ j )
		        cin >> c[i][j];
		
		int cnt = 0;
		for (int i = 0; i < n; ++ i )
		    for (int j = 0; j < m; ++ j )
			    for (int x = i + 1; x < n; ++ x )
			        for (int y = j + 1; y < m; ++ y ) {
			        	if (c[i][j] != c[x][y] || c[i][y] != c[x][j] || c[i][j] == c[i][y]) continue;
			        	++ cnt;
			        	int t[4];
			        	t[0] = 1 << i, t[1] = 1 << (j + n), t[2] = 1 << x, t[3] = 1 << (y + n);
			        	for (int k = 0; k < 16; ++ k ) {
			        		int now = 0, cnt = 0;
			        		for (int id = 0; id < 4; ++ id )
			        		    if (k >> id & 1)
			        		        now |= t[id], ++ cnt;
			        		
			        		if (cnt & 1) -- sum[now];
			        		else ++ sum[now];
						}
					}
		
		const int M = 1 << (n + m);	 
		for (int j = 0; j < (n + m); ++ j ) {
			const int t = (1 << (n + m)) - (1 << j), t2 = 1 << j, t3 = (1 << (j + 1));
			for (int i = 0; i < M; i += t3 ) {
				for (int k = 0; k < t2; ++ k ) {
					sum[i | k | t2] += sum[i | k];
				}
			} 
//			if (j <= 3) {
//				for (int i = 0; i < M; ++ i )
//				    if (i >> j & 1)
//				        sum[i] += sum[i ^ t2], cout << i << ' ' << (i ^ t2) << endl;
//				        
//			} else {
//				for (int i = 0; i < M; ++ i ) {
//			    	if (i >> j & 1 ^ 1) {
//			    		i &= t;
//			    		sum[i ^ t2] += sum[i];
//			    		i |= t2;
//			    		continue; 
//					}
//			        sum[i] += sum[i ^ t2];
//				}
//			}
		}    
			    
		for (int i = 0; i < (1 << (n + m)); ++ i ) ++ ct[sum[i]];
		unsigned long long ans = 0;
		for (int i = 0; i < 12 * 12 * 12 * 12; ++ i ) {
			ans += ksm(ct[i], k);
		}
		cout << ans << '\n';
	}
	
	return 0;
} 
```
