# 1. 了解 Stern-Brocot 树

## 1.1 定义

Stern-Brocot 树是一种通过逐层递推构造的树，其中每一个节点都可以被表示为一个分数。具体构造方式如下：

- 第一层为 $\dfrac{0}{1}, \dfrac{1}{0}$，分别表示 $0$ 和 $+\infin$。
- 之后每增加一层，就向之前相邻的两个分数 $\dfrac{a}{b}, \dfrac{c}{d}$ 中插入一个 $\dfrac{a+c}{b+d}$。比如，它的前几层是长这样的：
  ![](https://cdn.luogu.com.cn/upload/image_hosting/zlden4y0.png)

注意：对于每一个分数，在 Stern-Brocot 树上仅仅会出现一次，出现在它深度最浅的地方。出现多个 $\dfrac{0}{1}$ 之类的分数仅仅是为了帮助理解。

但是，对于这道题，直接把 Stern-Brocot 树建出来显然会爆空间和时间。所以，我们需要一些性质来优化时间复杂度和空间复杂度。

## 1.2 性质

首先，这道题不是错题，所以 Stern-Brocot 树必定能够表示所有的既约分数。接下来将证明这个性质。

::::info[表示的分数都是既约分数]
归纳法。首先开始的 $\dfrac{0}{1}, \dfrac{1}{0}$ 都是既约分的。

然后，假如 $\dfrac{a}{b},\dfrac{c}{d}$ 都既约分，那么 $\dfrac{a+c}{b+d}$ 也既约分。为什么？可以使用行列式来理解。我们令两个分数组成一个矩阵 $\begin{bmatrix}a&b\\c&d\end{bmatrix}$，只要满足：$\dfrac{a}{c}$ 既约分，并且矩阵的行列式为 $1$，那么 $\dfrac{b}{d}$ 也既约分。根据裴蜀定理很好证。

根据行列式的性质，有 $\det\begin{pmatrix}a&b\\c&d\end{pmatrix}=\det\begin{pmatrix}a&a+b\\c&c+d\end{pmatrix}$。具体证明可以看我的[这篇文章](https://www.luogu.com.cn/article/ab4d3yyp)，证明了行列式的一些性质。

于是简单归纳就可以发现每一个数都是既约分的。
::::

::::info[能够表示所有既约分数]
等价于可以从根节点开始，通过有限次向左或者向右走，走到任意一个既约分数。

对于搜索起点，肯定有 $\dfrac{0}{1}<\dfrac{p}{q}<\dfrac{1}{0}$。假设现在已经得出 $\dfrac{a}{b}<\dfrac{p}{q}<\dfrac{c}{d}$，于是可以得出：

$$\begin{cases}bp-aq\geq 1\\cq-dp\geq 1\end{cases}$$

上面乘以 $c+d$，下面乘以 $a+b$，得到：

$$\begin{cases}(c+d)(bp-aq)\geq c+d\\(a+b)(cq-dp)\geq a+b\end{cases}$$

分别展开相加，有：

$$cbp-caq+dbp-daq+caq-cdp+bcq-bdp\ge a+b+c+d$$

整理得：

$$p+q\geq a+b+c+d$$

注意到每一次向左后者向右都会将 $a, b, c, d$ 的和至少增加 $1$，所以至多 $p+q$ 次就可以走到 $\dfrac{p}{q}$。得证。
::::

接下来，是一些用于加速的性质：假如当前搜索到左区间 $\dfrac{a}{b}$，右区间 $\dfrac{c}{d}$，那么假如向右走 $k$ 步，左区间会变为 $\dfrac{a+ck}{b+dk}$，向左走 $k$ 步的话右区间会变为 $\dfrac{c+ak}{d+bk}$。

::::info[证明]
向右走的时候右区间不变，而左区间被加了 $k$ 次右区间，就会得到 $\dfrac{a+ck}{b+dk}$。向左走的情况同理可得。
::::

# 2. 具体实现

## 2.1 ENCODE_PATH

假设现在已经来到了 $\dfrac{a}{b}<\dfrac{p}{q}<\dfrac{c}{d}$。接着，假设我们要向右移动，那么就可以得到左端点变为了 $\dfrac{a+kc}{b+kd}$。由于要移动尽量多次，所以移动次数最大的时候 $\dfrac{p}{q}=\dfrac{a+kc}{b+kd}$，解得 $k=\left\lfloor\dfrac{bp-aq}{cq-dp}\right\rfloor$。有一个向下取整是因为不能移动非整数次。

向左移动的情况类似，直接给结论吧：$k=\left\lfloor\dfrac{cq-dp}{bp-aq}\right\rfloor$。于是按照这个式子，直接模拟即可。

```cpp line-numbers
vector<pair<char, int> > encode_path(int p, int q) {
	vector<pair<char, int> > res;
	int a = 0, b = 1, c = 1, d = 0;
	while(p != a + c || q != b + d) { //区间没有收敛到产生 p/q 的两个节点
		int k = (b * p - a * q - 1) / (c * q - d * p); //尝试向右移动
		if(k) { //假如可以走的步数不为 0 就动
			res.push_back(make_pair('R', k));
			a += k * c, b += k * d;
		}
		k = (c * q - d * p - 1) / (b * p - a * q); //尝试向左移动
		if(k) { //同理
			res.push_back(make_pair('L', k));
			c += k * a, d += k * b; 
		}
	}
  return res;
}
```

这个函数的时间复杂度是 $O(\log \min(p, q))$ 的。

::::info[证明]
每一次完成向左和向右两次移动的时候，最小值必定翻倍，于是只需要 $O(\log \min(p, q))$ 次就可以得到答案了。
::::

## 2.2 DECODE_PATH

之前已经证明了一个性质了：

> 假如当前搜索到左区间 $\dfrac{a}{b}$，右区间 $\dfrac{c}{d}$，那么假如向右走 $k$ 步，左区间会变为 $\dfrac{a+ck}{b+dk}$，向左走 $k$ 步的话右区间会变为 $\dfrac{c+ak}{d+bk}$。

所以直接按照路径模拟即可。

```cpp line-numbers
pair<int, int> decode_path(vector<pair<char, int> > path) {
  int a = 0, b = 1, c = 1, d = 0;
  for(auto [C, v] : path) { //遍历路径
    if(C == 'R') a += v * c, b += v * d; //向左
    else c += v * a, d += v * b; //向右
  }
  return make_pair(a + c, b + d);
}
```

函数的时间复杂度是 $O(n)$ 的，$n$ 表示路径的长度。

## 2.3 LCA

可以首先把 $\dfrac{a}{b}$ 和 $\dfrac{c}{d}$ 的路径直接求出来，然后取这两个路径的最长公共前缀，再把这个前缀给还原成分数。

```cpp line-numbers
pair<int, int> lca(int a, int b, int c, int d) {
	vector<pair<char, int> > pa = encode_path(a, b); //a/b 路径
	vector<pair<char, int> > pb = encode_path(c, d), pt; //c/d 路径，前缀
	for(int i = 0; i < min(pa.size(), pb.size()); i ++ ) { //求最长公共前缀
		if(pa[i] == pb[i]) pt.push_back(pa[i]);
		else if(pa[i].first == pb[i].first) {
			pt.push_back(make_pair(pa[i].first, min(pa[i].second, pb[i].second)));
			break;
		} else break;
	}
	return decode_path(pt); //直接还原回去
}
```

基于 ENCODE_PATH 和 DECODE_PATH，所以时间复杂度是 $O(\log \max(\min(a, b), \min(c, d)))$ 的。

## 2.4 ANCESTOR

可以直接把 $\dfrac{a}{b}$ 的路径拉出来，取前面长度为 $k$ 的路径，然后再还原回来。

```cpp line-numbers
pair<int, int> ancestor(int k, int a, int b) {
	vector<pair<char, int> > pa = encode_path(a, b), pt; //路径，前面长为 k 路径
	int su = 0;
	for(auto [c, v] : pa) su += v; //统计深度
	if(su < k) return make_pair(-1, 0); //如果深度不足，则没有
	for(auto [c, v] : pa) { //求前面长为 k 的路径
		if(k > v) pt.push_back(make_pair(c, v)), k -= v;
		else { pt.push_back(make_pair(c, k)); break; }
	}
	return decode_path(pt); //还原成分数
}
```

时间复杂度是 $O(\log \min(a, b))$ 的。

## 2.5 RANGE

问题本质为求构造出 $\dfrac{p}{q}$ 的 $\dfrac{a}{b},\dfrac{c}{d}$。于是可以按照 ENCODE_PATH 的做法，最后达到的 $\dfrac{a}{b},\dfrac{c}{d}$ 就是答案。

```cpp line-numbers
pair<pair<int, int>, pair<int, int> > range(int p, int q) {
	int a = 0, b = 1, c = 1, d = 0;
	while(p != a + c || q != b + d) {
		int k = (b * p - a * q - 1) / (c * q - d * p); //向右
		if(k) a += k * c, b += k * d;
		k = (c * q - d * p - 1) / (b * p - a * q); //向左
		if(k) c += k * a, d += k * b; 
	}
	return make_pair(make_pair(a, b), make_pair(c, d)); 
}
```

时间复杂度是 $O(\log \min(a, b))$ 的，证明和 ENCODE_PATH 类似。

## 3. 完整代码

时间复杂度 $O(T\log V)$，$V$ 为值域。

```cpp line-numbers
#include <bits/stdc++.h>
#define endl '\n'
using namespace std;

const int N = 1e5 + 5;
int T;

vector<pair<char, int> > encode_path(int p, int q) {
	vector<pair<char, int> > res;
	int a = 0, b = 1, c = 1, d = 0;
	while(p != a + c || q != b + d) {
		int k = (b * p - a * q - 1) / (c * q - d * p);
		if(k) {
			res.push_back(make_pair('R', k));
			a += k * c, b += k * d;
		}
		k = (c * q - d * p - 1) / (b * p - a * q);
		if(k) {
			res.push_back(make_pair('L', k));
			c += k * a, d += k * b; 
		}
	}
  return res;
}

pair<int, int> decode_path(vector<pair<char, int> > path) {
  int a = 0, b = 1, c = 1, d = 0;
  for(auto [C, v] : path) {
    if(C == 'R') a += v * c, b += v * d;
    else c += v * a, d += v * b;
  }
  return make_pair(a + c, b + d);
}

pair<int, int> lca(int a, int b, int c, int d) {
	vector<pair<char, int> > pa = encode_path(a, b);
	vector<pair<char, int> > pb = encode_path(c, d), pt;
	for(int i = 0; i < min(pa.size(), pb.size()); i ++ ) {
		if(pa[i] == pb[i]) pt.push_back(pa[i]);
		else if(pa[i].first == pb[i].first) {
			pt.push_back(make_pair(pa[i].first, min(pa[i].second, pb[i].second)));
			break;
		} else break;
	}
	return decode_path(pt);
}

pair<int, int> ancestor(int k, int a, int b) {
	vector<pair<char, int> > pa = encode_path(a, b), pt;
	int su = 0;
	for(auto [c, v] : pa) su += v;
	if(su < k) return make_pair(-1, 0);
	for(auto [c, v] : pa) {
		if(k > v) pt.push_back(make_pair(c, v)), k -= v;
		else { pt.push_back(make_pair(c, k)); break; }
	}
	return decode_path(pt);
}

pair<pair<int, int>, pair<int, int> > range(int p, int q) {
	int a = 0, b = 1, c = 1, d = 0;
	while(p != a + c || q != b + d) {
		int k = (b * p - a * q - 1) / (c * q - d * p);
		if(k) a += k * c, b += k * d;
		k = (c * q - d * p - 1) / (b * p - a * q);
		if(k) c += k * a, d += k * b; 
	}
	return make_pair(make_pair(a, b), make_pair(c, d)); 
}

int main() {
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> T;
	while(T -- ) {
		string s; cin >> s;
		int p, q, k, a, b;
    vector<pair<char, int>> pth;
		if(s == "ENCODE_PATH") {
			cin >> p >> q;
			vector<pair<char, int> > ans = encode_path(p, q);
			cout << ans.size() << " ";
			for(auto [c, v] : ans) cout << c << " " << v << " ";
			cout << endl;
		} else if(s == "DECODE_PATH") {
      cin >> k;
      for(int i = 1; i <= k; i ++ ) {
      	char c; int p; cin >> c >> p;
        pth.push_back(make_pair(c, p));
      }
      pair<int, int> ans = decode_path(pth);
      cout << ans.first << " " << ans.second << endl;
    } else if(s == "LCA") {
    	cin >> a >> b >> p >> q;
    	pair<int, int> ans = lca(a, b, p, q);
    	cout << ans.first << " " << ans.second << endl;
		} else if(s == "ANCESTOR") {
			cin >> k >> a >> b;
			pair<int, int> ans = ancestor(k, a, b);
			if(ans.first == -1) cout << -1 << endl;
			else cout << ans.first << " " << ans.second << endl;
		} else if(s == "RANGE") {
			cin >> p >> q;
			pair<pair<int, int>, pair<int, int> > ans = range(p, q);
			cout << ans.first.first << " " << ans.first.second << " ";
			cout << ans.second.first << " " << ans.second.second << endl;
		}
	}
	return 0;
}
```
