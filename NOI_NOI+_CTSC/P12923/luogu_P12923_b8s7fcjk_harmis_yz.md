## 分析

先考虑判断 $s[:i]$ 是否合法。

贪心地拼，设当前 $s[:x]$ 都拼完了。那么找到 $[1,x+1]$ 中最大的 $y$，使得 $s[y:y+i-1]=s[1:i]$ 或 $s[y:y+i-1]=\text{rev}(s[1:i])$，然后 $x\gets y+i-1$。

设第 $i$ 次拼的区间为 $[l_i,r_i]$，显然不存在 $[l_i,r_i]\cap [l_{i+2},r_{i+2}]\not= \emptyset$。因为如果 $[l_i,r_i]\cap [l_{i+2},r_{i+2}]\not= \emptyset$，那么 $[l_{i+1},r_{i+1}]$ 是无用的，与贪心过程矛盾。

也就是说，每拼 $2$ 次就一定拼 $i$ 这么长，那么就只会拼 $O(\frac{|s|}{i})$ 次。

那么枚举 $i$，暴力拼的复杂度就是 $O(|s|\log |s|)$ 的。

现在考虑找到这样的 $y$。分情况讨论：

1. $s[y:y+i-1]=s[1:i]$。记 $len_i$ 为 $s$ 与 $s[i:]$ 的 $\text{LCP}$ 长度。那么条件等价于 $len_y \ge i$。从小到大枚举 $i$，维护 $pre_{x}$ 为 $x$ 前面第一个 $len_y\ge i$ 的 $y$ 值。那么每次删去所有 $len_y =i-1$ 的位置 $y$ 时，将所有 $pre_{x} = y$ 的都修改成 $pre_{y-1}$，并查集即可。
2. $s[y:y+i-1] =\text{rev}(s[1:i])$。记 $len'_i$ 为 $s[:i]$ 与 $\text{rev}(s)$ 的 $\text{LCS}$ 长度。那么等价于 $len'_{y+i-1}\ge i$。还是维护 $pre'_x$ 为 $x$ 前面第一个 $len'_y\ge i$ 的 $y$ 值。

时间复杂度 $O(|s|\log |s|\alpha (|s|))$。

## 代码

```cpp
const int N = 2e6 + 10;
int n;
char s[N];
struct node{
	int pre[N];
	vector<int> pos[N];

	il void init(){
		U(i, 1, n) pre[i] = i;
		return ;
	}
	il int find(int x){
		if(pre[x] == x) return x;
		return pre[x] = pre[pre[x]] = find(pre[pre[x]]);
	}
	il void merge(int x, int y){
		if(find(x) == find(y)) return ;
		pre[find(y)] = find(x);
		return ;
	}
} T1, T2;
int z[N];

il void solve(){ 
	scanf("%s", s + 1), n = strlen(s + 1);
	s[n + 1] = '#';
	D(i, n, 1) s[n + 1 + (n - i + 1)] = s[i];
	n = 2 * n + 1;
	{
		U(i, 1, n) z[i] = 0;
		int mx = 0, l = 0;
		U(i, 2, n){
			if(i <= mx) z[i] = min(mx - i + 1, z[i - l + 1]);
			while(i + z[i] <= n && s[i + z[i]] == s[1 + z[i]]) ++z[i];
			if(i + z[i] - 1 > mx){
				mx = i + z[i] - 1;
				l = i;
			}
		}
		z[1] = n;
		T1.init();
		U(i, 1, (n - 1) / 2) T1.pos[z[i]].push_back(i); 
	}
	{
		U(i, 1, n) z[i] = 0;
		int mi = n + 1, r = n + 1;
		D(i, n - 1, 1){
			if(i >= mi) z[i] = min(i - mi + 1, z[n - (r - i)]);
			while(i - z[i] >= 1 && s[i - z[i]] == s[n - z[i]]) ++z[i];
			if(i - z[i] + 1 < mi){
				mi = i - z[i] + 1;
				r = i;
			}
		}
		z[n] = n;
		T2.init();
		U(i, 1, (n - 1) / 2) T2.pos[z[i]].push_back(i);
	}
	U(i, 1, (n - 1) / 2){
		int x = 0, flg = 0;
		for(auto u: T1.pos[i - 1]) T1.merge(u - 1, u);
		for(auto u: T2.pos[i - 1]) T2.merge(u - 1, u);
		while(x < (n - 1) / 2){
			int y0 = T1.find(x + 1);
			int y1 = T2.find(min((n - 1) / 2, i + x)) - i + 1;
			if(y0 > y1){
				if(y0 + i - 1 <= x){
					flg = 1;
					break;
				}
				else x = y0 + i - 1;
			}
			else{
				if(y1 + i - 1 <= x){
					flg = 1;
					break;
				}
				else x = y1 + i - 1;				
			}
		}
		if(!flg) cout << i << " ";
	}
	return ;
}
```
