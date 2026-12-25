# 不用栈的做法

今天考到这题了，来发篇题解。

## 题意
这个题意只保留了这道题**最核心**的题意。


把 $n$ 个字符串分成 $2$ 部分，使得一个部分中的任意两个字符串中的一个是另一个的最长公共子序列。

## sol
我们可以想到模拟（因为这是凉心模拟赛 CSP-S T1）：先将字符串按长度排序，对于一个新加的字符串，都加到任意一个可以添加的部分的后面。但是，我们发现在这组样例下 WA 了：

```
4
AAACACACACACACACAC
A
C
AC
AAA
```
处理到 `AC` 串时，可以将它添加到任意一个部分的后面。那它就占了 `AAA` 的“坑”。

考虑贪心。如果一个串无法添加到任何一个部分后面，我们就考虑“将第一个部分的某些较长的串移动到第二个串”。贪心的，我们只希望尽可能少的串接到第二个串，这样能让正确性更高。二分即可。

时间复杂度感觉会炸：如果一直反悔，时间复杂度会达到 $\Theta(n^3)$。但 ICPC 都卡不掉我，谁能卡掉我？

```
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;
string u,s[5005],a[5005];
int n;
pair<int,int> b[5005];
bool check(string s,string t){
	int i = 0,j = 0;
	for (;i < s.size();++i){
		while (j < t.size() && s[i] != t[j]) ++j;
		if (j >= t.size()) return 0;
		++j;
	}
	return 1;
}
bool nck(string s,string t){
	return !check(s,t);
}
vector<string> v1,v2;
int main(){
	// freopen("evolve.in","r",stdin);
	// freopen("evolve.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> u;
	for (int i = 1;i <= n;++i) cin >> s[i],b[i] = make_pair(s[i].size(),i);
	sort(b + 1,b + n + 1);
	for (int i = 1;i <= n;++i) a[i] = s[b[i].second];
	v1.emplace_back("");
	v2.emplace_back("");
	for (int i = 1;i <= n;++i){
//		cerr << i << endl;
		if (check(*v1.rbegin(),a[i])) v1.emplace_back(a[i]);
		else if (check(*v2.rbegin(),a[i])) v2.emplace_back(a[i]);
		else {
			int l = 0,r = v1.size() - 1,ans = -1;
			while (l <= r){
				int mid = l + r >> 1;
//				cerr << mid << endl;
				if (check(v1[mid],a[i])){
					ans = mid;
					l = mid + 1;
				} else r = mid - 1;
			} // 二分
//			cerr << ans << endl;
			if (ans == -1){
				cout << "impossible";
				return 0;
			} else {
				int j;
				vector<string> tmp;
				for (int k = 0,j = ans + 1;j < v1.size();++j){
				while (k < v2.size()) tmp.emplace_back(v2[k++]);
				tmp.emplace_back(v1[j]);
				} // 合并第一段多出来的和第二段原来的。
				v2 = tmp;
				for (j = 1;j < v2.size();++j)
					if (!check(v2[j - 1],v2[j])){
						cout << "impossible";
						return 0;
					} // 判断
                int ttt = v1.size();
				for (int i = ans + 1;i < ttt;++i) v1.pop_back();
				v1.emplace_back(a[i]);
			}
		}
	}
//	cerr << "What?";
	sort(v1.begin(),v1.end(),[](string x,string y){
		return x.size() < y.size();
	});
	sort(v2.begin(),v2.end(),[](string x,string y){
		return x.size() < y.size();
	});
	if (!check(*v1.rbegin(),u) || !check(*v2.rbegin(),u)) cout << "impossible";
	else {
		v1.erase(v1.begin());
		v2.erase(v2.begin());
		cout << v1.size() << ' ' << v2.size();
		for (auto c:v1) cout << '\n' << c;
		for (auto c:v2) cout << '\n' << c;
	}
}

```
