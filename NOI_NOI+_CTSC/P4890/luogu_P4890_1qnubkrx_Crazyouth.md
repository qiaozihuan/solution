upd：代码有一些小 bug。

## 分析

考虑计算最长关门时间。

把考察队的进和出看成一个事件，将事件按照时间从小到大排序，考虑相邻两个事件，有：

- 若前者为进，后者为进，则给后者钥匙可以获得这段时间的贡献。
- 若前者为进，后者为出，则前者顺手关门就能获得这段时间的贡献。
- 若前者为出，后者为出，则给前者钥匙可以获得这段时间的贡献。
- 若前者为出，后者为进，则两个人都要有钥匙才能获得这段时间的贡献。

考虑令 $dp_{i,j,0/1}$ 表示当前处理完前 $i$ 个人，给了 $j$ 把钥匙，是否给第 $i$ 个人钥匙的最大贡献，考虑到上面的第四种情况不好搞，我们需要让第四种情况中的前者刚好在我们的枚举顺序下也在后者前一位，所以考虑给第四种情况中的两人建边，dp 时按照 dfs 序进行遍历（因为每个点至多 $1$ 个入度 $1$ 个出度，可以直接视作链）。设 $a_i$ 表示第 $i$ 个人获得钥匙可以提供的贡献，$v_i$ 表示第 $i$ 个人在第四种情况中的贡献（$i$ 为第四种情况的后者），则有 dp 转移：

$$
dp_{i,j,0}=\max(dp_{i-1,j,0},dp_{i-1,j,1})\\
dp_{i,j,1}=\max(dp_{i-1,j-1,0},dp_{i-1,j-1,1}+v_i)+a_i
$$

注意 $j=0$ 时不要做第二个转移。**注意当 $j=1$ 时第二个转移不能带上 $\max$ 中的第二项，因为你不能给上一个队伍钥匙，如果算上会导致 $v_i$ 被错误计算至贡献中。**

开两倍数组。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=4010;
struct tim
{
	int type,t,id;
}p[N];
int id[N],a[N],v[N],dp[N][N][2],in[N];
vector<int> G[N];
int main()
{
	int n,k;
	cin>>n>>k;
	for(int i=1;i<=n;i++)
	{
		int l,r;
		cin>>l>>r;
		p[i-1<<1|1]={0,l,i};
		p[i<<1]={1,r,i};
	}
	sort(p+1,p+(n<<1)+1,[](tim x,tim y){return x.t<y.t;});
	for(int i=1;i<(n<<1);i++)
	{
		int len=p[i+1].t-p[i].t;
		if(p[i].type&&p[i+1].type) a[p[i+1].id]+=len;
		else if(p[i].type&&!p[i+1].type) dp[0][0][0]+=len;
		else if(!p[i].type&&p[i+1].type)
		{
			if(p[i].id^p[i+1].id)
			G[p[i].id].push_back(p[i+1].id),in[p[i+1].id]++,v[p[i+1].id]+=len;
			else
			a[p[i].id]+=len;
		}
		else a[p[i].id]+=len;
	}
	int cnt=0;
	queue<int> q;
	for(int i=1;i<=n;i++) if(!in[i])
	{
		int now=i;
		id[++cnt]=now;
		while(G[now].size())
		{
			now=G[now][0];
			id[++cnt]=now;
		}
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<=k;j++)
		{
			dp[i][j][0]=max(dp[i-1][j][0],dp[i-1][j][1]);
			if(j)
			{
				dp[i][j][1]=dp[i-1][j-1][0];
				if(j>1)
				dp[i][j][1]=max(dp[i][j][1],dp[i-1][j-1][1]+v[id[i]]);
				dp[i][j][1]+=a[id[i]];
			}
		}
	}
	cout<<p[n<<1].t-p[1].t-max(dp[n][k][0],dp[n][k][1]);
}
