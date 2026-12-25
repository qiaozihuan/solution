### 题意
给出一个 $n$ 行 $m$ 列的棋盘（$n \le 10^6,m \le 6$）与 $3$ 行 $p$ 列的棋子攻击范围，棋子本身在 $1$ 行 $k$ 列（从 $0$ 计数），求棋子互相不能攻击到的前提下，摆放棋子的方案数。  
## 思路
首先我们发现不寻常的 $m \le 6$，一种直接的方法是把每一个情况表示出来，那么每行最多有 $64$ 种可能的情况。

然后由于这是限定限制的~~技术~~计数问题，所以选择 dp 来解决问题：  
1. 考虑状态，一个直接的想法是设状态 $dp_{i,st}$ 表示第 $i$ 行二进制棋子表示为 $st$ 的方案数。  
2. 考虑转移，我们要知道每个状态可以从哪里转移来，发现与dp过程无关（不需要过程求）所以选择预处理（处理过程见代码）。
3. 最后考虑复杂度及其优化，预处理的复杂度为 $O(2^mm^2)$，dp 过程的复杂度 $O(n2^m)$，可以通过本题（也可使用矩阵快速幂优化）。

这样就做完了。
### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ui unsigned int

namespace acac
{
	int n,m,sz;
	
	int read()
	{
		int ans=0,fs=1;
		char ch=getchar();
		while(ch<'0'||ch>'9')
		{
			if(ch=='-')fs*=-1;
			ch=getchar();
		}
		while(ch>='0'&&ch<='9')
		{
			ans=ans*10+ch-'0';
			ch=getchar();
		}
		return ans;
	}
	
	int mp[10][10],no[10]; 
	ui dp[3][70];
	
	vector<int>ve,S[100];
//所有合法情况，每种情况上一行可以是什么
	
	int main()
	{
		n=read(),m=read();
		int p=read(),k=read();
		for(int i=1;i<=3;i++)
		{
			for(int j=1;j<=p;j++)
			{
				mp[i][j]=read();
			}
		}
		int N=(1<<m)-1;
		for(int i=0;i<=N;i++)
		{
			int tf=1;
			//计算这一行的状态是否合法
			for(int j=1;j<=m;j++)
			{
				if((1<<(j-1))&i)
				{
					int xz=min(j+p-k-1,m);
					for(int l=max(j-k,1);l<=xz;l++)
					{
						if(l==j)continue;
						if(mp[2][l-(j-k)+1]&&((1<<(l-1))&i))tf=0;
					}
					if(!tf)break;
				}
			}
			if(!tf)continue;
			ve.push_back(i);
			
			
		}
		sz=ve.size();
		for(int i=0;i<sz;i++)
		{
			for(int j=1;j<=m;j++)
			{
				no[j]=0;
			}
      //预处理下面一行打上面一行的情况
			for(int j=1;j<=m;j++)
			{
				if((1<<(j-1))&ve[i])
				{ 
					int xz=min(j+p-k,m);
					for(int l=max(j-k,1);l<=xz;l++)
					{
						no[l]|=mp[1][l-(j-k)+1];												
					}
				}
			}
      //处理上面打下面的情况
			for(int j=0;j<sz;j++)
			{
				int tf=1;
				for(int l=1;l<=m;l++)
				{
					if(((1<<(l-1))&ve[j])&&no[l])tf=0;
					if(!((1<<(l-1))&ve[j]))continue;
					int xz=min(l+p-k-1,m);
					for(int a=max(l-k,1);a<=xz;a++)
					{
						if(mp[3][a-(l-k)+1]&&((1<<(a-1))&ve[i]))tf=0;
						
					}
				}
				if(tf)S[i].push_back(j);
			}
		}
//检查状态正确的代码，可以不写qwq
//		for(int i=0;i<sz;i++)
//		{
//			cout<<ve[i]<<": ";
//			for(int j=0;j<S[i].size();j++)
//			{
//				cout<<ve[S[i][j]]<<' ';
//			}
//			cout<<'\n';
//		}
		int pre=0,now=1;
		ui ans=0;
		dp[pre][0]=1;
//直接dp,滚动数组优化
		for(int i=1;i<=n;i++)
		{
			for(int j=0;j<sz;j++)
			{
				dp[now][j]=0;
			}
			for(int j=0;j<sz;j++)
			{
				for(int k=0;k<S[j].size();k++)
				{
					dp[now][j]+=dp[pre][S[j][k]];
				}
				if(n==i)ans+=dp[now][j];
			}
			swap(now,pre);
		}
		cout<<ans;
		return 0;
	}
}

int main()
{
	acac::main();
	return 0;
}
```
