根据生日悖论，我们在期望意义下只需要随机约 $\sqrt{p}$ 次就可以找到两个串对于单哈希相同了。接着，考虑双哈希。

我们可以找到两个对于单哈希相同的串 $s1$ 和 $s2$，并且满足长度相同，容易证明这两个串任意拼接等量多次得到的串对于单哈希得到的哈希值任然相同。

于是我们只需要继续随机拼接 $s1$ 和 $s2$ 就可以了，容易发现还是满足生日悖论，所以期望 $\sqrt{p}$ 次就可以得到对于双哈希都相同的字符串。设我们随机拼接 $l$ 次，时间复杂度 $O(l^2\sqrt{p})$。但是 $l$ 不要太小，不然生日悖论就不适用了，因为字符串不够随机。

```cpp
#include <bits/stdc++.h>
using namespace std;

int b1, p1, b2, p2;
string s1, s2;
map<int, string> mp;

int strhash(const string &s, int b, int p)
{
  int val = 0;
  for(int i = 0; i < s.length(); i++)
    val = (1ll * val * b + s[i] - 'a' + 1) % p;
  return val;
}

string getstr()
{
	string s;
	for(int i = 1; i <= 30; i ++ )
		s += 'a' + rand() % 26;
	return s; 
}

string getstr2()
{
	string s;
	for(int i = 1; i <= 30; i ++ )
		s += (rand() & 1) ? s1 : s2;
	return s;
}

int main()
{
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	srand(time(0));
	cin >> b1 >> p1 >> b2 >> p2;
	while(1)
	{
		string s = getstr();
		int h = strhash(s, b1, p1);
		if(mp.count(h) && s != mp[h])
		{
			s1 = mp[h], s2 = s;
			break;
		}
		else
			mp[h] = s;
	}
	mp.clear();
	while(1)
	{
		string s = getstr2();
		int h = strhash(s, b2, p2);
		if(mp.count(h) && s != mp[h])
		{
			cout << mp[h] << endl << s;
			return 0;
		}
		else
			mp[h] = s;
	}
	return 0; 
}
```
