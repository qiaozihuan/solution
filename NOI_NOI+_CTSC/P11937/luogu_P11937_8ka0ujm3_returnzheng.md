似乎可能搞复杂了。

题目大概就是说从起点 $(1,1)$ 开始，通过四联通的网格图走到终点 $(n,m)$，网格分为黑色格子和白色格子，在黑色格子无事发生，但如果走上白色格子就会随机传送到任意白色格子。

首先先从 $(n,m)$ 开始 bfs，看每个点只经过黑格（但可以从白格开始，因为后面要用）到终点的最短路。这时候如果起点到终点联通就先记个答案。

排除掉只经过黑格的，就必须要经过白格，注意到每个白格都差不多，所以只需要随便走入一个白格就行，显然去离起点最近的。然后就需要统计从白格到终点的期望步数了。

设有 $sum$ 个白格，进入白格后（即先随机一下）白格到终点期望步数为 $p$，只需要设这一个因为每个都一样。随便给白格编个号存下来方便处理。

考虑列个式子：$sum\times p=\sum_{i=1}^{sum}\min(f_i,p+w_i)$，其中 $f_i$ 是指第 $i$ 个白格到终点的距离，如果到不了就设为无穷大。$w_i$ 指第 $i$ 个白格要走几步才能重新随机，如果旁边有白格就为 1，否则再多走一步就能回来

但是这个式子不好处理，因为有时候第一项大有时候第二项大，难以处理最小值。

这个时候发现可以将最小值中的 $w_i$ 提出来到外面加。即将式子变形为 $sum\times p=\sum_{i=1}^{sum}\min(f_i-w_i,p)+w_i$，这时就可以按 $f_i-w_i$ 排序，枚举转折点，算出多少 $p$ 等于多少，除一下就能得到分数了，但是你需要保证 $p$ 在合法的范围内，能使得最小值渠道正确的东西上，判一下就行。

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
long long gcd(long long x, long long y){
	if (x == 0 || y == 0){
		return x + y;
	}
	return gcd(y, x % y);
}
char a[1010][1010];
int f[1010][1010];
vector<int> v;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int t;
	cin >> t;
	queue<pair<int, int> > q;
	while (t--){
		int n, m;
		cin >> n >> m;
		for (int i = 1; i <= n; i++){
			for (int j = 1; j <= m; j++){
				cin >> a[i][j];
				f[i][j] = 1000000000;
			}
		}
		q.push({n, m});
		f[n][m] = 0;
		while (!q.empty()){
			int x = q.front().first;
			int y = q.front().second;
			q.pop();
			if (x - 1 >= 1){
				int cx = x - 1;
				int cy = y;
				if (f[cx][cy] > f[x][y] + 1){
					f[cx][cy] = f[x][y] + 1;
					if (a[cx][cy] == 'C'){
						q.push({cx, cy});
					}
				}
			} 
			if (x + 1 <= n){
				int cx = x + 1;
				int cy = y;
				if (f[cx][cy] > f[x][y] + 1){
					f[cx][cy] = f[x][y] + 1;
					if (a[cx][cy] == 'C'){
						q.push({cx, cy});
					}
				}
			} 
			if (y - 1 >= 1){
				int cx = x;
				int cy = y - 1;
				if (f[cx][cy] > f[x][y] + 1){
					f[cx][cy] = f[x][y] + 1;
					if (a[cx][cy] == 'C'){
						q.push({cx, cy});
					}
				}
			} 
			if (y + 1 <= m){
				int cx = x;
				int cy = y + 1;
				if (f[cx][cy] > f[x][y] + 1){
					f[cx][cy] = f[x][y] + 1;
					if (a[cx][cy] == 'C'){
						q.push({cx, cy});
					}
				}
			} 
		}
		int ans = f[1][1];
		int lst = 1000000000;
		int sumb = 0;
		for (int i = 1; i <= n; i++){
			for (int j = 1; j <= m; j++){
				if (a[i][j] == 'B'){
					sumb++;
					lst = min(lst, i + j - 2);
				}
			}
		}
		if (lst == 1000000000){
			cout << ans << "/1\n";
			continue;
		}
		int sum = 0;
		long long sumf = 0;
		v.clear();
		for (int i = 1; i <= n; i++){
			for (int j = 1; j <= m; j++){
				if (a[i][j] == 'B'){
					int w;
					if ((i - 1 >= 1 && a[i - 1][j] == 'B') || (i + 1 <= n && a[i + 1][j] == 'B') || (j - 1 >= 1 && a[i][j - 1] == 'B') || (j + 1 <= m && a[i][j + 1] == 'B')){
						w = 1;
					}
					else{
						w = 2;
					}
					sum += w;
					v.push_back(f[i][j] - w);
					if (f[i][j] == 1000000000 || sumf == -1){
						sumf = -1;
						continue;
					}
					sumf += f[i][j];
				}
			}
		}
		sort(v.begin(), v.end());
		long long up = sumf, dn = sumb;
		if (sumf == -1){
			up = 1000000000;
			dn = 1;
		}
		for (int i = 1; i < v.size(); i++){
			sum += v[i - 1];
			if (1ll * v[i - 1] * i <= sum && sum <= 1ll * v[i] * i){
				if (1ll * up * i > 1ll * dn * sum){
					up = sum;
					dn = i;
				}
			}
		}
		int g = gcd(up, dn);
		up /= g;
		dn /= g;
		up += lst * dn;
		if (dn * ans <= up){
			cout << ans << "/1\n";
		} 
		else{
			cout << up << "/" << dn << '\n';
		}
	}
	return 0;
}
```

:::
