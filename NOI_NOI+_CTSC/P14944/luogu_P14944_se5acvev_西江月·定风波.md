## 前言

把构造搞明白之后，瞎写了个代码，测都没测就过了，amazing。但是有被吓到。

geo+数论可爱捏。

+ 本题解 $m>3$ 无解的证明分为详解版和省流版两个版本，可以视水平选择阅读。

+ 本题解图解较多，如果不习惯可以阅读其他题解。

## $m > 3$ 无解的证明（科普向）

相信你一定在小学二年级学了三角形和正方形，后面慢慢学了一般的四边形。

![](https://cdn.luogu.com.cn/upload/image_hosting/d2ohleod.png)

~~你一定会问：为什么三角形最多只有三个锐角？~~

什么你不在 LA 想不到问这种问题？那你一定会问为什么一个四边形最多只有三个锐角吧？

如果你这样问了，你的小学老师就会告诉你，四边形的内角和是 $360 \degree$，如果四个都是锐角，那就 $<360\degree$ 了，所以不可以。

那边更多的图形最多是不是也只有三个锐角呢？很可惜，并不是，考虑五角星：

![](https://cdn.luogu.com.cn/upload/image_hosting/vl2xbjhz.png)

但是你会发现一件不好玩的事情：上图中 BCD 这个内角，它大于 $180\degree$ 啊！

你不知道这样的角叫什么，所以你把它排除在外，只考虑 $180 \degree$ 的多边形。

然后你就发现，一个所有角都小于 $180 \degree$ 的多边形，并不会有超过 $3$ 个锐角。

其实不难证明。根据 $n$ 边形内角和为 $180(n-2)\degree$，$n-4$ 个角全取 $180\degree$ 你才能有 $4$ 个直角，而 $n-4$ 个角取不到 $180\degree$，$4$ 个角里还需要再变大一个（顺带把其他 $3$ 个角再变小以让它们变成锐角）。所以并不会有超过 $3$ 个锐角。

## $m>3$ 无解的证明（正经版本）

$n=3$ 时显然成立。不建议在 LA 询问该边界。

$n=4$ 时内角和 $2\pi$，显然不可能所有角 $<\dfrac{\pi}{2}$。

$n$ 边形内角和为 $(n-2)\pi$。无平角凸 $n$ 边形若分 $k$ 个角无限接近 $\pi$，则剩下 $n-k$ 个角必有一个 $>\dfrac{(n-k-2)\pi}{n-k}$。

那么需要找到一个 $k$ 使得 $\dfrac{(n-k-2)\pi}{n-k}<\dfrac{\pi}{2}$。注意到 $k=n-4$ 时 $\dfrac{(n-k-2)\pi}{n-k}=\dfrac{\pi}{2}$，故有 $k \ge n-3$。

此时锐角至多有 $n-k=3$ 个。

综上，无平角的凸 $n$ 边形至多 $3$ 个锐角。

（其实有平角也一样。但是严谨起见加上这一定语。）

## 构造

题目要求所有点为整点，斜率必取 $\dfrac{x}{y}$（$x,y \in \Z$）。

不妨令 $x > 0, y > 0$。若 $x=ap,y=bp$，则 $\dfrac{y}{x}=\dfrac{b}{a}$。所以只有 $\gcd(x,y)=1$ 的数对 $(x,y)$ 有用。

考虑 $[1,k]$ 的 $(x,y)$ 共有多少对。令 $f(n)=\displaystyle{\sum_{i=1}^{n}\varphi(i)}$，$[1,k]$ 的 $(x,y)$ 对数其实就是 $2f(k)-1$。随便算一下可以发现 $k=406$ 时就有 $50154 \times 2 - 1=100307$ 个斜率，完全够用了。

然后把这些斜率从大到小排序，可以形成一个凸壳，然后分类讨论：

$m=0$ 可以这样干：

![](https://cdn.luogu.com.cn/upload/image_hosting/wvxf7rfd.png)

$m=1$：

![](https://cdn.luogu.com.cn/upload/image_hosting/iazy9u7q.png)

$m=2$：

![](https://cdn.luogu.com.cn/upload/image_hosting/9nvjhr44.png)

$m=3$：

![](https://cdn.luogu.com.cn/upload/image_hosting/ruiapllc.png)

然后就是 $m=3$ 会比较麻烦，因为要防止和斜率最小最大的边成直角或钝角，所以不能太往外。但是你发现一堆边产生的坐标差肯定是很大的，所以其实不用担心这个问题。然后就做完了。

## 实现

特判 $n=3$ 和 $n=4,m=0$。

按照我的做法得顺时针存点，记得 `reverse`。

::::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int T, n, m, cnt;
vector< pair<int, int> > vec;
struct slop{
	int x, y;
	slop(int u, int v){
		x = u;
		y = v;
	}
	slop(){
		x = y = 0;
	}
	bool operator < (slop b){
		return b.y * x > b.x * y;
	}
}a[3000005];
int ex[] = {4, 3, 2, 2};
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> T;
	while (T--){
		cin >> n >> m;
		if (m > 3){
			cout << "scare\n";
			continue;
		}else if (n == 3 && m < 2){
			cout << "scare\n";
			continue;
		}else if (n == 3 && m == 2){
			cout << "0 0\n1 0\n0 1\n";
			continue;
		}else if (n == 3 && m == 3){
			cout << "0 0\n2 0\n1 2\n";
			continue;
		}else if (n == 4 && m == 0){
			cout << "0 0\n1 0\n1 1\n0 1\n";
			continue;
		}else{
			vec.clear();
			cnt = 0;
			for (int i = 1; i <= n; i++){
				if (cnt > n)
					break;
				for (int j = 1; j <= i; j++){
					if (cnt > n)
						break;
					if (__gcd(i, j) == 1){
						a[++cnt] = slop(i, j);
						if (i != j)
							a[++cnt] = slop(j, i);
					}
				}
			}
			sort(a + 1, a + 1 + n);
			reverse(a + 1, a + 1 + n);
			int nx = 1e7, ny = 1e7;
			for (int i = 1; i <= n - ex[m]; i++){
				nx += a[i].x;
				ny += a[i].y;
				vec.emplace_back(make_pair(nx, ny));
			}
			if (m == 2){
				vec.emplace_back(make_pair(nx, (int)1e7));
				vec.emplace_back(make_pair((int)1e7, (int)1e7));
			}else if (m == 0){
				vec.emplace_back(make_pair(nx + 1, ny));
				vec.emplace_back(make_pair(nx + 1, (int)1e7 - 1));
				vec.emplace_back(make_pair((int)1e7, (int)1e7 - 1));
				vec.emplace_back(make_pair((int)1e7, (int)1e7));
			}else if (m == 1){
				vec.emplace_back(make_pair(nx + 1, ny));
				vec.emplace_back(make_pair(nx + 1, (int)1e7 + 1));
				vec.emplace_back(make_pair((int)1e7, (int)1e7));
			}else if (m == 3){
				vec.emplace_back(make_pair(nx + 1, (int)1e7 - 1));
				vec.emplace_back(make_pair((int)1e7, (int)1e7));
			}
			reverse(vec.begin(), vec.end());
			for (auto tmp : vec)
				cout << tmp.first << " " << tmp.second << "\n";
		}
	}
	return 0;
}
```
::::
