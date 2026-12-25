显然，题目中的操作相当于异或。

若想令 B 矩阵平移之后异或上 A 得到 C 矩阵，那么我们可以发现：
- 三个平移后的矩阵异或起来应该处处为零。
- 每一个值为 $1$ 的位置都需要被覆盖两次。
  
此题比较好的地方在于它只让我们构造一种可行方案。因此，考虑有解的必要条件。

钦定每个矩阵的左上角的第一个点，我们可以得出以下性质：
:::info[性质]
对于有解的情况，一定存在恰好两个矩阵的左上角点重合。
:::
:::info[证明]
若两个矩阵的左上角点没有对齐，则一定会有一个矩阵的左上角点需要第三个矩阵再覆盖一次。此时已经没有备用的矩阵了，为了不让更多的点超出覆盖范围，我们只得将第三个矩阵的左上角点对齐。
:::

然后，枚举 $3$ 种情况分别合并再 `check` 即可。这里细节很多，详见代码：

:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5007,M=2000,inf=1e9+7;
int h[4],w[4],graph[4][N][N],res[N][N];
pair<int,int>tl[4];
vector<pair<int,int>>a,b;
void merge(int optx,int opty,int mx,int my)
{
	memset(res,0,sizeof(res));
	for(int i=1;i<=h[optx];i++)
	{
		for(int j=1;j<=w[optx];j++)
		{
			res[M+i][M+j]^=graph[optx][i][j];
		}	
	}
	for(int i=1;i<=h[opty];i++)
	{
		for(int j=1;j<=w[opty];j++)
		{
			res[M+i+mx][M+j+my]^=graph[opty][i][j];
		}
	}
}
pair<int,int>check(int op)
{
	a.clear(),b.clear();
	for(int i=0;i<N;i++)
    {
        for(int j=0;j<N;j++)
		{
			if(graph[op][i][j])a.push_back({i,j});
			if(res[i][j])b.push_back({i-M,j-M});
		}
    }
	if(a.size()!=b.size())
    {
        return {inf,inf};
    }
	if(a.empty())
    {
        return {0,0};
    }
	int mx=b[0].first-a[0].first;
    int my=b[0].second-a[0].second;
	for(int i=0;i<(int)a.size();i++)
    {
        if(b[i].first!=mx+a[i].first||b[i].second!=my+a[i].second)return {inf,inf};
    }	
	return {mx,my};
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	for(int op=0;op<3;op++)
	{
		cin>>h[op]>>w[op];
		tl[op]={0,0};
		for(int i=1;i<=h[op];i++)
		{
			for(int j=1;j<=w[op];j++)
			{
                char s;
                cin>>s;
				if(s=='*')graph[op][i][j]=1;
                else graph[op][i][j]=0;
				if(tl[op]==((pair<int,int>){0,0})&&s=='*')tl[op]={i,j};
			}
		}
	}
	int mx,my;
	pair<int,int>tmp;
	
	mx=tl[0].first-tl[1].first;
    my=tl[0].second-tl[1].second;
	merge(0,1,mx,my),tmp=check(2);
	if(tmp!=make_pair(inf,inf))
	{
		cout<<"YES\n"<<my<<" "<<mx;
		return 0;
	}

	mx=tl[0].first-tl[2].first;
    my=tl[0].second-tl[2].second;
	merge(0,2,mx,my),tmp=check(1);
	if(tmp!=make_pair(inf,inf))
	{
		cout<<"YES\n"<<tmp.second<<" "<<tmp.first;
		return 0;
	}

	mx=tl[1].first-tl[2].first;
    my=tl[1].second-tl[2].second;
	merge(1,2,mx,my),tmp=check(0);
	if(tmp!=make_pair(inf,inf))
	{
		cout<<"YES\n"<<-tmp.second<<" "<<-tmp.first;
		return 0;
	}
	cout<<"NO\n";
	return 0;
}
```
:::
