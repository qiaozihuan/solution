发现 $T=1$ 的情况和 $T=2$ 的情况可以相互转化，即先对所有奶牛的重量取相反数，最后对答案再取相反数。

因此可以只考虑 $T=2$ 的情况，而 $T=1$ 的情况则用上述方法求解。

显然有朴素的 $O(n^3)$ DP 做法。即设 $f_{i,j,k}$ 为将前 $i$ 头 H 牛和前 $j$ 头 G 牛匹配，最后一头失配的奶牛为第 $k$ 头奶牛，所得的最大失配重量和。

定义 $h_i$ 为第 $i$ 头 H 牛在原序列中的下标， $g_j$ 为第 $j$ 头 G 牛在原序列中的下标。

那么转移显然：

* 若第 $i+1$ 头 H 牛可与第 $j+1$ 头 G 牛匹配，则
  $$
  f_{i,j,k}\rightarrow f_{i+1,j+1,k}
  $$

* 若第 $i+1$ 头 H 牛不可与第 $k$ 头奶牛匹配，则
  $$
  f_{i,j,k}\rightarrow f_{i+1,j,h_{i+1}}
  $$

* 若第 $j+1$ 头 G 牛不可与第 $k$ 头奶牛匹配，则
  $$
  f_{i,j,k}\rightarrow f_{i,j+1,g_{j+1}}
  $$

考虑优化，前两维显然不好消去，因此考虑修改最后一维为仅枚举种类。即设 $f_{i,j,k}$ 为将前 $i$ 头 H 牛和前 $j$ 头 G 牛匹配，最后一头失配的奶牛种类为 $k$，所得的最大失配重量和。

* 对于不转换种类的转移：

  * 钦定第 $i+1$ 头 H 牛或第 $j+1$ 头 G 牛失配，则有转移式：
    $$
    f_{i,j,H}+v_{h_{i+1}}\rightarrow f_{i+1,j,H}
    \\
    f_{i,j,G}+v_{g_{j+1}}\rightarrow f_{i,j+1,G}
    $$

  * 若第 $i+1$ 头 H 牛可与第 $j+1$ 头 G 牛匹配，则有转移式：
    $$
    f_{i,j,k}\rightarrow f_{i+1,j+1,k}
    $$

* 对于转换种类的转移：

  由于之前的失配奶牛与新的失配奶牛种类不同且失配，所以它们的距离一定大于 $K$，且它们之间的所有奶牛都要成功匹配。

  设离第 $i$ 头 H 牛最近的失配 G 牛为第 $nxtg_i$ 头 G 牛，离第 $j$ 头 G 牛最近的失配 H 牛为第 $nxth_j$ 头 H 牛，$match_{i,j}$ 为从第 $i$ 头 H 牛和第 $j$ 头 G 牛开始往后的最大连续匹配数。发现以上皆可预处理。

  由上得转移式：

  * 若 $match_{i+1,j+1}\ge \max(nxtg_i-j-1,0)$，则有转移式：
    $$
    f_{i,j,H}\rightarrow f_{i+\max(nxtg_i-j-1,0),j+\max(nxtg_i-j-1,0),G}
    $$

  * 若 $match_{i+1,j+1}\ge \max(nxth_j-i-1,0)$，则有转移式：
    $$
    f_{i,j,G}\rightarrow f_{i+\max(nxth_j-i-1,0),j+\max(nxth_j-i-1,0),H}
    $$

注意：若第 $i$ 头 H 牛与第 $j$ 头 G 牛本就不可匹配，则可以直接在 $f_{i,j}$ 处转换种类。因此在 DP 时应先进行转换种类的转移，再进行不转换种类的转移。

按上述两种转移进行 DP 即可。

代码如下，具体看注释：
```cpp
#include<bits/stdc++.h>
#define check(i,j) (abs(a[i].x-b[j].x)<=k)
//判断第 i 头 H 牛能否与第 j 头 G 牛匹配 
using namespace std;
struct cow{
	int x,v;
};
int t,n,k,cnt1,cnt2;
int na[5010],nb[5010],g[5010][5010],f[5010][5010][2];
cow a[5010],b[5010];
void init(){
	for(int i=1,j=1;i<=cnt1;i++)
	{
		while(j<=cnt2&&(check(i,j)||b[j].x<a[i].x))
			j+=1;
		nb[i]=j;
	}
	//预处理离第 i 头 H 牛最近的失配 G 牛的位置 
	for(int i=1,j=1;j<=cnt2;j++)
	{
		while(i<=cnt1&&(check(i,j)||a[i].x<b[j].x))
			i+=1;
		na[j]=i;
	}
	//预处理离第 j 头 G 牛最近的失配 H 牛的位置 
	na[0]=nb[0]=1;
	for(int i=cnt1;i>=1;i--)
	{
		for(int j=cnt2;j>=1;j--)
			if(check(i,j))g[i][j]=g[i+1][j+1]+1;
	}
	//预处理从第 i 头 H 牛和第 j 头 G 牛开始往后的最大连续匹配数 
}
int solve(){
	init();
	memset(f,-0x3f,sizeof(f));
	f[0][0][0]=f[0][0][1]=0;
	for(int i=0;i<=cnt1;i++)
	{
		for(int j=0;j<=cnt2;j++)
		{
			int s;
			s=max(nb[i]-j-1,0);
			if(i+s<=cnt1&&g[i+1][j+1]>=s)f[i+s][j+s][1]=max(f[i+s][j+s][1],f[i][j][0]);
			s=max(na[j]-i-1,0);
			if(j+s<=cnt2&&g[i+1][j+1]>=s)f[i+s][j+s][0]=max(f[i+s][j+s][0],f[i][j][1]);
			//转换种类的转移 
			if(i<=cnt1-1)f[i+1][j][0]=max(f[i+1][j][0],f[i][j][0]+a[i+1].v);
			if(j<=cnt2-1)f[i][j+1][1]=max(f[i][j+1][1],f[i][j][1]+b[j+1].v);
			if(i<=cnt1-1&&j<=cnt2-1&&check(i+1,j+1))
			{
				f[i+1][j+1][0]=max(f[i+1][j+1][0],f[i][j][0]);
				f[i+1][j+1][1]=max(f[i+1][j+1][1],f[i][j][1]);
			}
			//不转换种类的转移 
		}
	}
	return max(f[cnt1][cnt2][0],f[cnt1][cnt2][1]);
}
int main(){
	scanf("%d%d%d",&t,&n,&k);
	for(int i=1;i<=n;i++)
	{
		char c;
		int x,v;
		cin>>c;
		scanf("%d%d",&x,&v);
		if(c=='H')
		{
			cnt1+=1;
			a[cnt1]=(cow){x,v};
		}
		else
		{
			cnt2+=1;
			b[cnt2]=(cow){x,v};
		}
		//将奶牛分类放入数组中 
	}
	if(t==1)
	{
		for(int i=1;i<=cnt1;i++)
			a[i].v=-a[i].v;
		for(int i=1;i<=cnt2;i++)
			b[i].v=-b[i].v;
		//将 T=1 的情况转化为 T=2 的情况 
		printf("%d",-solve());
	}
	else printf("%d",solve());
	return 0;
}
```
