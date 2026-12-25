【数据删除】sol

（下设字符矩形为 $s$）

考虑哪些长度可能成为答案。

经过观察，可以发现一个长度 $len$ 是合法的则必然有 $len\mid n$ 或 $len\mid m$，证明如下：

考虑对矩形染色，将一个点 $(i,j)$ 染为 $(i+j)\bmod len$，则一次覆盖必然是覆盖掉了颜色为 $0,1,...,len-1$ 的点各一个，则染色后的矩形每种颜色出现次数必须相同。

考虑若 $len\nmid n$ 的同时有 $len\nmid m$，则每行有 $m\bmod len$ 个颜色多了一次，则每 $len$ 行每个颜色就同时多了 $m\bmod len$ 次，而由于 $len\nmid n$，故必然每个颜色不是同时多了一定的次数，故此时每种颜色出现次数并不相同，故若 $len\nmid n$ 成立则必有 $len\mid m$。

若 $len\nmid m$ 成立则必有 $len\mid n$ 的证明同上。

故一个长度 $len$ 是合法的则必然有 $len\mid n$ 或 $len\mid m$。

枚举 $len$，考虑如何 check。

模板显然必须是从 $s_{1,1}s_{1,2}...s_{1,len}$ 或 $s_{1,1}s_{2,1}...s_{len,1}$。

考虑我们从左往右，从上往下地枚举某个位置作为填充模板的开头。

若无法填充，由于矩形必须填充完，故显然无解；

若只能往下或往右，直接填充即可；

若同时能，我们断言往右填充必然是不劣的，证明如下：

假设现在枚举的位置是 $(i,j)$，若当前向下填充，考虑 $(i,j+1),...(i,j+len-1)$ 是如何被填充的。

若它们均是向下填充掉的，则说明模板串每个字符全同，显然有解则必然矩形全同，这样填显然没有问题。

否则，若在 $(i,j),(i,j+1),...,(i,j+t-1)$ 这些位置是向下填充掉的，后面是向右填充的，则说明模板串前 $t$ 个字符是全同的，而由于后面 $(i,j+t)$ 开始是被向右填充的，之前 $(i,j)$ 开始也是可以向右填充的，故 $s_{i,j+t}s_{i,j+t+1}...s_{i,j+len-1}$ 是模板串的一个 border。

根据刚才的那个 border 我们可以知道 $s_{i,j}s_{i,j+1}...s_{i,j+t-1}$ 是模板串的一个周期，故模板串仍然全同！

所以这种情况仍然是有解则必然矩形全同的，这样填显然没有问题。

证毕。

故枚举模板串后直接按上述方法填即可，判断是否是模板串直接 $O(len)$ 暴力判断即可，因为每次必然有 $len$ 个位置被填充，而一共有 $n\times m$ 个位置，故这样 check 单次时间复杂度是 $O(nm)$ 的。

总时间复杂度 $O((d(n)+d(m))nm)$（$d(x)$ 为 $x$ 的因数个数），可以通过本题。

#### 参代码考：


```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
ll n,m;
char s[1005][1005],ss[1005];
bool vis[1005][1005];
set<ll>val;
vector<ll>ans;
bool check(ll len)
{
	memset(vis,0,sizeof(vis));
	for(ll i=1;i<=n;++i)
		for(ll j=1;j<=m;++j)
		{
			if(vis[i][j])continue;
			if(j+len-1<=m)
			{
				bool ok=1;
				for(ll k=j;k<=j+len-1;++k)
					if(ss[k-j+1]!=s[i][k]||vis[i][k])
					{
						ok=0;break;
					}
				if(ok)for(ll k=j;k<=j+len-1;++k)vis[i][k]=1;
			}
			if(vis[i][j])continue;
			if(i+len-1<=n)
			{
				bool ok=1;
				for(ll k=i;k<=i+len-1;++k)
					if(ss[k-i+1]!=s[k][j]||vis[k][j])
					{
						ok=0;break;
					}
				if(ok)for(ll k=i;k<=i+len-1;++k)vis[k][j]=1;
			}
			if(vis[i][j])continue;
			return 0;
		}
	return 1;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(ll i=1;i<=n;++i)
		for(ll j=1;j<=m;++j)
		cin>>s[i][j];
	for(ll i=1;i<=n;++i)if(n%i==0)val.insert(i);
	for(ll i=1;i<=m;++i)if(m%i==0)val.insert(i);
	for(auto len:val)
	{
		bool ok=0;
		if(len<=m)
		{
			for(ll i=1;i<=len;++i)ss[i]=s[1][i];
			ok|=check(len);
		}
		if(len<=n)
		{
			for(ll i=1;i<=len;++i)ss[i]=s[i][1];
			ok|=check(len);
		}
		if(ok)ans.emplace_back(len);
	}
	cout<<ans.size()<<'\n';
	for(auto it:ans)cout<<it<<' ';
    return 0;
}
```
