一个显然的观察是若原串的第 $x$ 字符删除了原串的第 $y$ 个字符就连一条 $(x,y)$ 的边，则肯定会形成一个森林结构，并且每个子树都满足根在最左侧并且节点被排在一个连续的区间上。那我们可以区幻想一些 dp，比如 $f_{l,r}$ 表示能否把 $[l,r]$ 删到只剩下 $s_l$ 一个字符。

根据这个性质显然还有如果 $f_{l,r}=1$ 则 $f_{l,r-1}=1$。因为 $r$ 必然是一个叶子，删掉对这棵树还能否构造出来没有影响。于是可以设 $f_{x}$ 表示最多删掉 $(x,f_x]$ 内的字符。

那我们显然有一个 dp：从后往前走，初始状态下 $f_x=x$，一直看 $x$ 能否消掉 $f_x+1$，如果能就把 $f_x$ 变成 $f_{f_x+1}$。

考虑他的正确性。首先 $f_n$ 肯定是对的。然后从后往前看，现在在 $p$ 这个位置，若 $[p+1,n]$ 都是对的则显然有一个性质就是形如 $[x,f_x]$ 的区间要么不交要么包含，并且即使加入了当前的 $[p,f_p]$ 依然满足这个性质。再分析一下什么情况下这么 dp 是错的，无非就是某个 $f_x>f_{f_p+1}(x\le f_p)$，但是这种情况不可能出现。

同时由于我们的这个性质，还能约束复杂度是对的。

然后就可以再整一个 dp，$g_x$ 表示做 $[x,n]$ 这部分问题的答案。转移的时候就枚举 $g_{[x+1,f_x+1]}$ 看看哪个最小。直接这样 dp 就能做到 $O(n^3)$。

首先的一个优化就是这个 dp 是显然能单调栈的。这样我们就只需要 $O(n)$ 次 $g$ 的比较了。

而 $g$ 的比较也是可以优化的。考虑你暴力写代码会写出什么样的东西，无非就是：

```cpp

int chk(int x,int y)
{
	if(x==n+1)return 1;
	if(y==n+1)return -1;
	if(s[x]<s[y])return 1;
	if(s[y]<s[x])return -1;
	
	int w=chk(g[x],g[y]);
	return w;
}
```

而这个过程是可以倍增的。那么最后整道题的复杂度就变成了 $O(n\log n)$。

[Link.](https://www.luogu.com.cn/record/284109396)

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int mod=998244353,inf=0x3f3f3f3f;
const int N=1e6+10,M=30;
mt19937 rnd(time(0));
int m,n; 
int op[M][M],f[N];
string s;
int g[N];

unsigned int hsh[N][20],pw[N];
int nxt[N][20];
const int base=199;

int chk(int x,int y,int L)
{
	if(x==n+1)return 1;
	if(y==n+1)return -1;
	if(s[x]<s[y])return 1;
	if(s[y]<s[x])return -1;
	
	if(hsh[x][L]==hsh[y][L])
		return chk(nxt[x][L],nxt[y][L],L-1);
	return chk(x,y,L-1);
}
int stk[N],top;
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	freopen("candy.in","r",stdin);
	freopen("candy.out","w",stdout);
	cin >> m >> n;
	for ( int i = 0 ; i < m ; i++ )
		for ( int j = 0 ; j < m ; j++ )
		{
			char ch;cin >>ch;
			op[i][j]=ch-'0'; 
		}
	cin >>s;s=" "+s;
//	int cl=clock();
	for ( int i = n ; i ; i-- )
	{
		f[i]=i;
		while(f[i]<n&&op[s[i]-'a'][s[f[i]+1]-'a'])f[i]=f[f[i]+1];
//		cerr << i << " " << s[i] << " " << f[i] << 
	}
	
	pw[0]=1;
	for ( int i = 1 ; i <= (1ll<<19) ; i++ )pw[i]=pw[i-1]*base;
	
//	cerr << clock()-cl << endl;
//	for ( int i = 1 ; i <= n ; i++ )cerr << f[i] << " ";
//	cerr << endl; 
	stk[++top]=n+1;
	for ( int i = 0 ; i < 20 ; i++ )nxt[n+1][i]=n+1;
	
	for ( int i = n ; i ; i-- )
	{
		int l=1,r=top;
		while(l<r)
		{
			int mid=(l+r)/2;
			if(stk[mid]<=f[i]+1)r=mid;
			else l=mid+1;
		}
		g[i]=stk[l];
		
		nxt[i][0]=g[i];hsh[i][0]=s[i];
		for ( int j = 1 ; j < 20 ; j++ )
		{
			nxt[i][j]=nxt[nxt[i][j-1]][j-1];
			hsh[i][j]=hsh[i][j-1]*pw[1ll<<j-1]+hsh[nxt[i][j-1]][j-1];
		}
		
//		for ( int j = top ; j ; j-- )
//			if(stk[j]>f[i]+1)break;
//			else g[i]=stk[j];
//		g[i]=f[i]+1;
//		for ( int j = i+1 ; j <= f[i] ; j++ )
//			g[i]=chk(g[i],j)==1?g[i]:j;
		while(top&&chk(i,stk[top],19)==1)top--;
		stk[++top]=i;
	}
//	for ( int i = 1 ; i <= n ; i++ )cerr << g[i] << " ";
//	cerr << endl;
	cout << s[1];
	while(g[1]!=n+1)
	{
		cout << s[g[1]];
		g[1]=g[g[1]];
	}
	return 0;
}


```
