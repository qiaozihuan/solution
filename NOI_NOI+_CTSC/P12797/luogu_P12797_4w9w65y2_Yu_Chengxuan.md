[在 CF1773H 的题解](https://www.luogu.com.cn/article/p12zyxo8)

考虑如何解密语句，我们发现只要询问一个点，再询问另一个离宝藏更近的一个点，这样我们就得到了更近的语句，再回过来询问原来那个点就是更远的语句。

我们考虑一些边边角角的点，如 $(0,0)$ 和 $(1,1)$，容易发现当 $x,y \ge 2$ 时 $(1,1)$ 必然离宝藏更近，否则距离相等，考虑再次询问 $(0,0)$，如果两次询问结果相等，那么宝藏的位置要么是 $(0,1)$ 要么是 $(1,0)$，否则我们就得到了更远和更近的语句，然后我们就可以推出距离相等的语句。

现在我们花费了 $3$ 次询问的代价求出来了语句的含义，现在考虑如何用 $61$ 次询问得出宝藏的位置。

我们考虑一个显然的 $4 \lceil \log_2 n \rceil$ 的做法，就是对行和列分别二分，因为每次确定范围都需要 $2$ 次询问，需要二分行和列，所以询问次数是 $4 \lceil \log_2 n \rceil$ 的。

然后我发现我不会做了，考虑魔改二分和随机二分无果。

灵机一动，想到同时确定行和列。这里记宝藏的坐标为 $(x,y)$，考虑依次询问左下角、左上角和右上角，这样我们通过一二次询问得到 $x \in [1,\frac{n}{2}]$ 还是 $x \in (\frac{n}{2},n]$，再通过二三次询问得到 $y \in [1,\frac{m}{2}]$ 还是 $y \in (\frac{m}{2},m]$，递归下去解决即可。

因为每次矩阵大小都会除以 $4$，所以询问次数是 $3 \lceil \log_4 nm \rceil$ 的，得以通过。

代码 [@*ckx*](https://www.luogu.com.cn/user/1078491) 代写，实现略有不同。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define pii pair<ll ,ll>
#define ft first
#define sd second
#define mkp make_pair

string ask(int x ,int y)
{
	cout << x << " " << y << endl;
	string s;
	getline(cin ,s);
	int len = s.size();
	if (s[len - 1] == '\r') len--;
	if (s[len - 1] == '!') exit(0);
	return s;
	
}

int main()
{
	string nf = ask(0 ,0) ,nr = ask(1 ,1), far = ask(0 ,0);
	if (nr == far) return ask(1 ,0) ,ask(0 ,1) ,0;
	
	int lx = 0 ,rx = 1e6 ,ly = 0 ,ry = 1e6 ,ansx = 0 ,ansy = 0;
	while (lx < rx || ly < ry)
	{
		int midx = lx + rx >> 1 ,midy = ly + ry >> 1;
		ask(lx ,ly); string s = ask(rx ,ly) ,t = ask(rx ,ry);
		
		if (s == nr) lx = midx + 1 ,ansx = midx + 1; 
		else rx = midx ,ansx = midx;
		
		if (t == nr) ly = midy + 1 ,ansy = midy + 1;
		else ry = midy ,ansy = midy;
	}
	
	ask(ansx ,ansy);
	
	return 0;
}
```
