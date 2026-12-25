## 思路
首先，很显然的一个思路是考虑如何通过一次变换后的网格求出变换前的网格。鉴于网格是无限的，以下所说的网格都默指切去空白边框后的有限部分，且以左上角为 $(1,1)$ 。

那末，设变换前的网格为 $A$，变换后为 $B$。且 $A_{(x, y)}$ 表示 $A$ 的 $(x, y)$ 格的状态，$1$ 为填充，$0$ 为未填充。则显然有

$$B_{(i, j)}=\mathop{\oplus}\limits_{p=0}\limits^{2}\mathop{\oplus}\limits_{q=0}\limits^{2}A_{(i-p, j-q)}$$

处理可得

$$
\begin{aligned}
A_{(i, j)}&=B_{(i, j)}\oplus A_{(i, j-1)}\oplus A_{(i, j-2)}\oplus A_{(i-1, j)}\oplus A_{(i-1, j-1)}\\&\oplus A_{(i-1, j-2)}\oplus A_{(i-2, j)}\oplus A_{(i-2, j-1)}\oplus A_{(i-2, j-2)}
\end{aligned}
$$

从左到右从上到下递推即可计算。

那末，如何判断是否有复制错误呢？

如果 $B$ 是直接由 $A$ 变换而来（而没有复制错误），那末 $A$ 的宽和高都比 $B$ 少 $2$，反之亦然。那末，计算出的 $A$ 的末两行、末两列均为 $0$，则这一次变换后一定没有复制错误。否则有。

如何修正这种错误？显然，$B_{(i, j)}$ 的错误直接使得 $A_{(i, j)}$ 反转。然后 $A_{(i, j)}$ 又使得 $A_{(i+1, j)}$ 和 $A_{(i, j+1)}$ 反转，这又使得 $A_{(i+1, j+1)}$ 反转三次（相当于反转）……以此类推，$B_{i, j}$ 造成的反转如下图（左上角表示 $A_{(i, j)}$，`1` 表示反转）：

```
110110110...
110110110...
000000000...
110110110...
110110110...
000000000...
110110110...
110110110...
000000000...
............
............
............
```

那末，直接反转回来就可以了。

什么时候不能继续逆推？
显然，当最末两行、两列的 $1$ 不再是一个复制错误能造成的形状的时候，或者宽和高中有一个小于等于 $2$ 的时候，就不可能由上一个网格变换得来。

注意一个细节：错误点不一定在网格内。所以，逆推再修正后可能有多余的全 $0$ 边框。要删去。

## 参考代码
```cpp
#include <iostream>
#include <cstdio>
#include <cstring>
const int W = 309;
int b[W][W], a[W][W], smr[W], smc[W], tt[W][W];
int w, h;
void smash() {  //My English is not good, so I use this unsuitable word 
	std::memset(smr, 0, sizeof(smr));
	std::memset(smc, 0, sizeof(smc));
	for(int i = 1; i <= h; i++) {
		for(int j = 1; j <= w; j++) {
			smr[i] += b[i][j];
		}
	}
	for(int j = 1; j <= w; j++) {
		for(int i = 1; i <= h; i++) {
			smc[j] += b[i][j];
		}
	}
	int r1 = 1, r2 = h, c1 = 1, c2 = w;
	while(r1 < h && smr[r1] == 0) r1++;
	while(r2 > 1 && smr[r2] == 0) r2--;
	while(c1 < w && smc[c1] == 0) c1++;
	while(c2 > 1 && smc[c2] == 0) c2--;
	h = r2 - r1 + 1;
	w = c2 - c1 + 1;
	for(int i = 1; i <= h; i++) {
		for(int j = 1; j <= w; j++) {
			tt[i][j] = b[i + r1 - 1][j + c1 - 1];
		}
	}
	for(int i = 1; i <= h; i++) {
		for(int j = 1; j <= w; j++) {
			b[i][j] = tt[i][j];
		}
	}
}
void out() {
	std::memset(smr, 0, sizeof(smr));
	std::memset(smc, 0, sizeof(smc));
	for(int i = 1; i <= h; i++) {
		for(int j = 1; j <= w; j++) {
			smr[i] += b[i][j];
		}
	}
	for(int j = 1; j <= w; j++) {
		for(int i = 1; i <= h; i++) {
			smc[j] += b[i][j];
		}
	}
	int r1 = 1, r2 = h, c1 = 1, c2 = w;
	while(r1 < h && smr[r1] == 0) r1++;
	while(r2 > 1 && smr[r2] == 0) r2--;
	while(c1 < w && smc[c1] == 0) c1++;
	while(c2 > 1 && smc[c2] == 0) c2--;
	for(int i = r1; i <= r2; i++) {
		for(int j = c1; j <= c2; j++) {
			std::cout << (b[i][j] == 0 ? '.' : '#');
		}
		std::cout << '\n';
	}
}
int main() {
	std::cin >> w >> h;
	for(int i = 1; i <= h; i++) {
		std::string tmp;
		std::cin >> tmp;
		for(int j = 1; j <= w; j++) {
			b[i][j] = (tmp[j - 1] == '.' ? 0 : 1);
		}
	}
	while(true) {
		if(w <= 2 || h <= 2) {
			out();
			break;
		}
		a[1][1] = b[1][1];
		for(int i = 1; i <= h; i++) {
			for(int j = 1; j <= w; j++) {
				int a02 = (j == 1 ? 0 : a[i][j - 2]), a12 = (j == 1 ? 0 : a[i - 1][j - 2]), a20 = (i == 1 ? 0 : a[i - 2][j]), a21 = (i == 1 ? 0 : a[i - 2][j - 1]), a22 = ((i > 1 && j > 1) ? a[i - 2][j - 2] : 0);
				a[i][j] = b[i][j] ^ a[i][j - 1] ^ a02 ^ a[i - 1][j] ^ a[i - 1][j - 1] ^ a12 ^ a20 ^ a21 ^ a22;
			}
		}
		bool bug = false;
		int r1, c2;
		for(int i = 1; i <= h; i++) {
			for(int j = 1; j <= w; j++) {
				if((i >= h - 1 || j >= w - 1) && a[i][j] == 1) {
					r1 = i;
					bug = true;
					goto BRKA;
				}
			}
		}
		BRKA: for(int i = h; i >= 1; i--) {
			for(int j = 1; j <= w; j++) {
				if(i >= h - 1 && a[i][j] == 1) {
					c2 = j;
					goto BRKB;
				}
			}
		}
		BRKB: if(bug) {
			for(int i = r1; i <= h; i += 3) {
				for(int j = c2; j <= w; j += 3) {
					a[i][j] ^= 1;
					a[i + 1][j] ^= 1;
					a[i][j + 1] ^= 1;
					a[i + 1][j + 1] ^= 1;
				}
			}
		}
		bool mis = false; 
		for(int i = 1; i <= h; i++) {
			for(int j = 1; j <= w; j++) {
				if((i >= h - 1 || j >= w - 1) && a[i][j] == 1) {
					mis = true;
					goto BRKC;
				}
			}
		}
		BRKC: if(mis) {
			out();
			break;
		} 
		for(int i = 1; i < h - 1; i++) {
			for(int j = 1; j < w - 1; j++) {
				b[i][j] = a[i][j];
			}
		}
		h -= 2;
		w -= 2;
		smash();
	}
	return 0;
}
```
