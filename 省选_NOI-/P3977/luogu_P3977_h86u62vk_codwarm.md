怎么题解都用矩阵加速 dp，其实本题加个滚动数组就能过。

观察到 $m \le 6$，可以想到用状压。需要注意的是本题下标从 $0$ 开始，即棋子在模板中间一行。观察到棋子只会影响到前一行的棋子。因此设 $\large {f_{i,st}}$ 表示考虑前 $i$ 行，且第 $i$ 行状态为 $st$ 的方案数。

首先我们需要考虑一行内的所有合法状态，然后根据一行内每一个合法状态再预处理出对应的前一行的合法状态并记录下来。这一步要细心一点，根据棋子在模板中的位置，判断状态是否合法。

令 $S_{st}$ 为可以满足 $st$ 为第一行的前一行合法状态集合。

则转移为:
$$\large{f_{i-1,S_{st}} \rightarrow f_{i,st}}$$

此时会发现爆空间了，然后滚动一下 $i$ 这一维就做完了。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define INF 0x3f3f3f3f
#define re register
#define int unsigned int
#define PII pair<int,int>
int read()
{
	int f=1,k=0;char c = getchar();
	while(c <'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9')k=(k<<1)+(k<<3)+(c^48),c=getchar();
	return k*f;
}

const int N = 1e6+5;

int n,m,p,k;

int mb[5][15];

int f[N][75];

int num[515];

vector<int> good,goode2[75];
bool fk[N],fk2[N];
bool pd(int e2,int e) // 判断 e2 对 e 是否有影响
{
	memset(fk2,0,sizeof fk2);
	for (int i = 1;i <= m;i++) num[i] = e2 >> (i-1) & 1;
	for (int i = 1;i <= m;i++)
	{
		if (num[i])
		{
			for (int j = 1,l = i-(k-1);j <= p;j++,l++)
			{
				if (l < 1 || l > m) continue;
				fk2[l] |= mb[3][j];
			}
		}
	}
	
	for (int i  = 1;i <= m;i++) if (((e >> (i-1)) & 1) && fk2[i]) return 1;
	return 0;
	
}

void prework() // 预处理出e2 e
{
	for (int e = 0;e < (1u << m);e++)
	{
		bool flag = 1;
		for (int i = 1;i <= m;i++) num[i] = e >> (i-1) & 1;
		for (int i = 1;i <= m;i++)
		{
			if (num[i])
			{
				for (int j = k-1,l = i-1;j >= 1;j--,l--)
				{
					if (l < 1) break;
					if (mb[2][j] && num[l]) 
					{
						flag = 0;
						break;
					}
				}
				for (int j = k + 1,l = i + 1;j <= p;j++,l++)
				{
					if (l > m) break;
					if (mb[2][j] && num[l])
					{
						flag =0;
						break;
					}
				}
			}
		}
		if (flag) good.push_back(e);
	}
	
	for (int e : good)
	{
		memset(fk,0,sizeof fk);
		for (int i = 1;i <= m;i++) num[i] = e >> (i-1) & 1;
		for (int i = 1;i <= m;i++)
		{
			if (num[i])
				for (int j = 1,l = i-(k-1);j <= p;j++,l++)
				{
					if (l < 1 || l > m) continue;
					fk[l] |= mb[1][j];
				}
		}
		for (int e2 : good)
		{
			bool flag = 1;
			
			for (int i = 1;i <= m;i++) 
				if (((e2 >> (i-1)) & 1) && (fk[i] == 1)) 
				{flag = 0;break;}
			
			if (!flag) continue;
			if (!pd(e2,e))	goode2[e].push_back(e2);
		}
	}
	
}	

signed main()
{
	cin >> n >> m >> p >> k;
	k++;
	for (int i = 1;i <= 3;i++)
		for (int j =  1;j <= p;j++) 
			mb[i][j] = read();
	prework();
	for (int e : good)
	{
		for (int i = 1;i <= m;i++) num[i] = e >> (i-1) & 1;
		for (int e2 : goode2[e]) for (int i = 1;i <= m;i++) num[i] = e2 >> (i-1) & 1;
	}
	f[0][0] = 1;
	for (int i =1 ;i <= n;i++)
	{
		memset(f[i%3],0,sizeof f[i % 3]); // 滚动数组清空	
		for (int e : good)
			for (int e2 : goode2[e])
				f[i % 3][e] += f[(i-1+3) % 3][e2]; 
	}	
	int ans = 0;
	for (int e : good) ans += f[n % 3][e];
	cout << ans << endl;
	return 0;
}
```
