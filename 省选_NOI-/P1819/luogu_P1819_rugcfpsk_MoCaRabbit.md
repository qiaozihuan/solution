NOIP 前写题解获取 rp。

子序列自动机其实没那么难啊。

一个贪心策略，就是一个子序列 $s$ 可以以位置 $x$ 结尾，也可以以 $a$ 结尾，如果 $x<a$，那么以 $x$ 扩展一定比 $a$ 去扩展优。

证明很简单，一个位置越靠前能选的项越多且能选的项严格覆盖位置靠后的项。

于是设 $dp_{x,y,z}$ 为以第一个串为 $x$ 结尾和第二个串为 $y$ 结尾和第三个串 $z$ 结尾的且不以任何一个满足 $a<x$ 或 $b<y$ 或 $c<z$ 的 $a$ 和 $b$ 和 $c$ 结尾的子序列的个数。

这样就可以不重复的计数所有子序列了，因为一个子序列 $s$ 只会被一个状态计数。

而又因为贪心策略，于是这样子做一定可以不重不漏统计到所有的子序列。

预处理出一个位置后面出现每个字符的最靠前的位置，就可以快速转移。

然后就可以 dp 了，我这里写的倒着 dp 的记忆化（状态是与上面倒着定义的）。

记得减空串。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
const int mod=1e8;
int n;
string a,b,c;
int p[160][26],q[160][26],r[160][26];
int dp[160][160][160];
bool vis[160][160][160];
inline int ask(int x,int y,int z){
	if(vis[x][y][z]) return dp[x][y][z];
	int ans=1;
	for(int i=0;i<26;i++) if(p[x][i] && q[y][i] && r[z][i]) ans=(ans+ask(p[x][i],q[y][i],r[z][i]))%mod;
	vis[x][y][z]=1;
	return dp[x][y][z]=ans;
}
signed main() {
	cin>>n>>a>>b>>c,a=" "+a,b=" "+b,c=" "+c;
	for(int i=n-1;i>=0;i--){
		for(int j=0;j<26;j++) p[i][j]=p[i+1][j],q[i][j]=q[i+1][j],r[i][j]=r[i+1][j];
		p[i][a[i+1]-'a']=i+1,q[i][b[i+1]-'a']=i+1,r[i][c[i+1]-'a']=i+1;
	}
	cout<<(ask(0,0,0)+mod-1)%mod;
	return 0;
}
```
