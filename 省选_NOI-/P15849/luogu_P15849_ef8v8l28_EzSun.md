好题啊。

容易发现除非整个序列都满足答案，否则最优答案两个颜色次数差一定为 $k$。出现次数最大及最小这个约束有点难受，注意到只有 $3$ 种颜色，不妨枚举三个颜色的顺序以去掉这个约束。

设 $x,y,z$ 依次为出现次数最高，第二，最小的颜色，$pre_{i,j}$ 为$[1,i]$ 中颜色 $j$ 的出现次数。则有
$$
pre_{r,x}-pre_{l-1,x} \geq pre_{r,y}-pre_{l-1,y}
\\
pre_{r,y}-pre_{l-1,y} \geq pre_{r,z}-pre_{l-1,z}
\\
(pre_{r,x} - pre_{l-1,x})-(pre_{r,z}-pre_{l-1,z})=k
$$
这样的形式并不好处理，考虑把与相同下标相关的值都移到同一侧。
$$
pre_{r,x}-pre_{r,y} \geq pre_{l-1,x} - pre_{l-1,y}
\\
pre_{r,y}-pre_{r,z} \geq pre_{l-1,y} - pre_{l-1,z}
\\
pre_{r,x}-pre_{r,z}=pre_{l-1,x}-pre_{l-1,z}+k
$$
设 $a_i=pre_{i,x}-pre_{i,y}, b_i=pre_{i,y}-pre_{i,z}, c_i=pre_{i,x}-pre_{i,z}$，则有
$$
a_r \geq a_{l-1}
\\
b_r \geq b_{l-1}
\\
c_r=c_{l-1}+k
$$
这里其实就已经可以用三维数点去做了，但复杂度并没有那么优秀，并且码量也比较大，那有没有什么更加优秀的做法呢？

注意到 $a_i+b_i=c_i$，并且 $c_{l-1}=c_r-k$，所以 $b_r=c_r-a_r,b_{l-1}=(c_r-k)-a_{l-1}$，则有
$$
a_r \leq a_{l-1}+k
$$
那么限制就只剩两条
$$
a_r \in [a_{l-1},a_{l-1}+k]
\\
c_r=c_{l-1+k}
$$
那这样就很容易处理了，枚举 $c_{l-1}$ 的值，线段树维护即可，复杂度 $O(n \log n)$，还有一个 $6$ 倍的常数。

注意还要特判一下整个序列都满足条件的情况。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ls (x << 1)
#define rs (x << 1 | 1)
const int N = 2e5 + 7;
int n, k;
int pre[N][3];
int a[N], c[N];
vector<int>g[N << 1];
void Init(){
	for(int i = 0; i <= 2 * n; i++) g[i].clear();
}
struct Segment_Tree{
	int mx[N << 3];
	void push_up(int x){
		mx[x] = max(mx[ls], mx[rs]);
	}
	void Update(int x, int pl, int pr, int p, int d){
		if(pl == pr){
			mx[x] = d;
			return;
		}
		int mid = (pl + pr) >> 1;
		if(p <= mid) Update(ls, pl, mid, p, d);
		else Update(rs, mid + 1, pr, p, d);
		push_up(x);
	}
	int Query(int x, int pl, int pr, int l, int r){
		if(pl >= l && pr <= r){
			return mx[x];
		}
		int mid = (pl + pr) >> 1;
		int res = 0;
		if(l <= mid) res = Query(ls, pl, mid, l, r);
		if(r > mid) res = max(res, Query(rs, mid + 1, pr, l, r));
		return res;
	}
}T;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n >> k;
	for(int i = 1, x; i <= n; i++){
		cin >> x;
		x--;
		for(int j = 0; j < 3; j++){
			pre[i][j] = pre[i - 1][j];
		}
		pre[i][x]++;
	}
	if(max(pre[n][0], max(pre[n][1], pre[n][2])) - min(pre[n][0], min(pre[n][1], pre[n][2])) <= k){
		printf("%d\n", n);
		return 0;
	}
	int ans = 0;
	for(int x = 0; x < 3; x++){
		for(int y = 0; y < 3; y++){
			if(x == y) continue;
			Init();
			int z = 3 - (x + y);
			for(int i = 1; i <= n; i++){
				a[i] = pre[i][x] - pre[i][y];
				c[i] = pre[i][x] - pre[i][z];
			}
			for(int i = 0; i <= n; i++){
				g[c[i] + n].push_back(i);
			}
			for(int i = -n; i + k <= n; i++){
				for(int j : g[i + k + n]){
					T.Update(1, -n, n, a[j], j);
				}
				for(int j : g[i + n]){
					int len = T.Query(1, -n, n, a[j], min(a[j] + k, n)) - j;
					ans = max(ans, len);
					if(len == 9){
				//		printf("%d %d %d %d\n", x, y, z, j);
					} 
				}
				for(int j : g[i + k + n]){
					T.Update(1, -n, n, a[j], 0);
				}
			}
		}
	}
	printf("%d\n", ans);
	return 0;
}
```
