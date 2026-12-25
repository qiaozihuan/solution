先把问题转化成用每个人最终应该有多少钱。

尝试设计一个状态为 $f_{i,j,k}$ 表示 A 有 $i$ 元，B 有 $j$ 元，C 有 $k$ 元的最小交换次数。

然后总钱数一定，省掉 $k$ 这一维。

你会发现这个并不好转移，怎么办呢？

其实我们会发现，交换来交换去是件很麻烦的事情，有没有什么更加一般且容易刻画的交换形式呢？

有的兄弟有的，只用分开考虑每种钞票即可。

遂设计状态为 $f_{i,j,k}$ 表示考虑到第 $i$ 种钞票，A 此时有 $j$ 元，B 此时有 $k$ 元的最小交换次数。

时间复杂度大概是 $O(x^2b^2)$ 的，实际上常数小一批，随便过。

给出一份代码。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define int long long 
#define YUANSHEN ios_base::sync_with_stdio(0);
#define QIDONG cin.tie(0);
#define inf 1e18
#define endl '\n'
#define mod 998244353
#define frein freopen(".in","r",stdin);
#define freout freopen(".out","w",stdout);
#define pii pair<int,int>
using namespace std;
const int maxn=1e3+10;
const int LIM=1e10+10;

int n,k,f[7][maxn][maxn],Mon[4],x[4],c[4][10],num[maxn],sum,cnt[maxn];

void Init(){
	cin>>x[1]>>x[2]>>x[3];
	num[1]=100,num[2]=50,num[3]=20,
	num[4]=10,num[5]=5,num[6]=1;
	for(int i=1;i<=3;i++)
		for(int j=1;j<=6;j++)
			cin>>c[i][j],Mon[i]+=c[i][j]*num[j],cnt[j]+=c[i][j];
	Mon[1]-=x[1],Mon[2]+=x[1],
	Mon[2]-=x[2],Mon[3]+=x[2],
	Mon[3]-=x[3],Mon[1]+=x[3],
	sum=Mon[1]+Mon[2]+Mon[3];
}

inline int Abs(int x){return (x>=0)?x:-x;}

inline int Get(int pos,int x,int y,int z){return (Abs(x-c[1][pos])+Abs(y-c[2][pos])+Abs(z-c[3][pos]))>>1;}

void Solve(){
	memset(f,0x3f,sizeof(f));
	f[0][0][0]=0;
	for(int i=1;i<=6;i++)
		for(int j=0;j<=sum;j++)
			for(int k=0;k<=sum-j;k++)
				if(f[i-1][j][k]<LIM)
					for(int x=0;x<=cnt[i];x++)
						for(int y=0;y<=cnt[i]-x;y++)
							f[i][j+num[i]*x][k+num[i]*y]=min(f[i][j+num[i]*x][k+num[i]*y],f[i-1][j][k]+Get(i,x,y,cnt[i]-x-y));
	if(f[6][Mon[1]][Mon[2]]<LIM)cout<<f[6][Mon[1]][Mon[2]];
	else cout<<"impossible";
}

signed main(){
	YUANSHEN QIDONG
//	frein freout
	Init(),Solve(); 
	return 0;
}
```
:::
