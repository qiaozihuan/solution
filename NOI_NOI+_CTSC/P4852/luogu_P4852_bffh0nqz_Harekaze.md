唉，还是太菜了。

一开始写了一个 $f_{i,k_1,k_2}$ 表示前 $i$ 张抽中，$c$ 连抽 $k_1$ 次，单抽 $k_2$ 次。然后这个连续单抽不能超过 $d$ 次有点麻烦。然后想了一个钦定抽卡顺序，即钦定每个决策包含一个连抽后接一段单抽，把一开始单抽的情况初始化应该就能包含所有情况了吧。转移是 $f_{i,k_1,k_2}=\max\{f_{j,k_1-1,k_2-i+c+j+a_{j+1}}+s_i-s_{c+j}\}$，其中 $j+1$ 就是连抽的起点，这个方程式很难看，复杂度还是搞笑的 $O(nm^3)$ 的，恰恰凸显了我的菜。

然后就尝试把 $k_1$ 滚掉了。对着剩下的方程式看了一整天突然发现 $i=k_1\times c+k_2$，呵呵。然后就重写了设 $f_{k_1,k_2}$ 表示前 $k_1\times c+k_2$ 抽，有 $k_1$ 次连抽，$k_2$ 次单抽。转移 $f_{k_1,k_2}=\max_{\max\{0,i-c-\min\{d,m\}\}\leq j\leq i-c}\{f_{k_1-1,k_2-i+c+j}+a_{j+1}+s_i-s_{c+j}\}$，其中 $j+1$ 是连抽起点，复杂度是 $O(nm^2)$ 的。

滾掉 $k_1$ 后，发现对于每一个 $k_2$，$i$ 对应的 $j$ 只在一段区间中取到，因此写一个单调队列就可以优化到 $O(nm)$ 了，方案顺便记录一下输出即可。

::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int M=45,N=2e5+5;
array<int,2>pre[M][N];
int a[N],s[N],f[N],g[N],q[N];
int main()
{
	int n,m,c,d,t;
	scanf("%d%d%d%d",&n,&m,&c,&d),t=n*c+m;
	for(int i=1;i<=t;i++)scanf("%d",&a[i]),s[i]=s[i-1]+a[i];
	memset(g,0xcf,sizeof(g)),g[0]=0;
	for(int i=1;i<=min(m,d);i++)g[i]=g[i-1]+a[i];
	for(int k1=1;k1<=n;k1++)
	{
		int hh=1,tt=0;
		for(int k2=0;k2<=m;k2++)
		{
			int i=k1*c+k2;
			while(hh<=tt&&g[k2]+a[i-c+1]>g[k2-i+c+q[tt]]+a[q[tt]+1]+s[i]-s[c+q[tt]])tt--;
			q[++tt]=i-c;
			while(hh<=tt&&q[hh]<max(0,i-c-min(d,k2)))hh++;
			int j=q[hh];
			f[k2]=g[k2-i+c+j]+a[j+1]+s[i]-s[c+j],pre[k1][k2]={k2-i+c+j,j+1};
		}
		memcpy(g,f,sizeof(f));
	}
	vector<int>ans;
	printf("%d\n",f[m]);
	while(pre[n][m][0])
	{
		ans.emplace_back(pre[n][m][1]);
		m=pre[n][m][0],n=n-1;
	}
	reverse(begin(ans),end(ans));
	for(int x:ans)printf("%d ",x);
	return 0;
}
```

::::
