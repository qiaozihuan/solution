### 题意：

求解最短的印章长度能使印章可以印完整一个字符串，其中 $s \leq 5e5$。

### 思路：

题意比较的好理解，接下来是思路。看到数据范围，不能想到可以进行 $dp$ 求解。状态也就好确定了。

设 $f_i$ 表示到 $i$ 这个位置所需要的印章的最短长度，那么最终的答案就是 $f_n$ 了。接下来思考转移方程怎么写，比较显然的是， $f_i$ 只能有  $i$ 和 $f[nxt[i]]$ 这两种取值（如果读者有不明白的可以自己手模几组样例好好领悟领悟）。然后考虑如何快速判断能否取 $f[nxt[i]]$ 这种取值，由于其实解决字符串的方式就那么几种（真的不多），所以就想到了用 $kmp$ 算法进行求解。 

那么算法思路也就确定下来了。

我们在存一个数组 $g_i$ 表示用长度为 $i$ 的印章最多可以印多少长度的字符串，这个值我们是可以在每次判断后进行更新的，那么要想可以取 $f[nxt[i]]$ 这种取值，只要判断 $g[f[nxt[i]]]\ge i-nxt[i]$ 是否成立即可，就是判断用 $f[nxt[i]]$ 的印章长度最多能印的长度是否大于 $i-nxt[i]$，这样的话我们就一定可以转化出来。

细节稍微注意一下即可。

## 代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=5e5+5;
string s;
ll nxt[N],f[N],g[N],n;
void nex(string x){//next数组求解模板
	nxt[1]=0;
	for(int cur=2,now=0;cur<=n;cur++){
		while(now>0&&s[cur]!=s[now+1]){
			now=nxt[now];
		}
		if(s[cur]==s[now+1]) now++;
		nxt[cur]=now;
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>s;
	n=s.size();
	s=' '+s;
	nex(s);
	for(int i=1;i<=n;i++){//核心dp部分
		f[i]=i;
		if(g[f[nxt[i]]]>=i-nxt[i]){//好好想一想为什么这样就成立了
			f[i]=f[nxt[i]];
		}
		g[f[i]]=i;
	}
	cout<<f[n];
	return 0;
}

```
