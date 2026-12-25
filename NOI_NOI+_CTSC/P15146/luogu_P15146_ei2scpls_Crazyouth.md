## 分析

首先不难发现一定存在 $|t|=1$ 使 $f(t)$ 最大，所以第一步，对每个字母数一次前缀和，可以直接找到区间内哪些字母对 $[l,r]$ 中的 $f(t)$ 有贡献。

接下来，考虑对于一个串 $u$ 满足 $f(u)$ 在区间中最大，如果区间中每一个 $u$ 后面都是某一个串 $v$ 满足 $v\cap u=\varnothing$，那么 $u+v$ 也满足 $f(u+v)$ 在区间最大。

因此，我们考虑一个数组 $p$，其中 $p_i$ 表示最小的满足 $s_j=s_i,s_{j+1}\ne s_{i+1}$ 的 $j$，则某个字母 $c$ 满足它在区间 $[l,r]$ 中所有出现位置的下一个位置都是另一个字母 $d$，当且仅当**对于所有 $c$ 出现的位置 $x$ 都有 $p_x>r$，并且 $s_r\ne c$**（当然为了出现次数尽可能多应当有 $f(c)$ 在区间内最大）。

而实际上每一个 $x$ 都满足 $p_x>r$ 等价于区间内第一个 $x$ 满足 $p_x>r$，因为这个限制是最严的。一旦 $c$ 满足上面这个条件，就说明 $\overline{cd}$ 这个串满足 $f(\overline{cd})$ 最大。同时若 $d$ 也满足这个条件（设 $d$ 后字母都是 $e$，且 $e\ne c$），有 $f(\overline{cde})$ 也是最大的，以此类推。我们称 $c$ 后都是 $d$ 这种情况为一次从 $c$ 到 $d$ 的拓展。

然后对于每一次询问，我们对区间里的字母都统计一个量 $cnt_c$ 表示从字母 $c$ 开始最多能进行几次拓展，其递推（$cnt_c=cnt_d+1$ 当 $c$ 可以拓展至 $d$）可以使用记忆化搜索完成，一次询问最多搜 $\Sigma$ 次（$\Sigma$ 为字符集大小，这里是 $26$）。

上述所需数组（$p$ 数组、前缀和数组，以及求某一个位置的下一个某一个字符的位置等）均可在 $O(n\Sigma)$ 时间内预处理得到。因此总复杂度 $O((n+q)\Sigma)$。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
int nxt[500010],sp[500010],sum[500010][26],lst[26],cnt[26],nc[500010][26],vis[26];
string s;
int check(int t,int l,int r)
{
	if(cnt[t]) return cnt[t];
	vis[t]=1;
	if(sp[nc[l][t]]>r&&s[r]-'a'!=t&&!vis[s[nc[l][t]+1]-'a']) cnt[t]=check(s[nc[l][t]+1]-'a',l,r)+1;
	else cnt[t]=1;
	vis[t]=0;
	return cnt[t];
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	int n,q;
	cin>>n>>q>>s;
	s=' '+s+'#';
	for(int i=1;i<=n;i++) for(int j=0;j<26;j++) sum[i][j]=sum[i-1][j]+(j==s[i]-'a');
	for(int i=n;i;i--)
	{
		if(!lst[s[i]-'a']) nxt[i]=1e9;
		else nxt[i]=lst[s[i]-'a'];
		lst[s[i]-'a']=i;
		for(int t=0;t<26;t++)
		if(lst[t]) nc[i][t]=lst[t];
		else nc[i][t]=1e9;
	}
	for(int i=n;i;i--)
	{
		if(nxt[i]==1e9) sp[i]=1e9;
		else sp[i]=(s[i+1]==s[nxt[i]+1]?sp[nxt[i]]:nxt[i]);
	}
	while(q--)
	{
		memset(vis,0,sizeof vis);
		memset(cnt,0,sizeof cnt);
		int l,r,mx=0,ans=0;
		cin>>l>>r;
		for(int t=0;t<26;t++) mx=max(mx,sum[r][t]-sum[l-1][t]);
		for(int t=0;t<26;t++)
		{
			if(sum[r][t]-sum[l-1][t]<mx) continue;
			ans=max(ans,check(t,l,r));
		}
		cout<<ans<<'\n';
	}
}
