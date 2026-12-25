这是一道~~可癌的~~ cdq 分治题。

### 前置知识

- [cdq 分治](https://oi-wiki.org/misc/cdq-divide/)

### 思路

考虑用排序使得 $x_2$ 降序，用归并使得 $y_2$ 降序，然后考虑如和维护 $x_1$ 和 $y_1$，我们发现只要有矩阵的 $x_1$ 和 $y_1$ 都比当前矩阵的小，当前矩阵就会被包含，所以我们用树状数组维护所有 $x_1$ 小于等于当前的 $x_1$ 的矩阵中，$y_1$ 的最小值，可以将 $x_1$ 离散化，跑得更快。

时间复杂度 $O(n \log^2 n)$。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5 + 5;
struct matrix{
	int ax,ay,bx,by;
	bool ans;
} e[N],t[N];
int n,m,o[N],cnt;
namespace Bit{
	int minn[N];
	void update(int x,int v){
		for(;x <= m;x += x & -x){
			minn[x] = min(minn[x],v);
		}
	}
	int query(int x){
		int res = 1e9;
		for(;x > 0;x -= x & -x){
			res = min(res,minn[x]);
		}
		return res;
	}
	void clear(int x){
		for(;x <= m;x += x & -x){
			minn[x] = 1e9;
		}
	}
}
bool cmp(matrix a,matrix b){
	return a.bx > b.bx;
}
void cdq(int l,int r){
	if(l == r){
		return;
	}
	int mid = (l + r) >> 1;
	cdq(l,mid);
	cdq(mid + 1,r);
	int i = l,j = mid + 1,cnt = 0;
	while(i <= mid and j <= r){
		if(e[i].by >= e[j].by){
			Bit::update(e[i].ax,e[i].ay);
			t[++ cnt] = e[i ++];
		}else{
			if(Bit::query(e[j].ax) < e[j].ay){
				e[j].ans = true;
			}
			t[++ cnt] = e[j ++];
		}
	}
	while(i <= mid){
		Bit::update(e[i].ax,e[i].ay);
		t[++ cnt] = e[i ++];
	}
	while(j <= r){
		if(Bit::query(e[j].ax) < e[j].ay){
			e[j].ans = true;
		}
		t[++ cnt] = e[j ++];
	}
	for(int k = l;k <= mid;k ++){
		Bit::clear(e[k].ax);
	}
	for(int k = 1;k <= cnt;k ++){
		e[l + k - 1] = t[k];
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	memset(Bit::minn,0x3f,sizeof(Bit::minn));
	cin >> n;
	for(int i = 1;i <= n;i ++){
		cin >> e[i].ax >> e[i].ay >> e[i].bx >> e[i].by;
		o[i] = e[i].ax;
	}
	sort(o + 1,o + n + 1);
	m = unique(o + 1,o + n + 1) - o - 1;
	for(int i = 1;i <= n;i ++){
		e[i].ax = lower_bound(o + 1,o + m + 1,e[i].ax) - o;
	}
	sort(e + 1,e + n + 1,cmp);
	cdq(1,n);
	for(int i = 1;i <= n;i ++){
		cnt += e[i].ans;
	}
	cout << cnt;
	return 0;
}
```
