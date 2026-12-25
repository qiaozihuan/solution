## 题意简述
- 给定一个宽度为 $n$ 的直方图，第 $i$ 格高度为 $h_i$。
- 求满足以下条件的矩形数量：
  1. 顶点坐标为整数；
  2. 有一条边在 $x$ 轴上；
  3. 完全位于直方图内部（可与边界相切）；
  4. 面积至少为 $p$。

**数据范围**：$1 \le n \le 10^5$，$1 \le p \le 10^{14}$，$1 \le h_i \le 10^9$。

## 思路
发现区间中的最小值对答案的统计有绝对性作用，其限制了可选矩形的最高高度。对于一个区间 $(l,r)$，区间宽度为 $r-l+1$，$h_i$ 为区间内高度最小值。显然如果要使得矩形面积至少为 $p$，高度至少为 $\lceil\frac{p}{r-l+1}\rceil$，这个区间对答案的贡献是 $\max(0,h_i-\lceil\frac{p}{r-l+1}\rceil+1)$。

然而枚举区间是肯定不可以的。我们可以枚举最小值是哪个位置，得知对应的区间，计算对应的贡献。这样的静态题目大多考虑笛卡尔树。

设对于位置 $i$，$L$ 为笛卡尔树中左子树加上本身大小，$R$ 为笛卡尔树内右子树加上本身大小。
$$ans=\sum_{i=1}^n\sum_{l=1}^{L}\sum_{r=1}^{R}\max(h_i-\lceil\frac{p}{l+r-1}\rceil+1,0)$$
$$ans=\sum_{i=1}^n\sum_{l=1}^{L}\sum_{k=l}^{l+R-1}\max(h_i-\lceil\frac{p}{k}\rceil+1,0)$$
式子中的最大值让我们很难受，想想怎么才能消掉最大值。
$$h_i-\lceil\frac{p}{k}\rceil+1\geq0$$
$$h_i+1\geq\lceil\frac{p}{k}\rceil$$
$$k\geq\lceil\frac{p}{h_i+1}\rceil$$
于是式子变成了这样：
$$ans=\sum_{i=1}^n\sum_{l=1}^{L}\sum_{k=\max(\lceil\frac{p}{h_i+1}\rceil,l)}^{l+R-1}h_i-\lceil\frac{p}{k}\rceil+1$$
只有 $-\lceil\frac{p}{k}\rceil$ 一项和最后一维 $k$ 有关系，把其单独拿出来，$k$ 对剩下的项的影响只局限在系数。以下式子建立在 $l+R-1\geq\max(\lceil\frac{p}{h_i+1}\rceil,l)$ 的前提下。
$$ans=\sum_{i=1}^n\sum_{l=1}^{L}((l+R-\max(\lceil\frac{p}{h_i+1}\rceil,l))\times(h_i+1)-\sum_{k=\max(\lceil\frac{p}{h_i+1}\rceil,l)}^{l+R-1}\lceil\frac{p}{k}\rceil)$$
枚举 $i$ 和 $l$，后面式子中前半部分显然 $\mathcal{O}(1)$ 可以处理，后半部分用一个前缀和也可以做到 $\mathcal{O}(1)$。

总复杂度 $\mathcal{O}(n\log n)$。

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define pii pair<int,int>
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define Dl(a) cout << #a << " : " << a << "\n";
#define D(a) cout << #a << " : " << a;
#define Da(a,i,j) cout << #a << " : ";F(idx,i,j){cout << a[idx] <<" ";}
const int N = 1e5+10;
int n,p;
int ls[N],rs[N];
stack <int> st;
int h[N];
int pre[N * 2];
int ans;
void solve(int u,int L,int R){
	if (!u) return;
//	D(u);D(L);Dl(R);
	solve(ls[u],L,u-1);
	solve(rs[u],u+1,R);
	L = u - L + 1;
	R = R - u + 1;
	if (L > R) swap(L,R);
	F(l,1,L){
		int kUp = l + R - 1;
		int kDown = max(p / (h[u] + 1) + (p % (h[u] + 1) != 0),l);
		int kNums = (kUp - kDown + 1);
//		Dl(u);
//		Dl(l);
//		D(kUp);D(kDown);Dl(kNums);
		if (kNums < 0){
			continue;
		}
		ans += kNums * (h[u] + 1) - (pre[kUp] - pre[kDown - 1]);
	}
}
signed main(){
//	freopen("in.in","r",stdin);
//	freopen("out.out","w",stdout);
	cin >> n >> p;
	int minn = 0x3f3f3f3f3f3f3f3f;
	int minnIdx = 0;
	F(i,1,n){
		cin >> h[i];
		int lst = 0;
		while (!st.empty() && h[st.top()] > h[i]){
			lst = st.top();
			st.pop();
		}
		ls[i] = lst;
		if (!st.empty()) rs[st.top()] = i;
		st.push(i);
		if (minn > h[i]){
			minn = h[i];
			minnIdx = i;
		}
	}
//	Da(ls,1,n);
//	cout << "\n";
//	Da(rs,1,n);
	F(i,1,n * 2){
		pre[i] = p / i + (p % i != 0) + pre[i-1];
	}
//	Dl(minnIdx);
	solve(minnIdx,1,n);
	cout << ans;
	return 0;
}
```
