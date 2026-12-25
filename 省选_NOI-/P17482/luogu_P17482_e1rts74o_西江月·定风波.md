代码根据考场上代码思路独立编写，所以应该会有一些不同。写代码的时候凭记忆尽量还原了一部分考场代码。

思路比较顺畅自然，稍有细节。

变量名的意思是我推测的。

套路地，去绝对值。

然后考虑两个东西怎么算。一个是 $r_i-x_i$，还有一个是 $x_i-r_i$。

对于前者，要尽可能取大的 $r_i$，因此有：

$$r_i=\sum |A_j-B_j|+\sum\dfrac{(m-|A_j-B_j|)}{2}$$

合并同类项则有：

$$r_i=\sum\dfrac{(m+|A_j-B_j|)}{2}=\dfrac{nm+\sum|A_j-B_j|}{2}$$

那么有：

$$r_i-x_i=\dfrac{nm+\sum|A_j-B_j|}{2}-x_i$$

维护这个式子的两倍，那么就是

$$2(r_i-x_i)=nm+\sum|A_j-B_j|-2x_i$$

对于后者，要尽可能取小的 $r_i$，因此有：

$$r_i=\sum\dfrac{(m-|A_j-B_j|)}{2}$$

那么有：

$$x_i-r_i=x_i-\dfrac{nm-\sum|A_j-B_j|}{2}$$

维护这个式子的两倍，那么就是

$$2(x_i-r_i)=2x_i+\sum|A_j-B_j|-nm$$

发现共同的是 $\sum|A_j-B_j|$，开一个变量叫 `S`（same 的缩写） 记录这个东西。

剩下的在变化，开一个变量叫 `C`（changing 的缩写） 记录这个东西。

现在我们只要枚举 $x_i-r_i$ 的正负性，让 $r_i-x_i$ 为正的位为 $0$，其他位为 $1$。很容易就能给出一个 $O(nm2^n)$ 的做法。

考虑优化，可以用格雷码，每次只修改一位。

那么定义一个变量 `g`（gray 的缩写）记录格雷码，`d`（difference 的缩写）记录和上一个格雷码不同的位，用变量 `k` 表示这一位。

每次只修改一位的话，就可以 $O(m)$ 更新 `S`，$O(1)$ 更新 `C`。只需要记录每一个人目前是 $r_i-x_i$ 为正还是 $x_i-r_i$ 为正（用数组 `s`，symbol 的缩写）就可以实现上述更新。

时间复杂度 $O(m2^n)$。可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, m, x[305], cha[305], c[305], s[305], res[305];
long long C, S;
string st[205];
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++)
		cin >> x[i];
	for (int i = 1; i <= n; i++){
		cin >> st[i];
		st[i] = " " + st[i];
	}
	for (int i = 1; i <= m; i++){
		cha[i] = 0;
		for (int j = 1; j <= n; j++){
			if (st[j][i] == 'A')
				cha[i]++;
			else
				cha[i]--;
		}
		S += abs(cha[i]);
	}
	for (int i = 1; i <= n; i++){
		c[i] = 2 * x[i] - m;
		C -= c[i];
	}
	long long ans = S + C;
	int lst = 0, fs = 0;
	memset(s, -1, sizeof s);
	for (int i = 1; i < (1 << n); i++){
		int g = i ^ (i >> 1);
		int d = g ^ lst;
		int k = __builtin_ctz(d) + 1;
		C -= 2 * s[k] * c[k];
		for (int j = 1; j <= m; j++){
			if (st[k][j] == 'A')
				cha[j] += 2 * s[k];
			else
				cha[j] -= 2 * s[k];
		}
		S = 0;
		for (int j = 1; j <= m; j++)
			S += abs(cha[j]); 
		s[k] = -s[k];
		if (S + C > ans){
			ans = S + C;
			fs = g;
		}
		lst = g;
	}
	for (int i = 1; i <= n; i++){
		for (int j = 1; j <= m; j++){
			if (fs & (1 << i - 1)){
				if (st[i][j] == 'A')
					res[j]--;
				else
					res[j]++;
			}else{
				if (st[i][j] == 'A')
					res[j]++;
				else
					res[j]--;
			}
		}
	}
	for (int i = 1; i <= m; i++)
		cout << (res[i] >= 0 ? 'A' : 'B');
	return 0;
}
```
