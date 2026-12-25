# 题目思路
非常好的一道博弈论。

前置知识：博弈论[（不会的戳这里）](https://www.luogu.com.cn/article/ncq550o0)。

这道题直接做，肯定是没办法的，所以我们要考虑给它变形。

由于 SG 定理，可得总问题的答案为每个单个问题的答案的 Nim 和（异或和），所以我们只需要先考虑单个问题即可。

让我们先手玩一个例子：
```
1
1
6 7 8 11 12 13 19
```

对应的图是这个样子：

![图片1](https://cdn.luogu.com.cn/upload/image_hosting/hnguop6p.png)

假设我们移动绿色的棋子，就相当于把所有绿色和蓝色的棋子都向右移动了一格。

![图片2](https://cdn.luogu.com.cn/upload/image_hosting/13l7yhcb.png)

同理，移动黄色相当于黄色和紫色都一起移动，移动青色相当于移动他自己。

![图片3](https://cdn.luogu.com.cn/upload/image_hosting/4s7khzr7.png)

而如果移动深灰色，就相当于移动了深灰色和浅灰色。

![图片4](https://cdn.luogu.com.cn/upload/image_hosting/g96z677o.png)

所以我们可以把相邻的有棋子的格子合并为一个格子，上面放了很多个棋子。

想一想，很多格，每个很多棋子，可以向右移动。让你想到了什么？

**阶梯 Nim！！！**

从右往左给合并后的格子从 $0$ 开始编号，将奇数格的格子上的棋子数异或起来，就是单个起始状态的 SG 函数值（这节有点神金，可以简单理解为得到了一行的答案）。

然后根据 SG 定理，将所有行的答案异或起来就是总的答案了。

代码实现详见注释。

# AC Code
```cpp
#include <bits/stdc++.h>

#define endl '\n'
#define int long long
#define mod 998244353
#define inf 0x3f3f3f3f
#define lnf 0x3f3f3f3f3f3f3f3f

using namespace std;

namespace WTH {
	const int N = 1000 + 5;
	
	int n;
	int x, y;
	int a[N][25];
	int cnt, num[25];
	int _Ans;
	
	void Main () {
		memset (a, 0, sizeof (a));
		_Ans = 0;
		cin >> n;
		
		for (register int i = 1; i <= n; ++ i) {
			cin >> x;
			
			while (x --) {
				cin >> y;
				++ a[i][y];
			}
		}
		
		for (register int i = 1; i <= n; ++ i) {
			memset (num, 0, sizeof (num));
			cnt = 0;
			
			for (register int j = 20; j; -- j) {
				if (! a[i][j]) {//合并+记录数量
					++ cnt;
				} else {
					++ num[cnt];
				}
			}
			
			for (register int i = 1; i <= cnt; i += 2) {
				_Ans ^= num[i];//这里偷了个懒，既然每一行的答案是单个异或，每一个询问的答案是单行异或，所以可以直接把单个的答案异或到总答案里面去
			}
		}
		
		if (_Ans) {
			cout << "YES" << endl;
		} else {
			cout << "NO" << endl;
		}
	}
}

signed main () {
	ios :: sync_with_stdio (false);
	cin.tie (0);
	cout.tie (0);
	
	int T = 1;
	cin >> T;
	
	while (T --) {
		WTH :: Main ();
	}
	
	return 0;
}
```
