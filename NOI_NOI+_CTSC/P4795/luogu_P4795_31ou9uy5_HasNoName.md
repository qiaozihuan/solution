### 思路

不难想到 $O(N^2M)$ 的算法。

枚举每个字符串，并判断其是否合法即可。

然后这种复杂度显然超标的算法就能获得 `70` 分的好成绩。

考虑优化这个过程。

可以发现如果一个字符串合法，则所有字符串总共不同的位置个数之和一定为 $(N-1)\times K$。

在每个 $1$ 到 $M$ 位置上开个桶记录每个字符出现的次数，之后的每个位置与其不同的位置个数的答案就是 $N$ 减去与这一项字符相同的的串的个数。

然后还是 `TLE` 个一个点，拿了 `97` 分。

由于答案只有一个，所以可以在找到答案时跳出，于是想到随机化数列。

可以使有 `C++` 中的 `random_shuffle`。

这样跑得非常快，所有点均可以在一秒内跑过。

[AC 记录](https://www.luogu.com.cn/record/189213718)。

### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4105;
struct T
{
	int w;
	string s;
}s[N];
int cnt[N][4];
int get(char x)//得到字符x在数字中的映射
{
	if(x=='A')return 0;
	if(x=='T')return 1;
	if(x=='G')return 2;
	return 3;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int n,m,k;
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++)
	{
		cin>>s[i].s;
		s[i].w=i;
		for(int j=0;j<m;j++)
			cnt[j][get(s[i].s[j])]++;//计数
	}
	random_shuffle(s+1,s+n+1);
	for(int i=1;i<=n;i++)
	{
		int sum=0;
		for(int j=0;j<m;j++)
			for(int p=0;p<4;p++)//其实可以直接用(n-cnt[get(s[i].s[j])])的
				if(p!=get(s[i].s[j]))
					sum+=cnt[j][p];
		if(sum!=(n-1)*k)continue;
		bool flag=1;
		for(int j=1;j<=n;j++)
		{
			if(i==j)continue;
			int cnt=0;
			for(int p=0;p<m;p++)
				cnt+=s[i].s[p]!=s[j].s[p];//暴力
			if(cnt!=k)
			{
				flag=0;
				break;
			}
		}
		if(flag)
		{
		    cout<<s[i].w<<'\n';
		    return 0;//跳出
		}
	}
	return 0;
}
```
