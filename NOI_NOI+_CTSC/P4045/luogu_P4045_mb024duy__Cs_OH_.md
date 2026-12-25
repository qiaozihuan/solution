首先AC自动机是显然的。

发现数据范围极小，考虑状压。设 $f_{i,j,k}$ 表示前 $i$ 位，当前在字典树上节点 $j$，已经是子串的字符串集合是 $k$。复杂度大概计算一下就是 $\Theta(2^N\sum|S|\times L|\Sigma|)$，大概 $10^8$ 左右，可以通过。

而这个转移需要计算出AC自动机上每个节点自己的子串集合，也同样状压，节点 $i$ 继承 $fail_i$ 的状态。最后答案就是 $\sum_{i=0}^k f_{L,i,2^N-1}$，其中 $k$ 是AC自动机节点编号最大值。

然后如果答案不大于 $42$，进入第二阶段。设 $g_{i,j,k}$ 表示这个状态能否转移到可行方案（值显然只有0/1），反着从 $m$ 算到 $1$，转移是显然的。

然后 DFS 搜索即可，答案只有 $42$，不会 TLE。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
ll n,m,son[155][28],fa[155],v,tg[155];
ll f[30][155][1050],ans;
bool kx[30][155][1050];
string s;
ll p[105],vv;
void ins(string ss,ll k)
{
	ll rt=0;
	for(int i=0;i<ss.length();i++)
	{
		if(!son[rt][ss[i]-'a'+1]) son[rt][ss[i]-'a'+1]=++v;
		rt=son[rt][ss[i]-'a'+1];
	}
	tg[rt]|=(1<<k);
}
void getfail()
{
	queue<ll> q;
	for(int i=1;i<=26;i++)
		if(son[0][i]) q.push(son[0][i]);
	while(!q.empty())
	{
		ll nd=q.front();
		q.pop();
		tg[nd]|=tg[fa[nd]];
		for(int i=1;i<=26;i++)
		{
			if(son[nd][i]) fa[son[nd][i]]=son[fa[nd]][i],q.push(son[nd][i]);
			else son[nd][i]=son[fa[nd]][i];
		}
	}
}
void dfs(ll x,ll y,ll k)
{
	if(x==m)
	{
		for(int i=1;i<=m;i++) cout<<(char)(p[i]+'a'-1);
		cout<<endl;
		return;
	}
	for(int i=1;i<=26;i++)
		if(kx[x+1][son[y][i]][k|tg[son[y][i]]]) p[x+1]=i,dfs(x+1,son[y][i],k|tg[son[y][i]]);
}
int main()
{
	cin>>m>>n;
	for(int i=1;i<=n;i++) cin>>s,ins(s,i-1);
	getfail();
	f[0][0][0]=1;
	for(int i=0;i<m;i++)
		for(int j=0;j<=v;j++)
			for(int k=0;k<(1<<n);k++)
				for(int kk=1;kk<=26;kk++)
					f[i+1][son[j][kk]][k|tg[son[j][kk]]]+=f[i][j][k];
	for(int i=0;i<=v;i++)
	{
		ans+=f[m][i][(1<<n)-1];
		if(f[m][i][(1<<n)-1]) kx[m][i][(1<<n)-1]=true;
	}
	for(int i=m-1;i>=0;i--)
		for(int j=0;j<=v;j++)
			for(int k=0;k<(1<<n);k++)
				for(int kk=1;kk<=26;kk++)
					if(kx[i+1][son[j][kk]][k|tg[son[j][kk]]]) kx[i][j][k]=true;
	printf("%lld\n",ans);
	if(ans<=42) dfs(0,0,0);
	return 0;
}
```
