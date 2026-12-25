看完题目容易发现，题目中有 $2n$ 个人，但是只让有 $n$ 分钟，那么就意味着每一分钟两个厕所中都有人。

首先明确一点，因为女生可以随便进，但是男生只能使用一个厕所，所以当男生的数量超过 $1$ 时，肯定无法在 $n$ 分钟内完成。

于是，我们可以转化一下：
- 设 $F = +1$，$M = -1$
- 需要保证任何时候的后缀和 $\ge 0$
- 最大不满意度取决于最小前缀和

不难想到，当男生太多时，肯定要插入一个女生，于是我们可以维护剩余女生的数量，当前缀和大于 $0$ 时，需要插入一个女生。\
在这里只需要计算需要提前的数量，然后再求出最大不满意度即可。

代码：
```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e5 + 1;
string s[N];
int n, m, sum, ans = -1, k[N];
signed main() 
{
    cin >> n >> m;
    for(int i = 1; i <= m; i++) 
	{
		cin >> s[i] >> k[i];
		reverse(s[i].begin(), s[i].end());//反转字符串，方便后面处理
	}
    for(int i = m; i >= 1; i--) 
	{
        int cnt = 0, minx = 0, len = s[i].size();
        for(int j = 0; j < len; j++) 
		{
			if(s[i][j] == 'M') cnt--;
			else if(s[i][j] == 'F') cnt++;
			minx = min(minx, cnt);
		}
        if(cnt < 0) sum += cnt * (k[i] - 1);
        ans = min(ans, sum + minx);
        sum += cnt;
		if(cnt >= 0) sum += cnt * (k[i] - 1);
    }
    if(sum < 0) cout << -1;
    else cout << -ans - 1;
    return 0;
}
```
