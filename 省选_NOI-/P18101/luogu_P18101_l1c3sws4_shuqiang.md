套路题。

考虑对于每一个操作，二分找到第一个覆盖了当前操作的操作，然后询问离线下来按右端点排序，枚举右端点，树状数组维护还没被覆盖的操作，每次加入新的操作，然后删掉覆盖了的旧操作，时间复杂度 $\mathcal{O}(m \log m + q \log m)$，可以通过。

:::success[参考代码]
```cpp
#include<iostream>
#include<algorithm>
#include<vector>

using namespace std;

const int N = 5e5 + 10;
int n, m, q, x[N], l, r, mx[N][20], mn[N][20], lg2[N], nxt[N], ans[N], c[N];
bool o[N]; vector<int> g[N];

struct Qu{
	int l, r, id;
	
	bool operator < (const Qu & o) const{
		return r < o.r;
	}
} a[N];

int getmn(int l, int r){
	int x = lg2[r-l+1];
	return min(mn[l][x], mn[r-(1<<x)+1][x]);
}

int getmx(int l, int r){
	int x = lg2[r-l+1];
	return max(mx[l][x], mx[r-(1<<x)+1][x]);
}

bool check(int i, int r){
	int mn = getmn(i+1, r), mx = getmx(i+1, r);
	if(mn <= mx+1) return 1;
	if(o[i]){
		return mn <= x[i];
	}
	else{
		return mx >= x[i];
	}
}

void upd(int x, int y){
	while(x <= m){
		c[x] += y;
		x += x & -x;
	}
}

int qry(int x){
	int res = 0;
	while(x){
		res += c[x];
		x -= x & -x;
	}
	return res;
}

int main(){
	cin >> n >> m >> q; lg2[0] = -1;
	for(int i = 1; i <= m; i++){
		cin >> o[i] >> x[i];
		if(o[i] == 0) mx[i][0] = x[i], mn[i][0] = n+1;
		else mx[i][0] = 0, mn[i][0] = x[i];
		lg2[i] = lg2[i >> 1] + 1;
	}
	for(int j = 1; j < 20; j++){
		for(int i = 1; i+(1 << j)-1 <= m; i++){
			mn[i][j] = min(mn[i][j-1], mn[i+(1 << (j-1))][j-1]);
			mx[i][j] = max(mx[i][j-1], mx[i+(1 << (j-1))][j-1]);
		}
	}
	for(int i = 1; i <= m; i++){
		int l = i+1, r = m, x = m+1;
		while(l <= r){
			int mid = (l + r) / 2;
			if(check(i, mid)){
				r = mid-1;
				x = mid;
			}
			else l = mid+1;
		}
		nxt[i] = x;
	}
	for(int i = 1; i <= q; i++){
		cin >> a[i].l >> a[i].r;
		a[i].id = i;
	}
	sort(a + 1, a + 1 + q);
	for(int i = 1, j = 1; i <= m; i++){
		upd(i, 1); g[nxt[i]].push_back(i);
		for(int k: g[i]) upd(k, -1);
		while(j <= q && a[j].r == i){
			ans[a[j].id] = qry(a[j].r) - qry(a[j].l-1);
			j++;
		}
	}
	for(int i = 1; i <= q; i++) cout << ans[i] << '\n';
	return 0;
}

```

:::
