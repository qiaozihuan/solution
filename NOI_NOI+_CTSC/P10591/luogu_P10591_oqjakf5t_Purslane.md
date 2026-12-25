# Solution

哦哦斯特林反演哦哦。

设 $g_i$ 为，最终图有 $i$ 个连通块的方案数。$f_i$ 为，钦定有 $i$ 个连通块的方案数（即，你将其强制划分为 $i$ 个连通块让他们之间没有连边）。

根据定义写出：

$$
f_i = \sum_{j = i}^n g_j {j \brace i}
$$

略加反演有：

$$
g_i = \sum_{j=i}^n f_j (-1)^{j-i} {j \brack i}
$$

你要求 $g_1$，所以就是：

$$
\sum_{j=1}^n f_j (-1)^{j-1} (j-1)!
$$

所以只用算 $f_i$。

考虑直接爆搜，贝尔数复杂度。然后得到 $O(n^2)$ 条限制，将他们进行高斯消元即可。高斯消元复杂度为 $O(s^2)$（推荐使用线性基进行动态高斯消元）。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=65;
int n,m,ans,ok[MAXN][MAXN][MAXN],bs[MAXN],st[MAXN],frac[MAXN];
inline void insert(int eq) {ffor(i,0,m-1) if(eq&(1ll<<i)) {if(bs[i]) eq^=bs[i]; else return bs[i]=eq,void();}return ;}
void dfs(int dep,int stx) {
	if(stx==0) {
		memset(bs,0,sizeof(bs));
		ffor(i,1,dep-1) ffor(j,i+1,dep-1) ffor(x,1,n) if(st[i]&(1<<x-1)) ffor(y,1,n) if(st[j]&(1<<y-1)) {
			int eq=0;
			ffor(tc,1,m) if(ok[tc][x][y]) eq|=(1ll<<tc-1);
			insert(eq);
		}
		int cnt=0;
		ffor(i,0,m-1) if(!bs[i]) cnt++;
		if(dep%2==0) ans+=(1ll<<cnt)*frac[dep-2];
		else ans-=(1ll<<cnt)*frac[dep-2];
		return ;
	}
	for(int S=stx;S;S=(S-1)&stx) if((S&-S)==(stx&-stx)) st[dep]=S,dfs(dep+1,stx-S);
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>m;
	frac[0]=1;
	ffor(i,1,15) frac[i]=frac[i-1]*i;
	ffor(tc,1,m) {
		string S;
		cin>>S;	
		ffor(N,1,10) if(N*(N-1)/2==S.size()) n=N;
		int tot=0;
		ffor(i,1,n) ffor(j,i+1,n) ok[tc][i][j]=ok[tc][j][i]=S[tot]-'0',tot++;
	}
	dfs(1,(1<<n)-1);
	cout<<ans;
	return 0;
}
```
