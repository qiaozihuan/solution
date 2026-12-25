上篇题解被叉了，但我又多了一种思路。

---

首先，显然的一个性质：合法印章一定是原串的一个 border，因为最前面和最后面一定要印。

接下来，考虑对于一个 border，怎么检验它是否合法。设原串长度为 $n$，这个 border 的长度为 $m$，则可以用 KMP 算法跑一次单模匹配。很明显，如果两个匹配位置相差超过 $m$，那中间就印不上，那么这个印章就是不行的。这个部分复杂度最大 $O(n)$。

好的，我们把答案的范围限定在 border 长度里了。并且根据 border 的性质，border 的 border 也是 border（好绕口），所以容易求出所有的 border。那么如何找到最短合法的呢？

:::info[一些错误想法]{open}
暴力判断？显然不行，因为全部是一个字母的字符串就可以卡到 $O(n^2)$。

二分？也不行。从某工单中截取的 hack：`cabcabccabccabcabc`，`cabc` 合法但 `cabcabc` 不合法。

但是好像构造不出一种数据同时卡掉二分与暴力？我没研究过，这个留给后人了。
:::

我的做法是一些暴力判断的优化。

注意到，如果一个串的一个 border 长度超过它的一半，那么它可以，这个 border 就一定可以。

证明是显然的，看看下面的例子就明白了：一定可以用这个 border 拼出原串。
```plain
abcabcab

abcab
   abcab
```
所以，暴力判断的时候从小到大判断，如果一个串长度不超过上一个的一半就跳过，这样就行了。因为每一次判断，判断的 border 长度都至少增加一倍，所以最多判断 $O(\log n)$ 次，总复杂度 $O(n \log n)$。
:::success[code]
```
#include<bits/stdc++.h>
using namespace std;
//#define int long long
//#pragma GCC optimize(3,"Ofast","inline")
const int N=1e6+10;
string s;
int n;
int p[N];
void init()
{
	p[1]=0;
	int j=0;
	for(int i=2;i<=n;i++)
	{
		while(j&&s[j+1]!=s[i]) j=p[j];
		if(s[j+1]==s[i]) j++;
		p[i]=j;
	}
}
bool check(int x)
{
	int j=0;
	string t=s.substr(0,x+1);
	int lp=0;
	for(int i=1;i<=n;i++)
	{
		while(j&&t[j+1]!=s[i]) j=p[j];
		if(t[j+1]==s[i]) j++;
		if(j==x)
		{
			if(i-lp>x) return 0;
			lp=i;
			j=p[j];
		}
	}
	return 1;
}
signed main()
{
	cin>>s;
	n=s.size();
	s=' '+s;
	init();
	int k=n;
	vector<int>vec;
	while(k)
	{
		vec.push_back(k);
		k=p[k];
	}
	reverse(vec.begin(),vec.end());
	for(int i=0;i<vec.size();i++)
	{
		if(i!=0&&vec[i-1]*2>=vec[i]) continue;
		if(check(vec[i]))
		{
			cout<<vec[i];
			return 0;
		}
	}
	return 0;
}
```
:::
