用 $\Theta(nm)$ 暴力水过去太没素质了，于是我们用 $\Theta((m+n) \sqrt n)$ 的~~暴力~~分块。
# 题意
求区间众数的数量是否大于区间长度的一半，如果是，求众数是什么。
# 算法
首先想到用 $n$ 个 vector $V$ 记录相同的值出现的位置，令第 $i$ 个位置的值是 $Val_i$，则在 $V_{Val_i}$ 中压入 $i$，并令 $Rank_i$ 为 $i$ 在 $V_{Val_i}$ 里的位置。这样就可以 $\Theta(1)$ 求出第 $i$ 个位置后第 $j$ 个和 $Val_i$ 相等的数的位置是:
$$
V_{Val_i,Rank_i+j}
$$
现在可以每次找一个数，判断后面第 $(r-l+1)/2$ 个值相等的数还在不在 $[l,r]$ 里面。这样单次复杂度是 $\Theta(n)$ 的。

但是其实不需要判断每个数，可以先预处理一下，于是想到**分块**。


把序列分成 $\sqrt n$ 个块，记录两个数组：
* $Cnt_{i,j}$ 表示第 $i$ 块到第 $j$ 块间，众数出现的数量；
* $Mode_{i,j}$ 表示第 $i$ 块到第 $j$ 块之间的众数是什么。

这两个数组都可以 $\Theta(n^\frac{3}{2})$ 求出。

然后就可以预处理出整块的众数，只要判断旁边的散块就可以了。

时间复杂度 $\Theta(n \sqrt n + m \sqrt n)$，可以通过。
# 程序
卡了一点点常，用 basic string 代替 vector。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define fi first
#define se second
#define endl '\n'
#define uint unsigned int
#define ull unsigned long long
#define inf 0x3f3f3f3f
#define ninf 0xcfcfcfcf
#define infll 0x3f3f3f3f3f3f3f3f
#define ninfll 0xcfcfcfcfcfcfcfcf
#define start_multitest\
	int test_cnt;\
	cin>>test_cnt;\
	for(int test_case=1;test_case<=test_cnt;test_case++)\
	{
#define end_multitest\
	}
#define N 300010
#define B 600
int n,m,ans;
int Val[N],Temp[N],Rank[N],Blk[N],L[B],R[B],Cnt[B][B],Mode[B][B],T[N];
basic_string<int>V[N];
int main()
{
	//freopen("f.in","r",stdin);
	//freopen("f.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>Val[i];
	for(int i=1;i<=n;i++)
	{
		V[Val[i]].push_back(i);
		Rank[i]=V[Val[i]].size()-1;
	}
	int len=sqrt(n);
	for(int i=1;i<=len;i++)Blk[i]=1;
	for(int i=len+1;i<=n;i++)Blk[i]=Blk[i-len]+1;
	L[1]=1;R[1]=len;
	for(int i=2;i<=Blk[n];i++)
	{
		L[i]=L[i-1]+len;
		R[i]=R[i-1]+len;
	}
	R[Blk[n]]=n;
	for(int i=1;i<=Blk[n];i++)
	{
		for(int j=i;j<=Blk[n];j++)
		{
			Cnt[i][j]=Cnt[i][j-1];
			Mode[i][j]=Mode[i][j-1];
			for(int k=L[j];k<=R[j];k++)
				if(++T[Val[k]]>Cnt[i][j])
				{
					Cnt[i][j]=T[Val[k]];
					Mode[i][j]=Val[k];
				}
		}
		memset(T,0,sizeof(T));
	}
	cin>>m;
	while(m--)
	{
		int l,r;
		cin>>l>>r;
		int res=0,pos=0,len=r-l+1>>1;
		if(Blk[r]-Blk[l]<=1)
		{
			for(int i=l;i<=r;i++)
				if(++T[Val[i]]>len)
				{
					for(int j=l;j<=i;j++)T[Val[j]]=0;
					cout<<"yes "<<Val[i]<<endl;
					goto END;
				}
			for(int i=l;i<=r;i++)T[Val[i]]=0;
			cout<<"no\n";
			goto END;
		}
		if(Cnt[Blk[l]+1][Blk[r]-1]>r-l+1>>1)
		{
			cout<<"yes "<<Mode[Blk[l]+1][Blk[r]-1]<<endl;
			goto END;
		}
		for(int i=l;i<=R[Blk[l]];i++)
			if(Rank[i]+len<V[Val[i]].size()&&V[Val[i]][Rank[i]+len]<=r)
			{
				cout<<"yes "<<Val[i]<<endl;
				goto END;
			}
		for(int i=L[Blk[r]];i<=r;i++)
			if(Rank[i]-len>=0&&V[Val[i]][Rank[i]-len]>=l)
			{
				cout<<"yes "<<Val[i]<<endl;
				goto END;
			}
		cout<<"no\n";
		END:;
	}
	return 0;
}
```
