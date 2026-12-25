来一个新做法。不需要用 dp 和矩阵。（调了 1.5 天）

最终的答案是由连续的 $a,b,c,a$ 按顺序构成的。不妨先假设全部选择 $a$。

然后我们希望修改一些 $b,c$ 使答案更大，即增量 $b-a,c-a$ 的和最大。

根据这个特殊的结构可以得出：只需要在全选 $a$ 的基础上，选择加上一段：由一段 $b-a$ 和一段 $c-a$ 拼接而成的子段（以下称为 bc 段）。维护这个连续子段的最大值即可。（笔者使用 FHQ）

如何维护呢（较难）？首先这个最大值可以是左右两个子树的最大值。然后对于跨越两棵子树的方案，很容易想到 2 种方案：

1. 左子树选取后缀最大 bc 段（即在左子树最后一个点结尾），中间点选 $c-a$，右子树取前缀最大 $c-a$ 连续段。

2. 右子树选取前缀最大 bc 段，中间点选 $b-a$，右子树取后缀最大 $b-a$ 连续段。

核心思想便是这样，注意维护前后缀最大 bc 段的时候还要维护“由区间内所有点构成的最大 bc 段”。总之，需要维护：

所有点的 $b-a$ 和、$c-a$ 和、前缀最大 $c-a$ 连续段、后缀最大 $b-a$ 连续段、前缀最大 bc 段、后缀最大 bc 段、由区间内所有点构成的最大 bc 段、最大 bc 段。

还有一个问题，如何找到每个 $x_i$ 在当前位置对应的点？我们仿照查询 rank 的方式，维护 $val$ 表示子树内一共有多少个燃料，类似线段树二分向左右子树递归即可。

然后就把这个点分裂成 2 份，中间插入输入的新点，最后统一 ``merge``，将剩下的交给 ``pushup``。

时间复杂度为 $O(n\log n)$，除开某个人用我的代码在那乱刷最优以外排在最优解第二名。

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair <int, int>
using namespace std;
const int N = 3e5 + 5; int read();
mt19937 myrand(time(NULL));

int sum, ans, lst, n;
namespace Fhq {
	int Root, cnt, ls[N], rs[N], rnk[N], siz[N];
	int a[N], b[N], c[N], maxn[N], add[N], sumb[N], sumc[N];
	int val[N], sumval[N], pb[N], pc[N], maxnpre[N], maxnnxt[N], maxnwanzheng[N];
	int New(int x, int y, int z, int sb) {
		siz[++cnt] = 1; rnk[cnt] = myrand(); sumval[cnt] = val[cnt] = sb;
		a[cnt] = x; sumb[cnt] = b[cnt] = y - x, sumc[cnt] = c[cnt] = z - x;
		maxn[cnt] = max({0ll, z - x, y - x}); 
		maxnnxt[cnt] = pb[cnt] = max(0ll, sumb[cnt]), maxnpre[cnt] = pc[cnt] = max(0ll, sumc[cnt]);
		maxnwanzheng[cnt] = max(b[cnt], c[cnt]);
		return ls[cnt] = rs[cnt] = 0, cnt;
	}	
	void pushup(int x) { 
		sumval[x] = val[x] + sumval[ls[x]] + sumval[rs[x]];
		siz[x] = siz[ls[x]] + siz[rs[x]] + 1; 
		
		sumb[x] = sumb[ls[x]] + sumb[rs[x]] + b[x];
		sumc[x] = sumc[ls[x]] + sumc[rs[x]] + c[x];
		pb[x] = max(pb[rs[x]], sumb[rs[x]] + b[x] + pb[ls[x]]); // b 的后綴 
		pc[x] = max(pc[ls[x]], sumc[ls[x]] + c[x] + pc[rs[x]]); // c 的前綴
		maxnwanzheng[x] = max({sumb[x], sumc[x], maxnwanzheng[ls[x]] + c[x] + sumc[rs[x]], maxnwanzheng[rs[x]] + b[x] + sumb[ls[x]]});
		
		maxnpre[x] = max({maxnpre[ls[x]], sumb[ls[x]] + b[x] + maxnpre[rs[x]], maxnwanzheng[ls[x]] + c[x] + pc[rs[x]]}); // 少考虑情况 
		maxnnxt[x] = max({maxnnxt[rs[x]], sumc[rs[x]] + c[x] + maxnnxt[ls[x]], maxnwanzheng[rs[x]] + b[x] + pb[ls[x]]}); 
		maxn[x] = max({pb[ls[x]] + pc[rs[x]] + max(b[x], c[x]), maxnnxt[ls[x]] + c[x] + pc[rs[x]], pb[ls[x]] + b[x] + maxnpre[rs[x]], maxn[ls[x]], maxn[rs[x]]});
	}
	int merge(int x1, int x2) { // 满足 x1 中的 ky 值都小于 x2 
		if(!x1 or !x2) return pushup(x1 + x2), x1 + x2; 
		if(rnk[x1] < rnk[x2]) return rs[x1] = merge(rs[x1], x2), pushup(x1), x1;
		return ls[x2] = merge(x1, ls[x2]), pushup(x2), x2;
	}
	pii split(int x, int y) { // 将 x 点分成 <= y 和 > y 
		pii ans = {0, 0};
		if(!x) return ans;
		if(siz[ls[x]] + 1 <= y) ans = split(rs[x], y - siz[ls[x]] - 1), rs[x] = ans.first, ans.first = x;
		else ans = split(ls[x], y), ls[x] = ans.second, ans.second = x;
		return pushup(x), ans;
	}
	pii find(int x, int y) {
		if(!x) return {0, 0}; 
		pii ans = {0, 0};
		if(sumval[ls[x]] >= y) ans = find(ls[x], y);
		else if(sumval[ls[x]] + val[x] >= y) ans = {x, siz[ls[x]] + 1};
		else ans = find(rs[x], y - sumval[ls[x]] - val[x]), ans.second += siz[ls[x]] + 1;		
		return ans;
	}
} 
using namespace Fhq;

signed main() {
	int T, lst = 0; cin >> T;
	for(int cs = 1;cs <= T; ++cs) {
		int x = read(), a1 = read(), a2 = read(), a3 = read(), y = read();
		a1 *= y, a2 *= y, a3 *= y; sum += a1;
		
		if(cs == 1) Root = New(a1, a2, a3, y);
		else {
			pii Sb = find(Root, x);
			int sb = Sb.first, num = Sb.second; 
			pii t1 = split(Root, num);
			pii t2 = split(t1.first, siz[t1.first] - 1);
//			if(sumval[t2.first] == x) {
//				Root = merge(merge(t2.first, merge(New(a1, a2, a3, x + 1, y), t2.second)), t1.second);
//			}
//			else { 
			int fk = t2.second; int tmp = x - sumval[t2.first]; // 表示前面插入需要一共的 
				
			int b1 = New(a[fk]/val[fk]*(val[fk] - tmp), (b[fk] +a[fk])/val[fk]*(val[fk] - tmp), (c[fk] + a[fk])/val[fk]*(val[fk] - tmp), val[fk]-tmp),
				b2 = New(a[fk] / val[fk] * tmp, (b[fk] +a[fk]) / val[fk] * tmp, (c[fk] + a[fk]) / val[fk] * tmp, tmp), b3 = New(a1, a2, a3, y);
				
			Root = merge( merge( merge( merge(t2.first, b2), b3) , b1), t1.second);
//			}
		}
//		check();
		ans = max(ans, sum + maxn[Root]); 
//		cout << Root << " " << maxn[Root] << " ";
		printf("%lld\n", ans - lst); lst = ans;
	}
	return 0;
}

int read() {
   char c; int f = 1, sum = 0;
   while(c < '0' or c > '9') {if(c == '-') f = -1;c = getchar();}
   while(c >= '0' and c <= '9') {sum = (sum << 3) + (sum << 1) + (c ^ 48);c = getchar();} 
   return sum * f;
}
```
