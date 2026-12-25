有两个挺废话的性质：

- 两个连续段之间，前面段的开头字符必然等于后面段的结尾字符。
- 一个段中必然不能出现连续相等的字符。

设 $dp_{i,a,b,c}$ 表示最后一段最后字母为 $a$，第一个字母为 $b$，倒数第二段的第一个字母为 $c$。

方程有点难以理解，画个图说明一下。

![](https://cdn.luogu.com.cn/upload/image_hosting/xnb8t43l.png)

发现如果 $d \ne a$ 那就是可以让他们两个拼在一起，$dp_{i,a,b,c}=\sum dp_{i-1,d,b,c}$。

如果 $c=d$ 那么就是上一段完全符合要求且已经完结撒花了，于是我们让 $a$ 字符自己新开一段，$dp_{i,a,a,b}=\sum dp_{i-1,d,b,c}$。

答案就是 $\sum dp_{n,i,j,i}$。

原因见图。

![](https://cdn.luogu.com.cn/upload/image_hosting/fvelid7n.png)

于是我们就愉快的做完啦。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod = 1e9 + 7;
int dp[100010][4][4][4] , ans;
string dna = "AGCT" , s;
int main()
{
	cin >> s;
	s = '_' + s;
	for(int i = 0 ; i < 4 ; i ++)
		for(int j = 0 ; j < 4 ; j ++) if(s[1] == '?' || s[1] == dna[j]) dp[1][j][j][i] = 1;
	for(int i = 2 ; i < s.size() ; i ++)
	{
		for(int a = 0 ; a < 4 ; a ++)
		{
			if(s[i] != '?' && s[i] != dna[a]) continue;
			for(int b = 0 ; b < 4 ; b ++)
			{
				for(int c = 0 ; c < 4 ; c ++)
				{
					for(int d = 0 ; d < 4 ; d ++)
					{
						if(d != a) dp[i][a][b][c] += dp[i - 1][d][b][c] , dp[i][a][b][c] %= mod;
						if(c == d) dp[i][a][a][b] += dp[i - 1][d][b][c] , dp[i][a][a][b] %= mod;
					}
				}
			}
		}
	}
	for(int i = 0 ; i < 4 ; i ++) for(int j = 0 ; j < 4 ; j ++) ans += dp[s.size() - 1][i][j][i] , ans %= mod;
	printf("%d" , ans);
    return 0;
}
```
