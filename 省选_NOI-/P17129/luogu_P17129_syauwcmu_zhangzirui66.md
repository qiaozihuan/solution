为什么没有根号重构！

你先注意到钦定一些东西被修改，设一个修改区间为 $[l,r]$，则相当于删除 $[l,r]$。因为异或显然会比加法更少，因此 $[l,r]$ 都改成 0 会比较优。

你就可以通过上面的这个写出一个简单的 dp。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int inf = 0x3f3f3f3f3f3f3f3f, len = 2800;
int test_id, n, k, a[300005], f[300005], sum[300005], sumsum[300005], lst[len + 5], cnt, Genius_Star;
void Solve(int Case){
	cin >> n >> k; cnt = Genius_Star = 0; memset(sum, 0x3f, sizeof(sum)); memset(sumsum, 0x3f, sizeof(sumsum));
	for(int i = 1; i <= n; i ++){
		cin >> a[i];
	}
	int ans = n * k;
	for(int i = 1; i <= n; i ++){
		f[i] = (n - 1) * k + 2 * a[i];
		for(int j = 1; j < i; j ++){ 
			f[i] = min(f[i], (2 * a[i] - k) + f[j] - 2 * (a[i] & a[j]));
		}
	}
	cout << ans << "\n";
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int t = 1;
	cin >> t;
	for(int i = 1; i <= t; i ++){
		Solve(i);
	}
	cerr << "use " << clock() << " ms";
	return 0;
}
// I'm Genius_Star !!!
```
这个东西容易变成 $O(nV)$ 的，也就是对每个 $a_j$ 都开个桶。

这个做法与这个按位与很有关，于是考虑做一个高维前缀和。

即枚举 $a_i$ 的子集作为按位与的结果，然后找这个按位与的超集，高维前缀和然后根号重构就能做。

然后把枚举 $a_i$ 的子集也换成高维前缀和就行，调块长可以[不超过 800ms](https://www.luogu.com.cn/record/312169980)。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int inf = 0x3f3f3f3f3f3f3f3f, len = 2800;
int n, k, a[300005], f[300005], sum[300005], sumsum[300005], lst[len + 5], cnt, Genius_Star;
void build(int i){
	for(int j = Genius_Star + 1; j <= i; j ++) sum[a[j]] = min(sum[a[j]], f[j]);
	for(int j = 0; j < 18; j ++){
		for(int l = 0; l < (1 << 18); l ++){
			if(!(l & (1 << j))) sum[l] = min(sum[l], sum[l ^ (1 << j)]);
		}
	}
	for(int j = 0; j < (1 << 18); j ++) sumsum[j] = sum[j] - 2 * j;
	for(int j = 0; j < 18; j ++){
		for(int l = 0; l < (1 << 18); l ++){
			if(l & (1 << j)) sumsum[l] = min(sumsum[l], sumsum[l ^ (1 << j)]);
		}
	}
	Genius_Star = i;
}
void Solve(int Case){
	cin >> n >> k; cnt = Genius_Star = 0; memset(sum, 0x3f, sizeof(sum)); memset(sumsum, 0x3f, sizeof(sumsum));
	for(int i = 1; i <= n; i ++){
		cin >> a[i];
	}
	int ans = n * k;
	for(int i = 1; i <= n; i ++){
		f[i] = (n - 1) * k + 2 * a[i];
		f[i] = min(f[i], (2 * a[i] - k) + sumsum[a[i]]);
		for(int kkk = 0; kkk < cnt; kkk ++){
			int j = lst[kkk];
			f[i] = min(f[i], (2 * a[i] - k) + f[j] - 2 * (a[i] & a[j]));
		}
		ans = min(ans, f[i]);
		lst[cnt ++] = i;
		if(cnt >= len){
			build(i);
			cnt = 0;
		}
	}
	cout << ans << "\n";
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int t = 1;
	cin >> t;
	for(int i = 1; i <= t; i ++){
		Solve(i);
	}
	cerr << "use " << clock() << " ms";
	return 0;
}
```
