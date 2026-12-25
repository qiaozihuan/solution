::::success[第一部分]{open}

对于前 $60$ 分，一定要先做一下 [P4052](https://www.luogu.com.cn/problem/P4052)。

参考 P4052 将所有忌讳词语放到 ACAM 上。设一个 $f_{i,l}$ 表示当前在 ACAM 上的 $i$ 节点，已经拼出了长度为 $l$ 的禁咒法术。考虑下一步拼基本词汇 $s_j$ 且拼完的时候走到了节点 $v$，那么有转移 $f_{v,l+|s_j|}=f_{v,l+|s_j|}+f_{i,l}$。

注意如果从 $i$ 跳到 $v$ 的路径上存在非法标记（这个是在 ACAM 上就建好了的，具体的做法也请参考 P4052），那么这个状态作废。

::::

::::success[第二部分]{open}
然后是 $80$ 分，这部分可以先去做一下 [SP1676](https://www.luogu.com.cn/problem/SP1676) 和 [CF696D](https://www.luogu.com.cn/problem/CF696D)，做完之后可能会对这部分有一个更好的理解（可以想想矩阵的图意义）。

原题可以转化成从 ACAM 根节点走 $l$ 步，可形成的合法方案数总和。

注意到基本词汇长度只有 $1$，一次转移只走一步，我们可以把转移放到图上，初始一张邻接矩阵 $M$ 表示走一步的方案数（边 $i\to j$ 表示从 $i$ 到 $j$ 走一步的方案数，且它是合法的），那么 $M^l$ 就是走 $l$ 步的方案数了（相当于 Floyd 求方案数那样，不是很理解的话可以去看看 P4159 [第一篇题解](https://www.luogu.com.cn/article/pe3z5zdq)，写的很清楚）。

对于 $M$ 是可以初始化出来的，最后套上矩阵快速幂即可。
::::

::::success[第三部分]{open}

对于最后的 $20$ 分，建议先做一下 [P4159](https://www.luogu.com.cn/problem/P4159)。

这里的长度至多为 $2$，因此一次转移需要走两步。仿照 P4159 将两步拆成两个一步，具体地，我们给这张图进行分层，将边 $i\to j$ 拆成 $i\to (j+S)\to j$，这样转移都会变成一次一步（其中 $j+S$ 可以看作是 $j$ 的虚拟节点），可以矩阵快速幂得到 $l$ 步后的状态。也就是说，你可以理解成邻接矩阵新建了若干条连向虚拟节点的边，形成了一个更大的邻接矩阵。

最后的答案就是 $\sum_{i=1}^{S}(M^l)_{1,i}$，复杂度是 $O(S^3\log L)$ 的，其中 $S$ 为 ACAM 节点总数。

::::

::::success[代码]
```cpp
#include<bits/stdc++.h>
#define REP(i,a,b) for(int i=a;i<=b;i++)
using namespace std;
typedef long long ll;
const int N=205,P=1e9+7;
string s[N];int idx=1;ll ans,f[N][N];
struct node{int flag,fail,ch[26];}t[N];
struct M
{
	ll m[N][N];
	M(){memset(m,0,sizeof(m));}
	friend M operator*(M a,M b)
	{
		M c;
		REP(i,1,idx<<1)REP(k,1,idx<<1)REP(j,1,idx<<1)c.m[i][j]=(c.m[i][j]+a.m[i][k]*b.m[k][j])%P;
		return c;
	}
};
M fastpow(M a,int b)
{
	M res;
	REP(i,1,idx<<1)res.m[i][i]=1;
	while(b)
	{
		if(b&1)res=res*a;
		a=a*a,b>>=1;
	}
	return res;
}
void insert(string s)
{
	int u=1;
	for(int i=0;i<s.size();i++)
	{
		int v=s[i]-'a';
		if(!t[u].ch[v])t[u].ch[v]=++idx;
		u=t[u].ch[v];
	}
	t[u].flag=1;
}
void init()
{
	queue<int>s;
	for(int i=0;i<26;i++)t[0].ch[i]=1;
	s.push(1);
	while(!s.empty())
	{
		int u=s.front();
		s.pop();
		for(int i=0;i<26;i++)
		{
			int v=t[u].ch[i];
			int fail=t[u].fail;
			if(!v){t[u].ch[i]=t[fail].ch[i];continue;}
			t[v].fail=t[fail].ch[i],t[v].flag|=t[t[v].fail].flag;//这就是非法标记的传递 
			s.push(v);
		}
	}
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,m,k;
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++)cin>>s[i];
	for(int i=1;i<=m;i++)
	{
		string t;
		cin>>t;
		insert(t);
	}
	init();
	if(k<=100)
	{
		f[1][0]=1;
		for(int l=0;l<k;l++)
		{
			for(int i=1;i<=idx;i++)
			{
				for(int j=1;j<=n;j++)
				{
					int v=i,flag=true;
					for(int c:s[j])
					{
						v=t[v].ch[c-'a'];
						if(t[v].flag){flag=false;break;}
					}//看看走到结尾是哪里 
					if(l+s[j].size()>k)continue;
					if(flag)f[v][l+s[j].size()]=(f[v][l+s[j].size()]+f[i][l])%P;
				}
			}
		}
		for(int i=1;i<=idx;i++)ans=(ans+f[i][k])%P;
		cout<<ans<<"\n";
	}
	else
	{
		M sum;
		for(int i=1;i<=idx;i++)
		{
			for(int j=1;j<=n;j++)
			{
				if(s[j].size()==1)//如果长度为一 
				{
					int v=t[i].ch[s[j][0]-'a'];
					if(!t[v].flag)sum.m[i][v]++;//原图上直接转移 
				}
				else//如果长度为二那就进行分层 
				{
					int a=t[i].ch[s[j][0]-'a'];
					int b=t[a].ch[s[j][1]-'a'];
					if(!t[a].flag&&!t[b].flag)sum.m[i][b+idx]++;//建一条虚拟边 
				}	
			}
		}
		for(int i=1;i<=idx;i++)sum.m[i+idx][i]=1;//从虚拟节点回到目标节点 
		sum=fastpow(sum,k);
		for(int i=1;i<=idx;i++)ans=(ans+sum.m[1][i])%P;//从根节点到i走l步的方案数 
		cout<<ans<<"\n";
	}
	return 0;
}
```

::::
