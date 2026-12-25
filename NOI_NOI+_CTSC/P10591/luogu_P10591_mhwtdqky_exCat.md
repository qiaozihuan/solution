这是一个非常牛的题（至少对于我来说)拿到的时候没有任何想法，看了一些题解后终于懂了，就想好好写一篇题解来记录。

首先我们设 $f_x$ 表示至少有 $x$ 个联通块的方案数，  $g_x$ 表示恰好有 $x$ 个连通块的方案数。然后显然有一个式子
$$
f_m=\sum_{i=m}^{n}{i\brace m}g_i
$$

然后用反演的式子就有

$$
g_m=\sum_{i=m}^n(-1)^{i-m}{i\brack m} f_i
$$

我们要求的答案显然是 $g_1$ 。

所以相当于要求 $\sum_{i=1}^n(-1)^{i-1}(i-1)!f_i$ 。前面都很简单，我们只需要考虑如何求 $f$ 。

再次观察题面发现 $n\le 10$ ，所以可以考虑相对暴力的做法来求 $f$ 。~~观察题解~~我们知道枚举所有划分的数量是 $B_{10}=115975$ 显然是可以接受的。

所以先枚举划分，然后钦定不同连通块之间不能有边，联通块内任意的可选择的子集数。我们考虑按题目给出的顺序将枚举的划分表示出来(必须没边的位置设为 $1$ )，然后将这个值与给出的图按位与然后插入线性基。最后贡献是 $2^{(n-k)}$ 其中 $n$ 是图的总数 $k$ 是线性基里的个数。

为什么这是对的呢？我们看到题解中告诉我们这是很多个异或的方程组解出的自由元的个数。但我太菜了，我觉得这样的写法并没有真的在列出方程并解。我们可以换一种方式，对于插入线性基发现可以被异或出的数在最后是可以随便选，这些异或出来的图可能在不能有边的地方有边，但是用线性基里一定有唯一的方式异或掉这些冲突的边，所以答案就上面的式子。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int cnt,col[200],n,zd,p[600],s[700],ans,fra[200],pw[700];
char g[700][600]; 
void insert(int z)
{
	for(int i=50;i>=0;i--)
	{
		if((z>>i)&1)
		{
			if(!p[i])
			{
				p[i]=z,cnt++;
				break;
			}
			else z^=p[i];
		}	
	}
}
int js(int E)
{
	for(int i=0;i<=50;i++)p[i]=0;cnt=0;
	for(int i=1;i<=n;i++)insert(s[i]&E);
	return cnt; 
}
void dfs(int u,int cnt)
{
	if(u==zd+1)//处理完所有点 
	{
		int E=0;int pos=0;
		for(int i=1;i<=zd;i++)
			for(int j=i+1;j<=zd;j++)
			{
				if(col[i]!=col[j])E|=(1ll<<pos);
				pos++;
			}
		if(cnt&1)ans+=fra[cnt-1]*pw[n-js(E)];
		else ans-=fra[cnt-1]*pw[n-js(E)];
	}
	else
		for(int i=1;i<=cnt+1;i++)col[u]=i,dfs(u+1,max(i,cnt)); 
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	pw[0]=1;
	for(int i=1;i<=n;i++)pw[i]=pw[i-1]*2;
	for(int i=1;i<=n;i++)
	{
		cin>>g[i];
		if(i==1)
 		{
		 	int len=strlen(g[i]);
 			for(int j=1;j<=10;j++)
 				if(j*(j-1)==2*len){zd=j;break;}
		} 
		int pos=0;
		for(int j=1;j<=zd;j++)
			for(int k=j+1;k<=zd;k++)
			{
				if(g[i][pos]=='1')s[i]|=(1ll<<pos);
				pos++;
			}
	}
	fra[0]=1;
	for(int i=1;i<=zd;i++)fra[i]=fra[i-1]*i;
	dfs(1,0);
	cout<<ans<<'\n';
	return 0;
} 
```
